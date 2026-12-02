# Lessons from Cairn

[Cairn](https://github.com/bbangert/cairn-nvr) is a prototype recorder with NPU detection on
two small boards. Its detection engine is the starting point for Camera Assistant's detection
modules ([detection plan](../plans/detection.md)). These pages record what Cairn measured
about doing detection cheaply, and how each result fits Camera Assistant's architecture.

They are a record of experiments, not a design. Each finding says what was tried and what the
result was. Most results are single runs on one board, and each chapter states the limits of
its evidence. Nothing here was run on Camera Assistant: the "In Camera Assistant" section of
each chapter is a reading of the plans.

## Chapters

| Chapter | What it covers |
|---|---|
| [Work not done](work-not-done.md) | Decoding every frame, sampling, the motion gate, detecting on the substream |
| [Cheap decode](cheap-decode.md) | Hardware and software decode cost, and four ways hardware decode went wrong |
| [Frames kept on the device](frames-on-the-device.md) | Where the frame is scaled, how it reaches the NPU, how outputs are read, the time offset between two streams |
| [Using the NPU fully](using-the-npu.md) | One job at a time, several contexts, the CPU governor, load past the ceiling, restarts |
| [The right model for the load](right-model.md) | Model ladders and budgets, a rectangular input, 8-bit models that keep their accuracy, detection on a CPU |
| [Tracking at low frame rates](tracking.md) | What following people costs and gains at 1 to 5 looks a second, on a Home Assistant Green |
| [Memory](memory.md) | Where the memory of a decoding and detecting process was, and what each change saved |
| [What silently undoes a saving](silent-failures.md) | Work that ran on the wrong device, and models that ran and scored wrongly, with no error |
| [Where the results and the plans differ](differences.md) | Every place a result needs something the plans do not have, or sits against a plan statement |

Figures for one board in detail (timing tables per model, device and container needs, vendor
runtime behaviour, the conversion recipe for that chip) are in the board pages:

| Board page | Hardware |
|---|---|
| [Rockchip RK3566](boards/rockchip-rk3566.md) | Home Assistant Green, on Rockchip's kernel: MPP, RGA, RKNN |
| [Qualcomm QCS6490](boards/qualcomm-qcs6490.md) | Mainline kernel: Venus through V4L2, the NPU through ONNX Runtime's QNN provider |
| [CPU and x86](boards/cpu-x86.md) | No accelerator: ONNX Runtime on the CPU, software decode |

## The largest effects

| What was tried | Result | In Camera Assistant |
|---|---|---|
| Giving the decoder only the frames to be analysed | Person recall 0.42 and 0.30, with no decoder error | Carries over: the contract sends every access unit |
| A motion gate on a still scene | 57 to 73 % of model passes skipped; none on a busy scene | Carries over inside the module; the plans do not set its constants, and step 2 adds zones and a changed area |
| Detecting on the substream | 10 to 12 % of a core per camera against 28 to 32 % on a 5 MP stream, software decode | Carries over; the two streams share a timeline where their sender reports show one clock |
| Hardware decode | About 2 % of a core for two streams against 10 % and 20 % each in software (QCS6490) | Carries over inside `DecodeStage`; on a Green it depends on Rockchip's kernel |
| Scaling next to the decoder instead of on the CPU | About 10.7 ms against 49 to 51 ms a frame (QCS6490); 4.7 to 10 ms on the RK3566's scaler | Carries over: decode and scale are one stage in one process |
| Reading model outputs as 8-bit integers | Fetch and decode 7.4 + 2.5 ms → 0.1 + 1.5 ms a pass (RK3566) | Fits inside `Backend` as a backend's own path |
| Three NPU contexts instead of one | Cameras held went from 4 to 6, and from 9 to 13 with two contexts (RK3566) | Carries over: `Backend::sibling` |
| A 640×384 input for 16:9 cameras | 37 to 40 % less NPU time; person AP50 50.6 against 50.7 | Carries over: width and height through `Board` and `DecodeStage` |
| Clamping outlier channels before 8-bit conversion | YOLOv9-t 34.4–36.3 → 37.7–37.9 AP, float 38.2 | Belongs to the model-builds step |
| Tracker motion changes at low frame rates | +3 points, no extra hardware | Carries over: arithmetic on boxes and timestamps |
| An embedding for every person box | MOT17 at 1 a second 34.9 → 44.4 | A second model in the module, after the MVP; the embedding stays there |
| Memory changes on a two-camera QCS6490 | 988 → 481 MB, most of it attributed to a host huge-page setting | The native memory belongs to the detection module; a process per camera has no measurement |

## How these pages were made

The findings were taken from Cairn's working notes, checked against the note each one cites,
and then checked again for any later experiment that changed the result. Where a later
measurement replaced an earlier one, only the later one is here. Findings that rested on
reasoning alone, or that were found by reading code and never seen running, were left out,
except two settings in [What silently undoes a saving](silent-failures.md), which say so.

Nothing in these pages is legal advice, and none of it was reviewed by a lawyer. Where a page
mentions a licence, it reports what a developer read in a file or on a web page and the
working assumption they took from it. That reading may be wrong or incomplete.
