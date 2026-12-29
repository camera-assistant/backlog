# Qualcomm QCS6490

One Qualcomm QCS6490-class board (four A78 and four A55 cores) on mainline kernel 7.1.4,
with a Buildroot host that ran Cairn as a container. The NPU (Qualcomm's HTP, architecture v68)
was reached through QNN: ONNX Runtime 1.26.0, the `onnxruntime-qnn` provider 2.4.0 with QAIRT
2.48.40, and the `ort` crate 2.0.0-rc.12. Decode was FFmpeg 7.1's `h264_v4l2m2m` on the Venus
decoder. Everything is from that one board. Most figures are single runs of 60 or 300 seconds;
the longest run was 4.84 days with two cameras. Cairn's first quantised exports capped scores
and were replaced; "first export" and "re-exported file" below say which generation a figure
is from.

## The short version

| Question | What was measured |
|---|---|
| How was the NPU reached? | As a plugin execution provider of ONNX Runtime, with every vendor library from one public wheel. It needed the chip named in two settings and two library path variables. |
| How long did a pass take? | 8.5 to 58 ms by model with one camera. A second campaign on the same files read 0.76 to 1.44 times the first. |
| 8-bit or 16-bit activations? | 8-bit was 1.5 to 2.5 times faster in one campaign and 1.3 to 1.9 times in the other, with scores kept, for three YOLOX sizes. YOLOX-nano failed at 8 bits. |
| What are the ladder's budgets? | One was measured at a boundary, on an earlier file. Six are computed from a single-camera latency. |
| What stopped the NPU? | About 25 sessions since boot, twice. Only a reboot cleared it. |
| What did the hardware decoder need? | Parameter sets at open, and no more than four 5 MP streams. |

## Devices and container needs

**The mainline kernel had what was needed.** With no fastrpc patch carried: fastrpc was built
in, DMA-BUF heaps were present (no ION), both DSP remote processors ran, and the Venus encoder
and decoder nodes were present with firmware `qcom/vpu-2.0/venus.mbn`.

**The RPC nodes and the decoder nodes were granted apart.** The fastrpc nodes were
`root:root 0600`. The host's DSP grant covered them and `/dev/dma_heap/system` only. In the
container `/dev/video0` and `/dev/video1` were visible and returned EPERM, and a camera whose
profile named the hardware decoder reported "Detection failed" until both were granted.

**The library set.** `libcdsprpc.so` was built from the open `quic/fastrpc` source (v1.0.4
needed libyaml and libbsd to configure) with the DSP search path `/usr/lib/dsp/cdsp` compiled
in, which supplied `fastrpc_shell_0`. `cdsprpcd` was not running and was not needed. From the
`onnxruntime-qnn` aarch64 wheel (`cp312-manylinux_2_34_aarch64`, glibc 2.34 or later; the board
had 2.43) the image took `libQnnHtp.so`, `libQnnHtpV68Stub.so`, `libQnnSystem.so`,
`libQnnHtpPrepare.so` (89 MB on disk) and `libonnxruntime_providers_qnn.so`. The DSP skeleton
`libQnnHtpV68Skel.so` reached the host by operator upload.

## Decode

Hardware decode of two streams cost about 2 % of a core, and sessions past four 5 MP streams
opened and decoded nothing; both are in [Cheap decode](../cheap-decode.md). All of it is H.264.

**The open sequence Cairn ended with.** Opened on a live stream with no parameter sets, the
decoder's open did not return, or it opened and returned no frame (761 access units in, 0 out).
Cairn then started each stream in software, collected SPS and PPS from the stream (across
access units, waiting up to 900), opened the hardware decoder with them on its own thread under
a 3-second deadline, and switched at the next IDR. A decoder that returned no frame in 400
access units raised its own error.

## Scale and buffers

Mainline Venus has no scaler. Scaling a 5 MP frame from the decoder's buffer on the CPU took 49
to 51 ms and about 10.7 ms through a GPU upload; see
[Frames kept on the device](../frames-on-the-device.md).

**A GPU path with no copy was proven in two halves that were never joined.** Driving V4L2
directly, Venus reported linear NV12 with stride 2560, one plane and no UBWC, `REQBUFS` granted
18 buffers, and the exported buffer was accepted as an EGL external texture. Scaling 2560×1920
to 640×640 on the GPU took 0.55 ms, 0.60 ms with readback. The import of a real Venus buffer
and the scaling of a test pattern ran as separate programs. FFmpeg's decoder could not supply
the buffer: a `get_format` callback did not fire and `DRM_PRIME` appears nowhere in FFmpeg
7.1's V4L2 M2M code. Decode into GPU scale into inference with no copy was not built.

**The GPU was not up on the headless image.** Nothing loaded `msm.ko`; the driver needed
`msm.separate_gpu_kms=1`; the GPU's SMMU lost a boot race and needed a re-probe; unbinding a
half-probed driver gave a kernel oops once. Freedreno (Mesa 22.3.6, Adreno 643L) offered zero
EGL configs when a pbuffer bit was requested. The user-space bundle was about 170 MB, and
container builds left the GPU scaler compiled out.

## The inference runtime

**Reaching the NPU.** The provider library was loaded through ONNX Runtime's plugin API with
`backend_type=htp`, `soc_model=35` and `htp_arch=68`. Without the last two, platform detection
failed with "Failed to get HTP arch".

**Without two path variables the session ran on the CPU.** `ADSP_LIBRARY_PATH` and
`DSP_LIBRARY_PATH` point at the directory holding `libQnnHtpV68Skel.so`, written `"/path/dsp;"`
with the trailing semicolon. Without them the provider loaded and every node ran on the CPU
with no error; see [What silently undoes a saving](../silent-failures.md).

**Graphs the NPU refused or crashed on** (provider 2.4.0):

| Graph | Result |
|---|---|
| Two "int8" models quantised only at Conv and MatMul | Mass `backendValidateOpConfig` 3110 errors; "MaxPool with domain com.ms.internal.nhwc … was not selected by that EP" |
| yolov10n, fully quantised, with its selection tail | Prepared, then exit code 139 at the first pass |
| RF-DETR nano | Refused at load for `GridSample` |
| YOLOX, every operator type quantised | Ran on the NPU except the `Slice` operators of the Focus layer |
| 18 re-exported opset-21 graphs, 8-bit and 16-bit | All accepted |

**Graph compile and the cached context.** Opening a session took 1,125 ms on the NPU against
142 ms on the CPU for YOLOX-nano. A cached compiled context ran in one development image only;
see [Using the NPU fully](../using-the-npu.md), which also has the session limit (about 25
sessions since boot, twice, cleared only by a reboot) and process exit during the vendor's
release (an abort in roughly one run in four until releases went through one thread). The
session-limit state looked like this: once, `failed to map buffer` in the kernel log and
error 6001 at every execute; once, passes at the CPU rate while the start-up model check
still passed.

**Proving NPU execution.** Cairn accepted NPU execution when a pass was at least 3 times faster
than a CPU pass of the same model. The CPU side read from 40.63 ms to 202.53 ms for one
YOLOX-nano file between set-ups, and the notes do not reconcile them. A "CPU" baseline opened
in the process that had loaded QNN ran on the NPU (65.4 ms where the session pinned to the CPU
read 2,568.54 ms), and Cairn moved the baseline to a child process; see
[What silently undoes a saving](../silent-failures.md).

## Capacity

Governor, performance mode, the engine ceiling and the budget-from-latency comparison are in
[Using the NPU fully](../using-the-npu.md). In short: a pass took 8 to 12 ms at `performance`
and about 19 ms at `schedutil`; `sustained_high_performance` held 14.0 ms where the default
mode flipped between about 17 and 26 ms, in one 60-second probe; the engine topped out near 78
passes a second with YOLOX-nano. The ceiling and boundary runs used first exports, software
decode and one context, outside the container. The Qualcomm notes give their governor as
`performance`; a later check found it not recorded in the capacity note itself.

**The ladder's budgets.** Passes a second. "Computed" is 1 / (p50 + about 1.3 ms), capped near
75, from the first campaign's p50 in the next section.

| Rung | Budget in the ladder | From | Same sum on the second campaign |
|---|---|---|---|
| yolo26m, 16-bit, optional download | 18.5 | computed | 17.0 |
| yolo26s, 16-bit, optional download | 27.1 | computed | 23.8 |
| YOLOX-m, 8-bit | 25.0 | computed | 32.7 |
| YOLOX-s, 8-bit | 54.1 | computed | 54.8 |
| yolo26n 416, 16-bit, optional download | 73.5 | computed | 64.7 |
| YOLOX-tiny, 8-bit | 74 | computed (the sum gave 101; held under 75) | 73.3 |
| YOLOX-nano, 16-bit | 75 | boundary run on the earlier file, carried over | — |

YOLOX-nano's 75 is 40 cameras at 1.875 a second, clean in three 300-second runs on the first
export. It was carried to the new file because its p50 of 10.38 ms "matches"; the second
campaign read 14.47 ms. The ladder names the hardware decoder; the boundary cells used
software decode, and no cell opened more than eight hardware sessions.

**Three rungs from a family whose model card names AGPL.** Cairn's notes label the yolo26 rows
"AGPL" or "AGPL/Enterprise", from a developer's reading of the family's model card, which they
noted as AGPL-3.0 for "code AND weights". On that reading, Cairn kept the three rungs as files
the operator installs apart: out of the repository and the container image, and skipped with a
warning while absent. The reading was not reviewed. They are 16-bit because files of this family, with
boxes and scores in one output, scored exactly 0.0000 at 8-bit activations (the output took a
scale of about 2.75, which left no score codes) and kept 92 to 138 codes at 16 bits.

## Timing per model

One camera at 30 a second, software decode, governor at `performance`, default performance
mode, 60 seconds, one run per campaign. Both campaigns used the same re-exported files. The
rungs of the ladder, p50 / p95 in ms:

| Model | First campaign | Second campaign |
|---|---|---|
| YOLOX-tiny, 8-bit | 8.55 / 12.20 | 12.34 / 13.10 |
| YOLOX-nano, 16-bit | 10.38 / 11.08 | 14.47 / 15.25 |
| yolo26n 416, 16-bit | 12.30 / 12.59 | 14.16 / 14.93 |
| YOLOX-s, 8-bit | 17.17 / 17.74 | 16.94 / 17.71 |
| yolo26s, 16-bit | 35.65 / 36.35 | 40.79 / 41.57 |
| YOLOX-m, 8-bit | 38.62 / 39.14 | 29.29 / 38.39 |
| yolo26m, 16-bit | 52.83 / 55.06 | 57.67 / 58.71 |

Across all files measured, the second p50 was 0.76 to 1.44 times the first, unexplained.

**8-bit against 16-bit activations.** p50 in ms:

| Model | First: 8-bit / 16-bit | Ratio | Second: 8-bit / 16-bit | Ratio |
|---|---|---|---|---|
| YOLOX-s | 17.17 / 42.70 | 2.49 | 16.94 / 32.75 | 1.93 |
| YOLOX-tiny | 8.55 / 12.78 | 1.49 | 12.34 / 16.12 | 1.31 |
| YOLOX-m | 38.62 / 58.35 | 1.51 | 29.29 / 47.70 | 1.63 |

Against the float model on the CPU, the 8-bit files' person scores had median ratios of 1.021
(s), 0.999 (m) and 1.004 (tiny). YOLOX-nano at 8 bits read 0.268, with 14 of 23 person frames
below half the float score. On the NPU, 8-bit scores read up to 18 % higher than the same file
on the CPU, which was left unresolved. 8-bit graph input was 18 to 20 % slower on this NPU; see
[Frames kept on the device](../frames-on-the-device.md).

## Model conversion for this chip

**The score defect that showed only on the NPU.** The provider set every 16-bit sigmoid output
to scale 1/65536 when it built the graph, logged at verbose level only, while the file kept
its calibrated scale. Scores came out multiplied by the calibrated ceiling: 0.799 on the CPU
times 0.810 matched the 0.613 to 0.685 band on the NPU. No CPU run showed it, and the pass-time
ratio had passed.

**The export changes that fixed scores.** Every operator type quantised except `Cast`,
per-channel 8-bit weights, true min/max calibration in place of averaged maxima, ONNX Runtime's
`get_qnn_qdq_config`, and class-score sigmoids pinned to scale 1/65536 at 16 bits and 1/256 at
8 bits. A gate failed any file whose score sigmoid's largest value `(qmax − zp) × scale` was
below 0.95 or whose quantise and dequantise nodes disagreed on scale. Each file was then
compared on the NPU with the same file on the board's CPU, frame by frame over three clips: all
12 passed in both campaigns, and the defective file, as a control, showed a plateau at 0.578
against 0.913 both times.

## Long runs, memory, licence terms

**Long runs.** The longest was 4.84 days in the container with two real cameras at `schedutil`:
no restart, and the NPU reported available in all 6,964 samples.

**Memory.** After that run the process held 1,050.7 MB RSS; with four changes and a host
huge-page setting it read 480.7 MB PSS on one boot. One later pass over the notes puts those
changes in Cairn's releases and another finds them in a development image only. See
[Memory](../memory.md).

**Licence terms of the vendor libraries: a developer's working theory.** No lawyer reviewed
this, and it is not a statement of what the licence allows. A Cairn developer read the licence
PDF that comes inside the `onnxruntime-qnn` 2.4.0 wheel. The clause they went by is § 1(iv):
"distribute and sublicense the Software solely in object code format and as incorporated in
Your software application … For the avoidance of doubt, nothing herein grants You a license to
distribute or sublicense the Software on a standalone basis." Their theory was that libraries
taken from that wheel could go inside an application image, with the wheel's three notice
files (`Qualcomm_LICENSE.pdf`, `ThirdPartyNotices.txt`, `LICENSE`) beside them and unmodified,
and could not be offered as an archive or image on their own. Their evidence was that clause
and that the wheel is published openly. An earlier, stricter theory had come from the
agreement on the vendor's account-gated SDK download, which is a different channel with a
different text. The same PDF also has terms on reverse engineering, a list of prohibited
uses, and withdrawal of the grant, which the developer noted and did not analyse.
`libcdsprpc.so` was built from the open `quic/fastrpc` source and is not from the wheel.

## Not tested

- Anything after the last recorded measurement on this board: every later Cairn change (more
  than one context, 8-bit outputs, rectangular inputs, newer model families) ran on the RK3566.
- The performance mode for longer than 60 seconds, with temperature or power recorded, at
  `schedutil`, or on any other model. No budget was measured under it.
- H.265.
- More than eight hardware decoder sessions at any resolution, five 5 MP sessions, and the
  decoder's limit for substreams.
- Budgets on the current model files at a boundary; any boundary run in the container, with
  hardware decode, or with one thread.
- Tracking, or the embedding network, on this board.

## In Camera Assistant

- **The plan lists this module as "Later", with decoding "to be settled"**
  ([detection plan](../../plans/detection.md), "First modules"); the V4L2 path and GL scaler go to `camera-assistant-qualcomm`.
- **Device entries are open question 4.** Here: the fastrpc nodes, `/dev/dma_heap/system`, `/dev/video0`, `/dev/video1`. Visible-but-EPERM fits `Board::preflight`.
- **The open sequence fits inside `DecodeStage`,** whose `push` receives every access unit.
- **The plan takes health's CPU baseline in a process that never loaded the accelerator's runtime.** Here it had to be a process that had not loaded QNN.
- **The ladder comes along and its budgets are to be measured again,** as the plan says; six of seven here are sums on a latency.
- **The model-builds step names YOLOX nano, tiny and small, ships a size only where it passes the accuracy check on the target, and chooses the widths of weights and activations per target and model.** Here nano failed at 8-bit activations, and the yolo26 rungs are from a family the plan excludes.
