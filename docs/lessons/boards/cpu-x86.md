# CPU and x86

Detection with no accelerator: ONNX Runtime's CPU provider (1.24.x linked statically at first,
1.26.0 later, through the `ort` crate 2.0.0-rc) and FFmpeg software decode. Three hosts appear:
a 32-thread x86 desktop with AVX-512 VNNI, the QCS6490's cores (4×A78 + 4×A55) and the RK3566's
cores (4×A55). Most figures are single runs, thread counts were not recorded for most of them,
and the governor differed between rows. No Intel, AMD or NVIDIA graphics device was in any run.

## The short version

| Question | What was measured |
|---|---|
| How long is a CPU pass of a small model? | YOLOX-nano 416 float: 7.56 ms on the desktop, 44.5 ms on the QCS6490. YOLOX-tiny 416 float on the RK3566: 523 to 691 ms. |
| Did one camera fit on an RK3566 with no NPU? | Not at Cairn's lowest continuous rate (1.875 passes a second): YOLOX-tiny completed 1.13 to 1.35, on 3.2 of 4 cores. |
| Was INT8 faster on a CPU? | Not on x86: the same time for YOLOv10n, 1.6 times slower for YOLOX-nano, and detections changed. |
| Was 8-bit graph input faster on a CPU? | Yes for the one model tried: 21.3 against 25.8 ms on x86, 145.4 against 158.9 ms on the QCS6490's cores. |
| What did software decode cost? | About 8 % of an x86 core for a 2560×1920 stream; 10 to 20 % of a core on the QCS6490; 55.5 ms a picture at that size on one RK3566 core. |
| Did hardware decode run on Intel or NVIDIA? | No. The code was written and never decoded a frame on such hardware. |

## Decode

**Software decode per host.** FFmpeg's software decoder.

| Host | Stream | What ran | Result |
|---|---|---|---|
| x86, one pinned core | 2560×1920, 19.9 a second | decode alone, minimum of two runs | 79.5 ms of CPU per second of video, about 8 % of a core |
| x86 desktop, 32 threads | 2560×1920, 20 a second, 90 s | whole detector: every frame decoded, 5 passes a second of a 640×640 model | 114 % of a core; an earlier Python detector on the same clip, 840 % |
| QCS6490, 2 threads | 1920×1080 at 30 a second; 2560×1920 at 20 | decode to nowhere | about 10 % of a core; about 20 % |
| RK3566, one thread | 2560×1920 at 20 a second; 1920×1080 at 30 | decode to nowhere, no scaling | 18.0 pictures a second (55.5 ms each); 66.4 (15.0 ms) |
| RK3566, one thread | 640×360 and 640×480, 15 a second | the same | 345 and 262 a second (2.9 and 3.8 ms) |
| RK3566, in Cairn's pipeline | 640×480 arriving at 15.42 a second, 311 s | decode beside the NPU engine | 13.63 a second completed, 464 units shed |
| RK3566, in Cairn's pipeline | 2560×1920, other cameras running | software decode in the pipeline | 1.57 pictures a second, 17.28 units a second shed |

The 840 % against 114 % comparison is one run on one clip; how much of either figure was decode
was not measured. The RK3566 one-thread rows are one run under `performance`. The pipeline rows
ran under `schedutil` and were not broken down into decode, conversion and load from other
cameras. Per-camera cost in multi-camera runs is in [Cheap decode](../cheap-decode.md).

**VAAPI, Quick Sync and NVDEC decode never ran on hardware.** Cairn has three FFmpeg hardware
decode paths for Intel and NVIDIA, with scaling on the device before download. The development
container and CI had no `/dev/dri` and no CUDA, so every device open failed and the software
path ran. A unit test covers only that a missing device returns an error.

## The inference runtime

**INT8 on x86 gave no speed and changed detections.** Static INT8 (QDQ) files from ONNX
Runtime's quantiser, against float on the same desktop. YOLOv10n 640: about 26.9 ms float and
about 27.2 ms INT8, the file 9.48 MB against 2.95 MB, 5 of 8 held-out detections matched.
YOLOX-nano 416: 7.56 ms float and 11.83 ms INT8; float found 6 detections on 10 held-out
frames, INT8 found 1, of a class float did not report. Cairn kept float models on its CPU path.

**Every score exactly 0.500.** YOLOv10n with all 83 convolutions quantised returned 0.500 (the
sigmoid of 0) for every detection, with no error. Bisecting traced it to the 3 convolutions of
the class head; with those left in float and 80 of 83 quantised, scores returned. Calibration
was 200 frames from one static camera scene. A YOLOX-nano trial returned a constant 0.393 on 3
of 6 held-out frames. ONNX Runtime's symbolic shape inference failed on YOLOv10's TopK tail and
was skipped.

**8-bit graph input was faster on CPUs.** YOLOX-s 640 with 8-bit activations, its input
quantise node removed so the graph took bytes: 21.3 against 25.8 ms on x86 and 145.4 against
158.9 ms on the QCS6490's cores. On the Qualcomm NPU the same change was 18 to 20 % slower.

## Timing

**CPU pass time per model and host.** p50 or a single reading, as the notes give it.

| Host | Model | File | Time per pass |
|---|---|---|---|
| x86 desktop | YOLOX-nano 416 | float | 7.56 ms |
| x86 desktop | YOLOv10n 640 | float | about 27 ms |
| x86 desktop | YOLOX-s 640 | quantised, 8-bit activations | 25.8 ms |
| QCS6490 cores | YOLOX-nano 416 | float | 44.5 ms |
| QCS6490 cores | YOLOX-nano 416 | quantised, 8-bit activations (file later replaced) | 40.63 and 42.95 ms in a bench; 44.0 to 45.5 ms in the detector; 199 and 202.53 ms in the engine process under `schedutil` |
| QCS6490 cores | YOLOX-nano 416 | quantised, 16-bit activations | 212 ms (file later replaced); 178.97 and 182.27 ms beside a 30 a second software decode |
| QCS6490 cores | YOLOX-s 640 | quantised, 8-bit activations | 158.9 ms |
| QCS6490 cores | YOLOv10n 640 | INT8, made for the CPU | 137.2 ms |
| QCS6490 cores | YOLO26s 640 | quantised, 16-bit activations (file later replaced) | 1112 ms beside decode |
| QCS6490 cores | YOLO26m 640 | quantised, 16-bit activations | 2568.54, 2763, 2923, 3049 and 3192.66 ms (five start-up readings) |
| RK3566 cores | YOLOX-tiny 416 | float | 523.1 ms idle; p50 650 to 666 ms (p95 726 to 743) with one camera decoding; 690.85 ms at a later start-up |
| RK3566 cores | YOLOX-s 640 | float | 1,945.8 ms idle; p50 2206 to 2314 ms (p95 2491) with one camera decoding |

A start-up reading on the RK3566 was 1,955 ms while nine camera pipelines were starting. Two
lower QCS6490 readings (about 12 and 13.5 ms) came from a process with the NPU provider loaded,
were not re-examined, and are left out; see
[What silently undoes a saving](../silent-failures.md).

**One camera on an RK3566 with no NPU.** One 1920×1080 camera at 30 a second, software decode,
float models, runs of four to five minutes. YOLOX-tiny 416: 1.13 to 1.35 passes a second (298
passes in 4.5 minutes), the process at 316 % of 400 % and 372 to 374 MB. YOLOX-s 640: 0.38 to
0.40 (119 passes in 5 minutes), 353 % and 429 MB. On a quiet scene the board ran 0.2 passes a
second at 142 %. The headline is in [The right model for the load](../right-model.md).

**The embedding network on ARM cores.** OSNet-x0.25 at 256×128 on the RK3566, p50 in ms for
each crop, `performance`, one run per row. Its use is in
[Tracking at low frame rates](../tracking.md).

| Runtime | Float, 1 thread | Reduced, 1 thread | Reduced, 2 threads |
|---|---|---|---|
| ONNX Runtime | 69.14 | INT8 41.46 | 31.74 |
| ncnn | 46.40 | 16-bit float 22.43 | 16.74 |
| MNN | 46.20 | 16-bit float 24.14 | 15.91 |
| LiteRT | 40.11 | INT8 19.71 | 12.60 |

ONNX Runtime float on two threads took 45.66 ms. At 128×64 on one thread ONNX Runtime float took
19.93 ms and LiteRT INT8 5.52 ms. In an earlier run beside a live recorder, four ONNX Runtime
threads were slower than two (float 45.76 against 43.39 ms, INT8 32.28 against 30.66). The INT8
files were calibrated on synthetic images (cosine 0.88 to 0.89 against float) and used for
timing only.

## Building and linking ONNX Runtime

**The static archive did not link against an older C library.** The prebuilt static ONNX
Runtime 1.24.x was compiled against glibc 2.38 or later. On Debian 12 (glibc 2.36) the final
link failed with undefined references to `__isoc23_strtol` and its siblings. Cairn added four
forwarding functions to `strtol`, `strtoll`, `strtoul` and `strtoull`, and the link passed
(19.9 MB stripped). On the QCS6490 Cairn loaded `libonnxruntime.so` at run time instead.

**A library search path did not reach the bundled libraries' own dependencies.** A binary
linked with a search path to a bundled FFmpeg tree built cleanly, found `libavformat` at start
and failed on `libswresample.so.5`. The linker had written `RUNPATH`, not `RPATH`. Linking with
`--disable-new-dtags`, or setting `LD_LIBRARY_PATH`, resolved it.

**The first clean build failed on packages the development container already had.** The first
CI run failed at `openssl-sys` (the runtime's build script downloads over TLS), the second on a
missing pkg-config file for `libavdevice`. The FFmpeg binding supported FFmpeg 6 and 7; Debian
12 ships 5.1.

**The upstream download location answered 404.** The ONNX Runtime 1.26.0 release address
answered 404 for a time and image builds failed. Builds were restored from a mirrored aarch64
archive of 1.26.0 and, for x64, from the `Microsoft.ML.OnnxRuntime` 1.26.0 package on NuGet,
both checked against pinned sha256 values.

## Not tested

- Intel graphics or an Intel NPU, for decode or inference. Cairn has no OpenVINO or Quick Sync
  inference code.
- AMD or NVIDIA hardware.
- A Raspberry Pi.
- The smallest YOLOX (nano) on the RK3566's CPU.
- Any camera-count budget on a CPU.
- A thread sweep for detector passes.

## In Camera Assistant

- **The CPU module is the same stack.** The [detection plan](../../plans/detection.md) makes
  the CPU module (software decoding, ONNX Runtime on the CPU, the YOLOX ladder) the reference
  in CI on x86-64 and aarch64. Cairn's CPU path was that stack with float models.
- **A benchmark, not a profile, fits what was seen.** The plan benchmarks CPU hosts because
  they differ too much for profiles. One file on one board read 40.63 to 202.53 ms across
  governors and processes.
- **The plan's Green figure for the smallest model is still to be measured.** The plan cites
  Cairn's YOLOX-tiny figure and leaves what a Green or Raspberry Pi 4 carries "with the smallest
  model, continuously or only on motion" to be measured. Cairn measured one camera with
  YOLOX-tiny at 1.13 to 1.35 passes a second and nothing smaller.
- **The Intel module starts from nothing measured.** The plan has Quick Sync or VAAPI decoding
  and OpenVINO inference, and open question 8 weighs OpenVINO directly against ONNX Runtime's
  OpenVINO provider, which reuses Cairn's engine. Cairn has no OpenVINO code, and its VAAPI and Quick Sync decode
  code never ran on hardware.
- **Builds meet the C library choice.** [Project setup](../../plans/project-setup.md) keeps
  the image on glibc, builds the server's binaries static on musl, and builds detection modules
  against what their runtime needs. Every build on this page was against glibc, and the static
  link failed on a glibc version difference.
- **The plan pins models and vendor runtimes; it does not say where ONNX Runtime comes from.**
  Its licence rules cover Rust dependencies, FFmpeg (a build without the GPL parts), models and
  closed runtimes;
  models and downloaded runtimes carry a pinned sha256. Cairn's ONNX Runtime download failed
  once at its upstream address.
