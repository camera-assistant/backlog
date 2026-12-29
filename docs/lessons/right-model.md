# The right model for the load

What Cairn measured about which detection model to run for a given number of cameras, what
input shape to give it, and how to make it 8-bit without losing accuracy. Models are the
"Models" section and step 8 of the [detection plan](../plans/detection.md).

Accuracy figures are COCO AP on the 5,000 validation images unless a line says otherwise, and
most 8-bit Rockchip scores come from the vendor's simulator, not the board. Board figures are
from one RK3566 and one QCS6490. No accuracy figure comes from home-camera footage.

## The short version

| Question | What was measured |
|---|---|
| How many cameras does one model carry on an RK3566? | YOLOX-s 640 carried 6 and YOLOX-tiny 416 carried 13, each camera sampled 1.875 times a second. |
| What does a 640×384 input save on 16:9 cameras? | 37 to 40 % of the NPU time per pass. Person AP50 on 16:9 video was 50.6 against 50.7. On 4:3 material it was about 4 lower. |
| Does an 8-bit model keep its accuracy on the RK3566? | Not by default: YOLOv9-t fell from 38.2 to between 34.4 and 36.3. With one or two outlier channels clamped it scored 37.7 to 37.9. |
| 8-bit or 16-bit activations on the Qualcomm NPU? | 8-bit ran 1.3 to 2.5 times faster with scores within about 2 % of float for three YOLOX sizes. The smallest size failed at 8 bits. |
| Is 8-bit faster on an x86 CPU? | No. One model ran at the same speed and one ran 1.6 times slower, and both changed their detections. |
| Can an RK3566 detect on its CPU? | One camera with YOLOX-tiny 416 reached 1.13 to 1.35 passes a second using 3.2 of the 4 cores. |
| Does the simulator stand in for the board? | On the RK3566, AP differed by +0.07, +0.68 and −0.34 for three builds. One score defect appeared only on the Qualcomm NPU. |

## Model, camera count and input shape

**A ladder of models, chosen by camera count.** Cairn listed models from most to least
accurate, each with a budget in passes a second, and ran the most accurate one whose budget
covered the cameras. On the RK3566 the budgets were 11.25 passes a second for YOLOX-s 640
(6 cameras) and 24.375 for YOLOX-tiny 416 (13 cameras). With one NPU context they were 4 and 9
cameras. Each budget was the largest camera count that lost no sample in two 300-second runs
on looped clips, at the `schedutil` governor, with three NPU contexts (the 13-camera figure
was read from the two-context runs). Nothing was run above 1.875 samples a second per camera.

**The Qualcomm ladder's budgets are provisional except one.** YOLOX-nano 416 held 40 cameras
(75 passes a second) in three clean runs, on an earlier build of the model. The other six
budgets are arithmetic on a single-camera latency, and that latency read between 0.76 and
1.44 times its first value in a second run.

**Larger models on the RK3566.** One context for the pass time; three contexts and the
`performance` governor for the rate. Each rate is a single two-minute run, so none is a budget
in the sense above. AP is the 8-bit build in the simulator.

| Model and input | COCO AP | ms per pass | Highest rate with no lost sample, 2 cameras |
|---|---|---|---|
| YOLOX-s 640 | not scored here | 81.9 | 4.1 a second each |
| YOLOv9-t 640 | 37.9 | 43.4 | 9.65 (the clip's limit) |
| YOLOv9-t 640×384 | 35.5 | 27.2 | 9.5 (the clip's limit) |
| YOLOv9-s 640 | 46.2 | 84 | 4.0 |
| YOLOv9-s 640×384 | not scored | 50 | 7.1 |
| YOLOv9-m 640 | 50.8 | 196 | 1.84 |
| YOLOv9-m 640×384 | not scored | 117 | 4.15, with the NPU at 98 % |

**A 640×384 input for 16:9 cameras.** A 1920×1080 frame fills only 640×360 of a square
640×640 input; the rest is padding. On 16:9 video the rectangle scored the same for people
(AP50, float): 50.6 against 50.7 for YOLOv9-t, 55.2 against 55.2 for YOLOv9-s, 58.9 against
59.2 for YOLOv9-m. On 4:3 material it scored about 4 AP50 lower, and on COCO, which is mostly
4:3, YOLOv9-t scored 35.9 against 38.2. The 4:3 footage was centre crops of the 16:9 videos,
not 4:3 cameras, and the scenes are crowded pedestrian benchmarks. The 8-bit YOLOv9-t build
ran in the pipeline on the board at 28.0 ms per pass; its accuracy on the board was not taken.

**Stretching the frame instead of letterboxing it.** For models trained with a letterbox (the
picture scaled to fit, the rest padded), stretching to the square cost 1.7 AP: 38.2 to 36.5
for YOLOv9-t and 46.6 to 44.8 for YOLOv9-s, in float. Where the padding sat (top-left or
centred) changed the score by less than 0.2.

**Cairn's decode rules against the reference protocol.** The published AP of a model uses a
permissive rule set. Under Cairn's own rules YOLOv9-t in float scored 1.86 lower: 1.40 from
the overlap threshold and the caps on box counts, 0.46 from keeping one class per box. One
model, with the score floor lowered to 0.001 for the comparison.

## Making the model 8-bit

**Plain INT8 on the RK3566 lost 2 to 4 AP; a clamp on outlier channels recovered it.** Across
calibration methods and sets, 8-bit YOLOv9-t scored 34.4 to 36.3 against 38.2 in float. One or
two of the 80 channels in the class branch reached values of 85 to 627 where the median
channel reached 6 to 7, and stretched the 8-bit range for all of them. Clamping those outputs
at ±32 moved float scores by at most 0.0026 and brought the 8-bit build to 37.7 to 37.9.
YOLOv9-s went from 37.7 to 46.2 (float 46.6). YOLOv9-m had no such channels and scored 50.8
unclamped (float 51.1). All from the simulator.

**8-bit against 16-bit activations on the Qualcomm NPU.** For YOLOX-s, tiny and m, the 8-bit
build ran 2.49, 1.49 and 1.51 times faster than the 16-bit one in one run (YOLOX-s 17.2 ms
against 42.7) and 1.93, 1.31 and 1.63 times faster in a second. Their median person score was
1.021, 1.004 and 0.999 of float, measured with the quantised file on a CPU. On the NPU the
same 8-bit files scored 2.5 to 17.9 % higher than on the CPU; this was not explained.

**The smallest YOLOX did not survive 8 bits on either chip.** On the Qualcomm side YOLOX-nano's
median person score was 0.27 of float, with 14 of 23 person frames below half the float score;
it ran at 16-bit instead (10.4 and 14.5 ms in two runs). For the RK3566, an 8-bit YOLOX-nano
had recall 0.00 in the simulator; that build was not run on the board.

**INT8 on an x86 CPU.** On a desktop with AVX-512 VNNI, 8-bit YOLOX-nano took 11.83 ms against
7.56 ms in float, and the 6 float detections on 10 held-out frames became 1, of a different
class. A second small model ran at the same speed in both forms (27.2 against 26.9 ms), with a
file 3.2 times smaller and 5 of 8 detections matching. One host. On the QCS6490's CPU cores
8-bit YOLOX-nano also ran at about float speed (41 to 46 ms against 44.5).

**CPU-only detection on an RK3566.** One 1080p camera, software decode, float models, no NPU,
runs of four to five minutes. YOLOX-tiny 416 completed 1.13 to 1.35 passes a second with the
process at 3.2 of 4 cores and 372 to 374 MB. YOLOX-s 640 completed 0.38 to 0.40. Both are
below the 1.875 a second that Cairn used as its lowest continuous rate. YOLOX-nano was not
measured on this board.

**Simulator against board.** Three 8-bit YOLOv9 builds were scored on the same 500 images in
Rockchip's simulator and on the board's NPU. AP differed by +0.07, +0.68 and −0.34; 94 to
96 % of confident detections had a match, and the largest score difference for one detection
was 0.22 to 0.33. On the Qualcomm NPU one export defect held scores at 0.61 to 0.69 where the
same file scored 0.80 on a CPU, and no CPU run reproduced it.

## In Camera Assistant

- **The ladder carries over as a hardware profile.** The plan has the module report a ladder
  with a measured budget each, and measures every budget again on the new module. Cairn's
  RK3566 budgets were taken at `schedutil` and at one fixed rate; six of the seven Qualcomm
  budgets were never measured as budgets.
- **A rectangular input carries over.** The plan passes width and height through `Board` and
  `DecodeStage`, builds 640×384 next to square sizes, and the planner picks the input shape by
  the camera's aspect ratio; Cairn ran one
  model per engine, so 16:9 and 4:3 cameras on one NPU were not run together.
- **Letterbox and the decode rules sit in the engine crates,** where the plan puts model
  handling. Each changed AP by more than the clamped 8-bit conversion did (0.3 to 0.5).
- **The clamp belongs to the model-builds step.** That step names YOLOX; the outlier channels
  were found in YOLOv9-t and YOLOv9-s and not in YOLOv9-m, so the check is per model.
- **The activation width is part of the model build.** The plan chooses the widths of weights
  and activations per target and model. On the Qualcomm NPU the width of the activations
  decided both speed and whether a model worked, model by model.
- **YOLOX-nano has three results against it, none from an NPU.** The plan builds nano, tiny and
  small, and ships a size for a target only where it passes the accuracy check. Nano failed at 8
  bits on the Qualcomm side (the quantised file, run on a CPU) and in the Rockchip simulator,
  and lost its detections in INT8 on x86.
- **Float on the CPU matches the plan.** The plan has the CPU run ONNX directly. Step 8's
  "quantise" gained nothing on the x86 CPU tried.
- **A Green on the CPU ran one camera at 1.1 to 1.4 passes a second** with YOLOX-tiny, on most
  of the board. The plan cites this figure, leaves what the smallest model carries to be
  measured, and says a Green detects on the CPU until Rockchip's kernel is there. The
  smallest model was not measured, and detection only on motion was not measured as a budget.
- **The target and its simulator were not equivalent on either chip.** The plan scores a model
  on the target itself before release, and uses a simulator only in development. Rockchip's
  simulator was within 0.7 AP of the board on 500 images. The Qualcomm defect showed only on
  the NPU, and the YOLOX-nano result for the RK3566 is a simulator result.
