# What silently undoes a saving

Cases in Cairn where a saving was lost, or a number was wrong, while everything ran with no
error. Each was found by a measurement, never by an error message. The accelerator cases are
from one QCS6490 and one RK3566. Most are single occurrences.

## The short version

| Question | What was measured |
|---|---|
| Can a backend report ready and run on the CPU? | Yes. An 80-minute benchmark on the QCS6490 exited 0 in all 16 cells and measured the CPU: its ceiling of 4.94 passes a second was 1 / 202.53 ms, the CPU pass time in the same log. |
| Did loading the model first in a child process show it? | No. In a later case of passes at the CPU rate, that check still passed. |
| Can the CPU baseline itself be wrong? | Yes. A "CPU" session ran on the NPU and read 65.4 ms against 63 ms, a ratio of 1.04. Pinned to the CPU it read 2,568.54 ms. |
| Can a quantised build run cleanly and score wrongly? | Yes, four ways. One of them appeared only on an NPU. Tensor similarity (0.998) and per-level maxima both passed broken builds. |
| Do two runs of one build agree? | Not with frames sampled by the wall clock: 88 and 89 output lines, three in common. |
| What was not measured? | How often any of these happens. No case of a model load that the child-process check caught is recorded. |

## Work that ran somewhere else

**A backend that reported ready and ran on the CPU.** On the QCS6490 a capacity benchmark ran
with two library path variables for the NPU missing. The backend loaded and placed every node
on the CPU with no error. With the variables set, one cell went from 4.5 passes a second at
714 % CPU to 8.3 at 29 %, and the rerun reached about 72 passes a second. The check that
compares pass time with a CPU baseline had been switched off for the first run.

**The start-up model check passed in that state.** Cairn loaded each model in a short-lived
child process before the engine opened it. After about 25 restarts in one day on the QCS6490,
passes ran at the CPU rate (0.36 a second, 1 / 2763 ms). The check still passed. The
comparison with the CPU baseline flagged it, and only a reboot cleared it. Observed once.

**A "CPU" baseline that ran on the NPU.** The baseline was a second session asked to use the
CPU, inside the process that had loaded the NPU backend. It read 65.4 ms against 63 ms on the
NPU, and health reported a fault on a working NPU after every boot. The recorded cause: the
session was not pinned to the CPU provider, so the runtime chose the NPU for it. Pinned, the
same baseline read 2,568.54 ms. Run in a child process without the NPU backend, it read
3192.66 ms against about 63 ms, about 50 times.

**CPU baselines for one model did not agree between set-ups.** The smallest YOLOX read 44.5 ms
on the QCS6490's CPU in one set-up and 179 to 203 ms in later ones. The notes do not reconcile
them. Against the NPU the first gave a ratio of 3.6 to 5.6, and a later one 17.

**An input call that returned success and reran the previous frame.** On the RK3566 a frame
passed in the wrong layout was refused, the call returned 0, and the run reused the last
input. The only sign was a line on the runtime's error output.

## Quantised builds that ran and scored wrongly

Each of these converted, loaded and ran with no error.

| Build | What it did | What had passed it | Where seen |
|---|---|---|---|
| A YOLOv10 model, static 8-bit | Every detection scored exactly 0.500; 3 of 83 convolutions were the cause | It ran | x86 CPU |
| Six stock exports with boxes and scores in one output | No detection at 0.3 or above | Box similarity to float of 0.998 (cosine) | RK3566 NPU |
| The smallest YOLOX, 8-bit activations | The person was lost in 12 of 16 frames (score 0.73 to 0.007) | The maximum score per output level, at 0.956, 0.942 and 1.839 of float | CPU |
| Builds with 16-bit activations | Scores capped: 0.613 to 0.685 on the NPU where the same file scored 0.799 on the CPU | Every CPU run, and the pass-time ratio | QCS6490 NPU only |

**One defect in Cairn's notes appeared only on an NPU.** It is the last row: no CPU run
reproduced it. A second defect that capped scores was built into the file and was measured on
a CPU.

**A simulator result is not a board result.** The smallest YOLOX at 8 bits had recall 0.00 in
Rockchip's simulator. That build was not run on the NPU.

**Comparing per frame was what failed the broken builds.** The per-level check in the third
row and the per-frame check ran on the same files; only the second failed.

## Settings and measurements

**Settings that were accepted and could never act.** A motion threshold of 255 passed
validation; the comparison is strict, so no pixel could count as changed. A motion
configuration of `{"threshold": 30}` validated and built no gate, and nothing said so. Both
were found by reading code, not in a run.

**Benchmarks that measured something else.**

| What was run | What it measured |
|---|---|
| A bring-up harness that drives the vendor runtime directly | A crash and a threefold slowdown on a 16-bit float file. Cairn's backend opened 8-bit files only, so neither could occur in it. |
| A clip feed started before the detector, and looped | The head of the clip played while the model loaded, and timestamps wrapped on the loop. Results mapped to the wrong content; the comparison was withdrawn. |
| One build twice on one 20-second clip, frames sampled by the wall clock | 88 and 89 lines with three in common. On another clip the share of gated samples read 67.0 % and then 57.4 %. |

**Readings taken too early.** One memory change read −94 MB at 25 minutes and −34 MB at
12.7 hours. On the first build it was absent: the image had not copied the file that set it,
with no error.

## In Camera Assistant

- **The speed check carries over, and it is the only one that caught CPU fallback.** `health`
  in the module host compares completed passes with a CPU baseline and reports `degraded`. In
  Cairn that comparison, not the load in a child process, is what showed passes at the CPU
  rate.
- **The canary carries over, with the speed check after it.** The
  [detection plan](../plans/detection.md) uses it against a runtime that aborts on a bad model
  file, and compares the time of passes after the load with the CPU baseline. Cairn's canary
  passed while passes ran on the CPU.
- **The CPU baseline is pinned to the CPU.** The plan's module host takes it in a process that
  never loaded the accelerator's runtime. Taken in the process that holds the accelerator,
  Cairn's ran on the NPU and read a ratio of 1.04; Cairn's readings for one model also differed
  fourfold between set-ups.
- **The conformance kit's expected detections are a per-frame check.** Labels and boxes per
  clip, with a tolerance on score, are the kind of check that failed the builds above.
  Tensor similarity and pass time did not.
- **Scoring on the target carries over.** The model builds step scores each model on the
  target itself before release, and uses a simulator only in development. One Cairn defect
  showed only on the Qualcomm NPU, with every CPU run clean.
- **No user settings removes most inert settings.** The plan has no settings for models,
  rates or tiers. Constants in code and a board's own values can still be accepted and never
  act.
- **The kit's reference clips have a fixed feed.** The plan feeds a clip's access units in
  order with the clip's own capture times, never paced by the wall clock. With wall-clock
  sampling two runs of one build shared three lines, so expected
  detections per frame would not repeat.
- **The smallest YOLOX on a Green is open.** The plan builds it and ships it for a target only
  where it passes the accuracy check. Cairn has only
  the simulator result for it at 8 bits, and that failed.
