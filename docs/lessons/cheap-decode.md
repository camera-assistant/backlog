# Cheap decode

What Cairn measured about the cost of turning compressed video into pictures on two small
boards, with the board's hardware decoder and in software, and four ways hardware decode
went wrong. Decoding is inside the detection module in the
[detection plan](../plans/detection.md).

Figures are from one QCS6490 board (decoder: Venus, through V4L2) and one RK3566 (decoder:
Rockchip's MPP, on Rockchip's kernel). All video was H.264. Most figures are single runs.
Cairn's decode code for Intel and NVIDIA hardware was never run on such hardware: no frame was
decoded through it.

## The short version

| Question | What was measured |
|---|---|
| What did hardware decode cost on the QCS6490? | About 2 % of a core for a 1080p and a 5 MP stream together, against about 10 % and 20 % in software. Single runs with a command-line tool. |
| How fast was the RK3566's hardware decoder? | 485 pictures a second for one 1080p stream, 208 for one 2560×1920 stream. |
| How fast was software decode on the RK3566? | On one thread: 18.0 pictures a second at 2560×1920, 66.4 at 1080p, 262 to 345 for a substream. |
| What happened when a named hardware decoder was missing? | Cairn decoded in software and reported nothing, until a named decoder was made a requirement. |
| What happened past the hardware decoder's session limit? | On the QCS6490 the extra sessions opened without error and returned no pictures. Software decode ran all eight streams. |
| What happened when the decoder was opened before the parameter sets were known? | The open never returned. |
| What happened at a cold start? | The first camera's decoder open waited behind the model load and ran into its 15 s timeout, then recovered. |

## Cost

**Hardware against software on the QCS6490.** A 1080p stream at 30 a second and a 2560×1920
(5 MP) stream at 20 a second, decoded together by the hardware, used about 2 % of a core. In
software on two threads the 1080p stream used about 10 % of a core and the 5 MP stream about
20 %. These are process CPU times from a command-line decode to nowhere, one run per row.
Inside Cairn's pipeline the hardware decode call for the 5 MP stream took 3.9 to 4.4 ms per
access unit (one compressed frame); that is time in the call, not CPU time. With two live
cameras the whole process used 66 to 73 % of a core with hardware decode against about 102 %
with software decode, in one comparison between two builds.

**Hardware decode on the RK3566.** Decoding from files as fast as it would go:

| Streams at once | 1080p, pictures a second each | 2560×1920, pictures a second each |
|---|---|---|
| 1 | 485 | 208 |
| 2 | 243 | 104 |
| 4 | 122 | — |

Four 1080p streams fed at 30 a second each decoded at 30.1 a second with no refused input.
Free memory fell by 32 to 39 MB per 1080p stream and 67 MB per 2560×1920 stream.

**Software decode on the RK3566.** One thread, decoding alone to nowhere with no scaling, one
run:

| Clip | Pictures a second | Per picture |
|---|---|---|
| 2560×1920 at 20 a second | 18.0 | 55.5 ms |
| 1920×1080 at 30 a second | 66.4 | 15.0 ms |
| 640×480 at 15 a second | 262 | 3.8 ms |
| 640×360 at 15 a second | 345 | 2.9 ms |

One thread was below the frame rate of the 5 MP stream and above that of the others. Inside
Cairn's pipeline, with the NPU running beside it, one software-decoded 640×480 substream
arriving at 15.4 access units a second completed 13.6 a second over a five-minute run.

**Software decode of main streams on the QCS6490.** Two to eight 5 MP streams in software used
28 to 32 % of a core per camera. The same runs on 640×480 substreams used 10 to 12 % per
camera.

## Where hardware decode went wrong

**A named hardware decoder that was missing.** A profile could name a decoder. On a host
without it, Cairn decoded in software with no report. Cairn then made a named decoder a
requirement: it opens, or detection on that camera stops with the reason. The first time this
fired, a container had no permission for the decoder's device nodes; detection reported the
reason and recording carried on.

**Sessions past the hardware limit opened and decoded nothing.** On the QCS6490, 5 MP streams
were decoded in hardware at 2, 4, 6 and 8 at once, 300 s each.

| Streams | Result |
|---|---|
| 2 | All delivered |
| 4 | All delivered |
| 6 | 3 delivered, 3 delivered nothing |
| 8 | 4 delivered, 4 delivered nothing |

Each starved session opened, took all 5,998 access units and returned no pictures and no
errors. Which streams starved differed between runs. Five streams were not run, and the limit was
not looked for at any other resolution. Software decode ran all eight streams at the same rate. A check for "no
picture in 400 access units" reported each starved camera within 20 s.

**Opening the V4L2 decoder before the parameter sets were known.** The cameras sent their
parameter sets (SPS and PPS, the stream's description of its pictures) inside the stream, so
none were at hand when the stream was opened. On the QCS6490 the decoder's open never
returned. Cairn's 15 s timeout turned that into a restart loop at every boot. In an earlier
form, opened with no parameter sets and no picture size, the decoder opened and then failed
every frame: 761 access units in, no pictures out, with the errors tolerated. The same decoder
decoded a recorded file, where the parameter sets are in the file's header. Cairn then started
each stream in software, collected the parameter sets from the stream, opened the hardware
decoder with them on a thread of its own under a 3 s deadline, and switched at a keyframe.
After that both cameras opened the hardware decoder.

**The decoder open waited behind the model load at a cold start.** In Cairn a stream's open
and the model load went through one queue. On the QCS6490 the NPU's runtime compiled the
model when it loaded, which took seconds. At each of three recorded cold starts the first
camera's decoder open ran into its 15 s timeout, restarted and recovered. Cairn did not change
this.

**Not measured.** H.265 on either board. CPU use of the RK3566's hardware decoder. More than
eight hardware sessions on the QCS6490 at any resolution, or its limit for substreams. The
mainline kernel's decoder drivers on the RK3566. Any Intel or NVIDIA decoder.

## In Camera Assistant

- **The costs carry over inside `DecodeStage`.** Decoding and scaling are one stage that a
  `Board` supplies, so a board picks its own decoder. The contract sends the substream, where
  the software figures above are 2.9 to 3.8 ms a picture on an RK3566.
- **On a Green the hardware figures depend on Rockchip's kernel.** MPP is a driver of that
  kernel. The plan's fallback if only the NPU driver arrives is the mainline kernel's V4L2
  decoder, or software with fewer cameras. Cairn never ran the mainline decoder on an RK3566.
  Its software figures there are one thread, one run, with nothing else loading the board.
- **A missing decoder that says so carries over.** `decode_stage` returns a refusal with a
  reason and the module host reports it. The Intel step's fall-back to software is reported in
  `health` as a state of that stream.
- **"Opened but no pictures" has a signal.** `health` in the plan reports a stream whose
  decoder took a set number of access units, a keyframe among them, and returned no picture,
  and the planner plans without that stream. `probe_result` lists decoders by codec and
  maximum size, not by number of sessions.
- **Parameter sets at open carry over.** The camera worker's code from rocko puts parameter
  sets in the stream before every keyframe, and `open_stream` carries codec parameters. A V4L2
  decode stage has what Cairn's lacked at open. The plan lists decoding for the Qualcomm
  module as to be settled.
- **Open order at a cold start is set in the module host.** A decoder open never waits behind
  a model load, a model load has a deadline of its own, and a stream's deadlines start once its
  decoder is open and its model loaded. Under the plan, a call past its deadline
  makes the whole module `wedged` and the server restarts it. In Cairn the same timeout
  restarted one camera.
- **The Intel and NVIDIA decode paths are untested code.** The plan names Quick Sync or VAAPI
  for the Intel module and NVDEC for a later one. Cairn has code for all three and no run on
  such hardware.
