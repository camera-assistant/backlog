# Where the results and the plans differ

Every place where a result in these pages needs something the plans do not have, sits against
a statement in a plan, or is a question Cairn has no measurement for. Each row gives what the
plan says and what Cairn measured, and nothing more. Details and limits are in the chapter
named.

Nothing here was tested on Camera Assistant. The plan statements are as they stand in
[detection](../plans/detection.md), [server foundation](../plans/server-foundation.md),
[ingest](../plans/rtsp-ingest-and-ring.md) and [recorder](../plans/recorder-and-playback.md).

## The detection contract

| The plan says | Cairn measured | Chapter |
|---|---|---|
| `set_mode` carries a rate in passes per second, and the gate admits by wall clock. | A wall-clock gate delivered 1.88, 4.17 and 7.5 a second for a configured 2, 5 and 10 on a 15-a-second stream. Budgets held when written in delivered rates. | [Work not done](work-not-done.md) |
| The `detections` message has no mark for a sample the motion check skipped. | 76 % of one clip's results were empty, and a pass that found nothing could not be told from a skipped sample. | [Work not done](work-not-done.md) |
| The `motion` message and `set_mode` name a changed area and motion zones. | The gate reports one share for the whole thumbnail and has no zones. | [Work not done](work-not-done.md) |
| The `access_unit` message lists no stream epoch. | After a new epoch the gate ran the model for 15 s; it has to see the epoch to do so. | [Work not done](work-not-done.md) |
| A detection is a label, a score, a box and a timestamp. | Following people at low frame rates used an embedding per person box and the capture time of each batch. | [Tracking](tracking.md) |
| The contract has no message that returns a picture. | Not measured. Cairn cut stills from the recording. | [Frames kept on the device](frames-on-the-device.md) |
| `stats` carries one latency. | Latency timed from before the wait read 179 to 535 ms while a pass read 46.8 ms. | [Using the NPU fully](using-the-npu.md) |

## The module host and the boards

| The plan says | Cairn measured | Chapter |
|---|---|---|
| `health` watches the time of passes and the age of an outstanding call. | Decoder sessions past a hardware limit opened without error and returned no pictures. | [Cheap decode](cheap-decode.md) |
| The plans do not say whether a stream's open waits for the model load. | At a cold start the first camera's decoder open waited behind the model load and timed out. | [Cheap decode](cheap-decode.md) |
| The module host takes a CPU baseline; the plan does not say in which process. | A "CPU" session opened in the process that held the accelerator ran on the NPU and read a ratio of 1.04. | [What silently undoes a saving](silent-failures.md) |
| `Backend::run` takes a tensor in host memory (open question 13). | Handing the scaler's buffer to the NPU saved about 1 ms a sample. | [Frames kept on the device](frames-on-the-device.md) |
| The plan covers the input side of `Backend`. | Reading outputs as 8-bit integers took fetch and decode from 7.4 + 2.5 ms to 0.1 + 1.5 ms. | [Frames kept on the device](frames-on-the-device.md) |
| The plan speaks of "the model's input size". | A 640×384 input took 37 to 40 % less NPU time, with person AP50 at 50.6 against 50.7 on 16:9 video and about 4 lower on 4:3. | [The right model for the load](right-model.md) |
| The plans name no writable cache for a module. | A cached compiled context took vendor library pages from 45.4 to 5.9 MB. | [Using the NPU fully](using-the-npu.md) |
| One model per pass; the module host runs decode, scale, motion check, inference. | The embedding network ran after inference on a crop per person, sharing the NPU with the detector. At four cameras it fell 11 % short of five people per frame. | [Tracking](tracking.md) |

## The planner and budgets

| The plan says | Cairn measured | Chapter |
|---|---|---|
| The `benchmark` message reports sustained passes a second for one model on a reference clip. | A budget from single-camera latency was about 19 % under the measured limit for one model and about 4 % under for another. Budgets that held came from runs at rising camera counts. | [Using the NPU fully](using-the-npu.md) |
| The planner keeps the expected load "under a share of the measured capacity". | Past the engine's ceiling the total fell (75 passes a second at 18 cameras, 68 at 20) and cameras were served unevenly. | [Using the NPU fully](using-the-npu.md) |
| "The expected load counts how often a camera has motion." | Every camera-count budget was measured with the motion gate off. | [Work not done](work-not-done.md) |
| The planner budgets per pass. | The embedding's cost was per person: about 5 to 6 ms of NPU time each. | [Tracking](tracking.md) |
| A hardware profile carries a measured budget; the plans record no CPU governor. | Budgets moved with the governor on both boards. The RK3566 budgets were measured at `schedutil`; none was measured at `performance`. | [Using the NPU fully](using-the-npu.md) |

## Models

| The plan says | Cairn measured | Chapter |
|---|---|---|
| "Export YOLOX nano, tiny and small". | YOLOX-nano failed at 8 bits in three places, none of them an NPU: the quantised file on a CPU, the Rockchip simulator, and INT8 on x86. | [The right model for the load](right-model.md) |
| "Score each result on the target or its simulator." | On the RK3566, AP on the board and in the simulator differed by +0.07, +0.68 and −0.34. One score defect showed only on the Qualcomm NPU. | [The right model for the load](right-model.md) |
| "Two quantisation defects passed every CPU check and only showed on the NPU itself." | Cairn's notes hold one defect that showed only on an NPU. The other was measured on a CPU. | [What silently undoes a saving](silent-failures.md) |
| An NPU needs "8-bit weights". | On the Qualcomm NPU the width of the activations, 8 or 16 bits, decided speed (1.3 to 2.5 times) and whether a model worked. | [The right model for the load](right-model.md) |
| On a Green the CPU module "carries one or two cameras of continuous detection with a very small model" (an estimate, to be measured). | YOLOX-tiny 416 ran one camera at 1.13 to 1.35 passes a second on 3.2 of the 4 cores. The smallest model was not measured. | [The right model for the load](right-model.md) |
| The conformance kit has reference clips and expected detections; pacing is not specified. | With frames sampled by the wall clock, two runs of one build produced 88 and 89 results with three in common. | [What silently undoes a saving](silent-failures.md) |

## Starting, restarting and stopping a module

| The plan says | Cairn measured | Chapter |
|---|---|---|
| A module that crashes or hangs is restarted with a back-off that grows. | On the QCS6490 the NPU stopped executing after about 25 sessions since boot, twice, until a reboot. Not seen on the RK3566 at 117 starts in a day. | [Using the NPU fully](using-the-npu.md) |
| A module whose call runs past its deadline is killed. | On the QCS6490 a process that exited during the vendor's release aborted in roughly one run in four. One kill in the middle of a pass was followed by a normal run. | [Using the NPU fully](using-the-npu.md) |
| A model is loaded first in a child process. | In a state where passes ran at the CPU rate, that check passed. The speed comparison showed it. | [What silently undoes a saving](silent-failures.md) |

## Processes, memory and time

| The plan says | Cairn measured | Chapter |
|---|---|---|
| One worker process per camera connection, about 15 MiB each on x86-64, not measured on a Green. | Nothing. Cairn ran as one process; its 7 MB per added camera is growth inside a process. | [Memory](memory.md) |
| Health reports memory per process. | Cairn's runtime reported 211 MB while the process held 988 MB. | [Memory](memory.md) |
| Nothing in the plans sets the host's huge-page policy. | With it at `always`, 540 MB of a two-camera process was huge pages; at `madvise`, none. | [Memory](memory.md) |
| The main stream and the substream are separate workers, each stamping its own capture times. No plan defines an offset between them. | One camera needed −1500 ms to line boxes from the substream up with the main stream's recording; another needed 0. | [Frames kept on the device](frames-on-the-device.md) |
| A still is taken from a keyframe of the recording; where it is decoded is open. | Not measured. | [Frames kept on the device](frames-on-the-device.md) |

## Not efficiencies, but they decide whether one can be used

- **Licence of the YOLOv9 rewrite's weight files: unknown to Cairn.** The repository Cairn
  took these models from carries an MIT licence file. Cairn's developers looked for a
  statement covering the published weight files, in the release page, the README and the
  documentation, and found none. They did not establish what that means. The best accuracy and
  tracking figures in these pages are from those models.
- **Cairn's Qualcomm model ladder includes three rungs from another model family** whose model
  card names AGPL-3.0 for code and weights, as a developer read it. They are optional
  downloads. The plan's own model list leaves that family out.
- **Sandboxing on Rockchip's kernel.** The plan runs each camera worker under seccomp and
  Landlock. Cairn's containers on that kernel ran with seccomp unconfined, and nothing was
  recorded about either.
- **The CPU governor on a Green** was `schedutil` when the budgets were measured and
  `performance` later. Cairn's notes do not say what changed it.
