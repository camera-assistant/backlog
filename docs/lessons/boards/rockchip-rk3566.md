# Rockchip RK3566 (Home Assistant Green)

What Cairn's Rockchip code met on one Home Assistant Green: an RK3566 with four Cortex-A55
cores and 3.75 GB of RAM, on Rockchip's own kernel 6.1.172 with NPU driver (rknpu) 0.9.8 and
RGA driver 1.3.13. The libraries were librknnrt 2.3.2 with its conversion toolkit 2.3.2,
librga 1.10.5, and MPP at upstream commit `c08762e`. Everything is from that one board. Most
figures are single runs of two to five minutes on looped clips; the longest run was 44.85
hours. The chapters hold the headline results; this page holds the detail behind them.

## The short version

| Question | What was measured |
|---|---|
| What did a container need? | Six device nodes. The decoder also needed the device tree; the NPU did not. |
| How fast was hardware decode? | 485 pictures a second for one 1080p H.264 stream, shared between streams. Calls blocked for up to 17 ms. |
| What did the scaler cost? | 4.67 ms from 1080p to 416×416, about 10 ms from 2560×1920 to 640×640. Its colour range came from the destination buffer. |
| How long was a pass? | One context at `performance`: 29.9 ms (YOLOX-tiny 416), 82.0 (YOLOX-s 640), 43.4 (YOLOv9-t 640), 196.3 (YOLOv9-m 640). |
| How many cameras? | 6 with YOLOX-s 640 (three contexts) and 13 with YOLOX-tiny 416 (two contexts), at `schedutil`, each sampled 1.875 times a second. |
| What failed with no error? | An input in the wrong layout returned success and the previous frame was run again. Six 8-bit builds with boxes and scores in one output detected nothing. |
| Did 8-bit builds keep their accuracy? | YOLOv9-t and -s only with a clamp on outlier channels: 37.9 against 38.2 AP in half-float, and 46.2 against 46.6. |

## Devices and container needs

**Six device nodes.** `/dev/mpp_service`, `/dev/rga`, `/dev/dri/card1`, `/dev/dri/renderD129`,
`/dev/dma_heap/system` and `/dev/dma_heap/system-uncached`. All opened. The NPU was the DRM
device `card1`/`renderD129`; `card0` was the Mali GPU. NPU load was readable at
`/proc/rknpu/load`. Containers ran under podman with `seccomp=unconfined`, devices granted as
cgroup rules, and host networking.

**The decoder needed the device tree; the NPU did not.** With `/sys/firmware` masked (the
container runtime's default) every MPP case failed at `mpp_init` with `MPP_NOK` and the log
line `mpp_hal_init … hal (null) init failed`. Unmasked, every case passed. RKNN had run in the
same kind of container without it.

**Memory pools.** CMA was 160 MiB in two pools. MPP decode, RKNN (in IOMMU mode) and the
`system` heaps used none of it.

## Vendor libraries

**All three were loaded with `dlopen`.** The host OS carried kernel drivers only, so Cairn
built libmpp and librga into its image. Some names C callers write were not symbols: in librga
the symbols were `wrapbuffer_handle_t` and `imcheck_t`, and in MPP `mpp_buffer_get_fd` was a
macro over `mpp_buffer_get_fd_with_caller`.

**The runtime and the models were fetched at first start,** librknnrt from Rockchip's
repository, each file pinned by sha256: about 24 MB for the runtime and two models. With the
source unreachable the fetch retried at 5, 10 and 20 s, and no camera ran.

## Decode (MPP)

**Throughput was shared between streams.** One 1080p H.264 stream decoded at 485.5 pictures a
second, two at 243 each and four at 122 each; the table is in
[Cheap decode](../cheap-decode.md).

**How long calls blocked.** Putting one access unit (one compressed frame) usually took under
5 ms, and 11.3 ms once with four streams flat out. A poll for a picture took 4.4 ms or less.
An info change (the first picture, or a new resolution) blocked the caller 14 to 17 ms.

**Call behaviour.** `decode_get_frame` with timeout 0 returned OK and a NULL frame when empty.
A full input returned `MPP_ERR_BUFFER_FULL`. A stream joined between keyframes produced nothing
before the first IDR. The 1080p picture arrived with 1088 rows and the 2560×1920 picture with
a 2752-pixel stride.

**A full input at short spacing dropped units, and MPP then withheld pictures.** 209 access
units of a 1080p clip were fed with 60 in a burst and no retry. At 5 ms spacing or slower,
208 pictures came out. At 0 ms, in the worst row, 16 units were refused and MPP marked 70
pictures damaged, so 122 came out. Output resumed at the next IDR.

## Scale and buffers (RGA)

**Cost.** NV12 to RGB888 with a letterbox, p50, buffer import included: 4.67 ms from 1080p to
416×416 and 9.71 to 10.06 ms from 2560×1920 to 640×640, with the slowest 1 % up to 13.8 ms at
three cameras. Copying the result into the NPU input took 1.01 to 1.27 ms
([Frames kept on the device](../frames-on-the-device.md)).

**The colour range came from the destination buffer and defaulted to limited.** For a camera
whose stream flags full range, the hardware path came out darker: fitted against software
decode, slope 1.1657 and intercept −19.27. Setting the conversion mode on the source did
nothing; on the destination, the fit was slope 1.005, intercept −0.55. One full-range camera.

**librga wrote to standard output.** The line `rga_api version 1.10.5_[11]` appeared when a
session opened.

**Buffers it accepted.** dma-buf descriptors from all four heaps; 500 jobs on the `system`
heap had no failure. User virtual addresses failed with `rga map sgt failed`. Also refused: a
2560 → 128 pixel scale ("1/16x to 16x") and an RGB888 row 642 wide ("not a multiple of 4").

**The buffer pool.** Four RGB slots per stream from the `system` heap. With every slot held on
purpose, 34 of 40 calls got none; after release, leasing resumed. No live run ran out.

## The inference runtime (RKNN)

**An input in the wrong layout returned success, and the previous frame was run again.** A
uint8 NCHW buffer given to `rknn_inputs_set` returned 0, and `rknn_run` then succeeded on the
earlier input. The only sign was two lines on the error output (`Meet unsupported src layout
for normalize: NCHW`, `normalize error(-1)`). NHWC uint8 worked. The toolkit took the opposite
layout for calibration arrays.

**One quantisation scale per output tensor.** Six stock exports whose single output carried
pixel-range boxes and 0-to-1 scores together converted to 8-bit, ran with no error and kept a
box cosine of 0.998 against float. None gave a detection at 0.3 or above. Exports with boxes
and scores in separate tensors detected. YOLOX, whose one tensor carries raw regressions, kept
detecting, with scores in steps of 0.0253 to 0.0278.

**8-bit against half-float, in the bench harness.** One context, `schedutil`:

| Model | 8-bit run | Half-float set + run | Passes a second, 8-bit / half-float |
|---|---|---|---|
| YOLOX-s 640 | 99.0 ms | 64.5 + 244.1 ms | 9.89 / 3.23 |
| YOLOX-tiny 416 | 43.4 ms | 37.2 + 81.7 ms | 23.9 / 8.44 |

Cairn's backend opened 8-bit files only. Reading a split head's outputs as 8-bit integers
from bound memory, and the sync call each output then needed, is in
[Frames kept on the device](../frames-on-the-device.md).

**Graphs that converted and then failed on the board.** RF-DETR nano in half-float logged
`Unsupport CPU op: GridSample in this librknnrt.so` and took SIGSEGV. A YOLO26 end-to-end head
in half-float, which the simulator reported as matching, returned boxes near the origin. In
the simulator alone, 8-bit RF-DETR had a score error of 0.09 to 0.25 and 8-bit YOLOX-nano had
recall 0.00; neither was run on the board.

## Contexts, governor and budgets

**Budgets.** Looped clips, each camera sampled 1.875 times a second, two 300-second runs per
count (one run at one context), `schedutil`, no recording beside it. A count held when no
camera lost a sample (552 per camera). More in [Using the NPU fully](../using-the-npu.md).

| Model | Contexts | Held | First count that missed | Budget, passes a second |
|---|---|---|---|---|
| YOLOX-s 640 | 1 | 4 cameras | 5 (477 of 552) | 7.5 |
| YOLOX-tiny 416 | 1 | 9 | 10 (534) | 16.875 |
| YOLOX-s 640 | 2 | 5 | 6 (502, 502) | — |
| YOLOX-tiny 416 | 2 | 13 | 14 (548, 549) | 24.375, in Cairn's profile |
| YOLOX-s 640 | 3 | 6 | 7 (484, 477) | 11.25, in Cairn's profile |
| YOLOX-tiny 416 | 3 | — | 13 (549, 549) | — |

Cairn's engine held three contexts. No budget was measured at `performance`. Seven YOLOX-s
640 cameras on three contexts missed at `schedutil` and were clean in one 120-second run at
`performance`. The board read `schedutil` through every budget run and was later found at
`performance`; the notes do not record what changed it.

**YOLOv9 and 640×384.** At three contexts and `performance`, two cameras ran with no lost
sample at 4.0 a second each on YOLOv9-s 640, 1.84 on YOLOv9-m 640 and 4.15 on YOLOv9-m 640×384;
the table is in [The right model for the load](../right-model.md). Each figure is one
120-second run, never repeated, so none is a budget.

## Pass times per model

Probe, one 1080p clip, nothing else running, `performance`, one run per build; then the
pipeline at one camera with three contexts.

| Model | `rknn_run` p50, one context | Passes a second, three contexts | NPU time per pass | Pipeline backend p50 |
|---|---|---|---|---|
| YOLOX-s 640 | 82.0 ms | 14.0 | 63.5 ms | 87.0–87.2 ms |
| YOLOX-tiny 416 | 29.9 | 40.9 | 21.5 | — |
| YOLOv9-t 640 | 43.4 | 20.9 | 42 | 45.1 |
| YOLOv9-t 640×384 | 27.2 | 34.4 | 25 | 28.0 |
| YOLOv9-t 416 | 20.8 | 50.9 | — | — |
| YOLOv9-t 320 | 13.3 | 74.9 | — | — |
| YOLOv9-s 640 | 85.0 | 11.2 | 83–84 | 86.8–87.0 |
| YOLOv9-s 416 | 38.9 | 26.7 | — | — |
| YOLOv9-s 320 | 23.7 | 41.9 | — | — |
| YOLOv9-m 640 | 196.3 | 5.0 | 194–196 | 198.4–198.9 |

The three-context column times `rknn_run` only. NPU time per pass is derived from the driver's
load figure in pipeline runs. At 640×384 it was 50 ms for YOLOv9-s and 117 ms for YOLOv9-m.
At `schedutil`, one context: YOLOX-tiny 416 39 to 44 ms, YOLOX-s 640 96 to 100. On the board's
CPU the float model took 523.1 ms (tiny 416) and 1,945.8 ms (YOLOX-s 640) a pass.

## Model conversion for this chip

**What the toolkit offers.** 8-bit and half-float tensors only; weights quantised per channel,
activations per tensor. An operation that fell back to the CPU showed only in a build table. Two builds of one
model differed by 105 to 240 bytes with the same results, so Cairn published the file it had
scored.

**The recipe Cairn ended with for YOLOv9** (models from a rewrite whose repository carries an
MIT licence file; see [the differences page](../differences.md) on its weight files). For YOLOv9-t and -s
the first class convolution's outputs were clamped at ±32 before their activation: one or two
of 80 channels reached 85 to 627 against a median of 6 to 7. YOLOv9-m had no such channels and
was left unclamped. Calibration used COCO frames: `mmse` on 100 for YOLOv9-t, `normal` on 200
for -s and -m. Every such build placed every operation on the NPU.

| COCO AP, simulator, 5,000 images | YOLOv9-t | YOLOv9-s | YOLOv9-m |
|---|---|---|---|
| Half-float | 38.22 | 46.57 | 51.13 |
| Plain 8-bit | 34.37–36.33 | 37.70 | 50.82 |
| Clamp (±32; ±64 for -m), `normal`, 200 frames | 37.71 | 46.18 | 50.82 |
| Clamp, `mmse`, 100 frames | 37.90 | 46.14 | 49.86 |

The plain YOLOv9-t range covers three algorithms, COCO and home-camera frames, and 20 to 200
frames. One run per build; the notes put calibration-set noise at about ±1 AP. YOLOv9-t at
640×384 scored 35.88 in float, and in 8-bit 35.41 (`normal`, 200 frames) and 35.51 (`mmse`,
100 frames).

**Half-float layers.** With two class convolutions in half-float, YOLOv9-t scored 37.54 to
37.95. The toolkit's automatic mode moved 312 of 404 operations and scored 38.10. The clamp
reached 37.90 with none. No half-float build was run on the board.

## Simulator, a second model, restarts and memory

**Simulator against board.** On 500 COCO images, AP on the board against the simulator was
41.65 against 41.58 (YOLOv9-t), 50.17 against 49.49 (-s) and 54.87 against 55.21 (-m); more in
[The right model for the load](../right-model.md). One run per build.

**Two models on one NPU, and the embedding network.** Two YOLOv9-m detectors (640×384 and
640), one camera each, were clean at 2.5 samples a second and replaced 118 at 3.65.
An 8-bit OSNet-x0.25 embedding network took 5.78 ms a run on the NPU and 15.6 ms a crop in
batches of eight on the Mali GPU. Single 120-second runs; see
[Tracking at low frame rates](../tracking.md).

**Starts, memory and temperature.** Thirty container starts in a row showed no drift, and 117
on another day showed no fallback to the CPU. At nine YOLOX-tiny 416 cameras on one context,
available memory was 2.43 GB at the lowest of 2.73 GB idle, at 33.8 °C
([Memory](../memory.md)).

## Not tested

- Seccomp or Landlock filtering on this kernel. Every container ran with seccomp unconfined.
- H.265 through MPP. Only H.264 was bound and run.
- The mainline kernel's decoder and scaler drivers, any other kernel, any other RK35xx chip.
- Whether librknnrt may be redistributed. Cairn fetched it at first start on the assumption
  that it may not; no licence text was read for that.
- Any run with both models (detector and embedding network) longer than two minutes.
- Any budget at `performance`. Any YOLOv9 or 640×384 run longer than 120 seconds, or repeated.
- 8-bit RF-DETR and 8-bit YOLOX-nano on the board; accuracy of any 640×384 build on the board.

## In Camera Assistant

- **The NPU, MPP and RGA all rest on Rockchip's kernel,** as the Rockchip module does in the
  [detection plan](../../plans/detection.md). Cairn has no figure for the mainline drivers.
- **Open question 4 has a partial answer on this kernel.** Under podman, the NPU runtime opened
  without `/proc/device-tree`; MPP failed every init without it. The six nodes are the device
  entries. Nothing was run in a Home Assistant app container.
- **The runtime reported errors only on its error output, and some calls returned success.**
  `Backend::run` takes a host tensor; Cairn checked its layout before the call.
- **`Backend::sibling` is the runtime's duplicate call.** Cairn's budgets were measured at
  `schedutil` with two or three contexts; the plan measures them again and records the governor
  they were measured under.
- **The clamp belongs to the model-builds step.** Without it YOLOv9-t and -s lost 2 to 9 AP.
- **The target and its simulator gave different results here,** and the plan scores on the
  target itself before release: one graph the simulator
  reported as matching had wrong boxes on the board, and AP differed by up to 0.68.
- **Shipping the runtime (open question 3) stays open.** `Board::artifacts` matches Cairn's
  fetch at first start. Cairn fetched it that way on an assumption that it may not be
  redistributed; no licence text was read, so the assumption is untested.
