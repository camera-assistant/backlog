# Frames kept on the device

What Cairn measured about moving a decoded frame to the model and the model's output back:
where the frame was scaled, how it reached the NPU, how the outputs were read, and what
detecting on a second, smaller stream did to timing. The chain is the one in the
[detection plan](../plans/detection.md).

The figures are from one QCS6490 board on a mainline kernel and one RK3566 on Rockchip's
kernel. Most are single runs, and several come from a probe program, not from the pipeline.
The time offset between streams was set by eye on two cameras.

## The short version

| Question | What was measured |
|---|---|
| What did scaling a hardware-decoded frame on the CPU cost? | On the QCS6490, 49 to 51 ms for each sampled 5 MP frame, against 4 ms for the decode call and 11 ms for the model pass. Through the GPU it took about 10.7 ms. |
| What did a hardware scaler cost? | On the RK3566, 4.7 ms from 1080p to 416×416 and about 10 ms from 5 MP to 640×640. |
| Did handing the scaler's buffer to the NPU save a copy worth having? | It took 0.18 ms against 1.0 to 1.3 ms for the copy: about 1 ms, some 2 % of a sample. |
| Did reading outputs as 8-bit integers help? | On the RK3566, fetch and decode went from 7.4 + 2.5 ms to 0.1 + 1.5 ms a pass. Without a sync call per output, 1 pass in 20 read stale data. |
| Did 8-bit input to the graph help? | Not on the Qualcomm NPU: 18 to 20 % slower. On an x86 CPU it was faster (21.3 against 25.8 ms). |
| Did detection times from the substream line up with the recording? | On one camera, yes. On another, boxes needed a shift of −1500 ms. |
| What was not measured? | A still taken from the frame detection decoded, a full no-copy path on the QCS6490, and the offset over time. |

## Scaling

**Scaling on the CPU from the hardware decoder's buffer cost more than decode and inference
together.** On the QCS6490, converting a 2560×1920 frame to the model's input took 49 to 51 ms
per sampled frame (about 63 ms without a pinned CPU governor), against 3.9 to 4.4 ms for the
decode call and 11.2 to 11.5 ms for a model pass. At 5 samples a second that was about 25 % of
a core for one camera, with about 8 % for decode. One stream, about 1200 samples.

**Reading the decoder's buffer directly was slower than copying it out first.** With the
ffmpeg command line, scaling straight off the buffer took 140 ms per sampled frame; copying
the frame to ordinary memory and then scaling took 66 ms. The copy alone took about 27 ms.

**Scaling on the GPU.** Uploading the frame to the GPU and scaling there took about 10.7 ms
per sampled frame, upload included. With hardware decode and this path, four 5 MP streams at
a configured 5 a second used 6.8 % of the whole board's CPU. Importing the decoder's buffer
as a texture with no upload took 0.60 ms for the same scale, readback included, in a test
whose decode half and GPU half were separate programs. The joined path was not built: ffmpeg's
decoder did not hand out the buffer, so the decoder has to be driven directly.

**A cheaper GPU filter changed the scores.** Scaled with a single bilinear tap, the same car
scored 0.371 against 0.511 through the CPU scaler, and fell under a 0.5 floor in all 214
observations. With a full mip chain it scored 0.52.

**A hardware scaler that takes the decoder's buffer.** On the RK3566 the scaler (RGA) took
4.67 ms from 1080p to 416×416 and 9.71 to 10.06 ms from 2560×1920 to 640×640, colour
conversion and letterbox included. The slowest 1 % took up to 13.8 ms with three cameras.

## Into and out of the NPU

**Handing the scaler's buffer to the NPU saved about 1 ms.** On the RK3566, binding the
scaled buffer as the model's input took 0.18 ms against 1.01 to 1.27 ms for copying it in,
some 2 % of a 46 to 51 ms sample. Inputs and outputs were bit-identical to the copy. A run
with no sync call between scaler and NPU was also bit-identical; the sync cost about 0.35 ms
a pass. Probe only, YOLOX-tiny at 416, 200 samples. A later estimate put the saving at about
1.2 ms at 416 and 2.6 ms at 640.

**Reading outputs as 8-bit integers from bound memory.** For YOLOv9-t at 640 on the RK3566,
fetching the outputs as float took 7.4 ms and decoding them 2.5 ms. Bound as 8-bit memory and
decoded from integers, score threshold first, they took 0.1 ms and 1.5 ms with the same
detections. The model run itself grew from 43.47 to 44.06 ms. In the pipeline the fetch read
0.09 to 0.16 ms against 4.8 to 9.8 ms over six models.

**The bound outputs needed a sync call each, and a bound input.** Without a sync from the
device per output (0.09 to 0.13 ms each), 1 of 20 checked passes read stale class data. With
the frame still copied in beside bound outputs, the outputs were not refreshed from frame to
frame; binding the input as well ended that. YOLOX's single output read this way came back
wrong under every layout tried and stayed on the float fetch.

**8-bit input to the graph.** On the Qualcomm NPU, YOLOX-s with 8-bit activations took 26.3
and 26.1 ms a pass with float input, and 31.1 and 31.6 ms with 8-bit input (+20 %). 8-bit
output changed nothing; both together read +18 %. On CPUs the 8-bit form was faster: 21.3
against 25.8 ms on x86, 145.4 against 158.9 ms on the board's CPU. One model, one board.

## Two streams, two clocks

**Detecting on the substream cut the decode and scale cost.** On the QCS6490 with software
decode, a 5 MP main stream used 28 to 32 % of a core per camera at a configured 5 a second.
The same runs on 640×480 substreams used 10 to 12 %.

**Boxes from the substream did not always line up with the main stream's recording.** Cairn
recorded the main stream and added a signed offset per camera where boxes were drawn on
recorded video. One camera needed −1500 ms. A second needed 0. The first guesses, +1500 and
+3000 from the stream layout, made it worse. A still already cut at the wrong offset stayed
wrong. Two cameras, tuned by eye in one day; the first camera's main stream came through a
protocol bridge. The offset was not measured over time or across reconnects.

**Not measured.** A still taken from the frame that detection had already decoded: Cairn cut
its stills from the recording, and a version that used the decoded frame was never run on a
board. A path with no copy from decoder to NPU on the QCS6490. The scaler's time at a 640×384
output on the RK3566.

## In Camera Assistant

- **Scaling next to the decoder carries over.** Decode and scale are one stage
  (`DecodeStage`) in the detection module, and a frame can stay on the device
  (`Frame::Device`). Nothing crosses a process between decoder and scaler.
- **Handing the scaler's buffer to the NPU stays inside a backend.** `Backend::run` takes a
  tensor in host memory, and a backend may keep a path for device buffers inside itself
  (decision 15 of the detection plan). The measured saving of that route is about 1 ms a sample.
- **8-bit outputs fit inside `Backend` as its own path.** The trait gives outputs as floats; a
  backend may read 8-bit codes inside itself, checked per model (decision 15). Boxes are
  decoded from floats in the engine crates, so the faster decode from integers does not carry
  over through the trait.
- **8-bit input is a choice per `Backend`.** It was slower on one NPU and faster on CPUs, so
  it does not carry as one rule for all modules.
- **The offset between streams rests on sender reports.** One camera worker holds both
  streams. Detections carry the substream's time; recordings and the wall clock in each
  fragment come from the main stream. The worker maps both streams to one timeline where their
  sender reports show one clock, and applies no offset between them where they do not. Sender
  reports cannot show a delay picked up before they are made, for example in a bridge (see
  [ingest](../plans/rtsp-ingest-and-ring.md), "Timing").
- **A still from the detection frame is open.** No process outside a detection module has a
  decoder, and the contract has no message that returns a picture. The
  [recorder plan](../plans/recorder-and-playback.md) takes the still from a keyframe of the
  recording and leaves where it is decoded open (its open question 6). Cairn has no
  measurement either way.
- **On a Green the hardware scaler depends on Rockchip's kernel,** as the NPU does. For the
  QCS6490 the plan lists decoding as to be settled; the GPU scaler there needed a GPU driver
  that the board's headless image did not start.
