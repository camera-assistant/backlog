# Using the NPU fully

What Cairn measured about getting the most model passes out of one NPU (neural processing
unit) shared by many cameras, and what took that capacity away. The engine is the part of the
[detection plan](../plans/detection.md) that sits behind `Backend`.

The figures come from one RK3566 (a Home Assistant Green on Rockchip's kernel) and one
QCS6490 board. Most are single runs of two to five minutes on looped clips, with the motion
check letting every sample through. The Qualcomm capacity runs used model files that were
later replaced, and were not repeated.

## The short version

| Question | What was measured |
|---|---|
| How many passes can the NPU do? | It ran one job at a time. On the RK3566 the ceiling was about one pass per NPU time: 46 a second for YOLOX-tiny 416, 15.4 for YOLOX-s 640. |
| Why did one context not reach it? | 20 to 35 ms of each pass ran on the CPU, and the NPU sat idle meanwhile. One context kept it 50 to 63 % busy. |
| What did more contexts gain? | Three contexts: ×1.56–1.70 (tiny 416) with a slow CPU clock, ×1.25 with a fast one. Cameras with no lost samples went from 4 to 6 (YOLOX-s 640). |
| Did the CPU's clock policy matter? | Yes on both boards. On the QCS6490 a pass took 8–12 ms or about 19 ms depending on it. |
| What happened past the ceiling? | Total throughput fell (75 passes a second at 18 cameras, 68 at 20) and cameras were served unevenly. |
| Could a budget be worked out from one camera's latency? | No. The measured limit was 24 % above it for one model and about 4 % above for another. |
| What made the NPU stop working? | On the QCS6490, about 25 new sessions since boot, twice. Only a reboot cleared it. Not seen on the RK3566 at 117 starts in a day. |

## Where the ceiling sat

**The NPU ran one job at a time.** On the RK3566, one to eight contexts (a context is one
loaded copy of a model that can run a pass) ran the same model at once with nothing else on
the board. NPU time per pass was about 22 ms for YOLOX-tiny 416 and about 65 ms for
YOLOX-s 640, and total throughput levelled off near one pass per NPU time.

| Model | One pass alone | CPU inside it | 4 contexts | 8 contexts | 1 / NPU time |
|---|---|---|---|---|---|
| YOLOX-tiny 416 | 39 ms | 20 ms | 38.8 a second | 41.7 | about 46 |
| YOLOX-s 640 | 96 ms | 35 ms | 14.3 a second | 14.6 | about 15.4 |

One context alone kept the NPU 50 % (tiny 416) and 63 % (YOLOX-s 640) busy. Four contexts kept
it at 90 to 96 %.

**Several duplicated contexts.** Contexts made with the runtime's duplicate call gave the same
outputs as the first and cost about 4 MB each against about 15 MB for loading the model again
(tiny 416; about 7.5 against 26 MB for YOLOX-s 640). Total rate over one context was
×1.16–1.29 with two and ×1.56–1.70 with three for tiny 416, and ×1.16–1.44 for YOLOX-s 640
with no clear step from two to three. Two repeats of one case differed as much as duplicating
and loading did.

**Those gains were at the `schedutil` governor.** The governor is the kernel's policy for the
CPU clock. At `performance`, which holds the clock at its top, one pass alone was faster
(82 ms against 96–100 for YOLOX-s 640, 29.9 against 39 for tiny 416) and the three-context
total was unchanged, so the gain at three read ×1.16 and ×1.25.

**Cameras held with one, two and three contexts.** The whole pipeline ran for 300 seconds with
each camera sampled 1.875 times a second, at `schedutil`. A count held when no camera lost a
sample.

| Model | 1 context | 2 contexts | 3 contexts |
|---|---|---|---|
| YOLOX-s 640 | 4 cameras | 5 | 6 |
| YOLOX-tiny 416 | 9 cameras | 13 | 13, with one camera 3 samples short of 552 |

One-context counts were run once and the others twice. No such run was made at `performance`.

**The governor on the RK3566.** At `schedutil`, seven YOLOX-s 640 cameras on three contexts
lost samples in two 300-second runs. At `performance`, one separate 120-second run at seven
cameras lost none. NPU load read 87 % against 76 % and the pipeline's CPU 0.81 cores against
1.35. The two results are different runs of different lengths, and the seven-camera run was
not repeated.

**The governor on the QCS6490.** With one camera, a pass took 8 to 12 ms at `performance` and
about 19 ms at `schedutil`. A benchmark that ran passes in a tight loop did not show the
difference. One model, on a file that was later replaced.

**The Qualcomm performance mode.** With the NPU's `sustained_high_performance` mode a pass
took 14.0 ms in 8 of 9 windows, with one unexplained window at 23.0 ms. In the default mode,
windows flipped between about 16.9 and 26.3 ms, and read 26.2 ms at five passes a second. One
probe, one model (8-bit YOLOX-s), 60 seconds per mode, governor at `performance`. Nothing
longer was run and no temperature was recorded.

## Load, budgets and latency

**Demand past the ceiling lowered the total.** On the QCS6490 with one context, the engine
topped out near 78 passes a second. At 4.17 samples a second per camera, 18 cameras delivered
75 passes a second in total and 20 delivered 68. With no per-camera cap at 40 cameras, cameras
got 1.46 to 3.13 passes a second each (a 2.1× spread) at 83.5 in total. With demand set at the
ceiling (10 cameras at 7.5 a second) every camera was within three samples of the others in
300 seconds. These runs used a YOLOX-nano file that was later replaced, software decode, one
clip, and were not repeated.

**A budget from single-camera latency missed the measured limit.** For one model on the
QCS6490, one over the single-camera pass time (17.0 ms plus 1.3 ms) gave 54.6 passes a second,
about 29 cameras. Runs at rising camera counts held 36 cameras, 67.5 passes a second, 24 %
more. For a second model the same sum came out about 4 % under. When single-camera timing of
one set of files was run a second time, each model's figure was between 0.76 and 1.44 times
its first.

**A latency figure that included the wait for the engine.** On the RK3566 at nine cameras and
one context, the latency timed from before the wait read 179 to 535 ms while the pass itself
read 46.8 ms. With three contexts the pass itself slowed: 242 of 264 ms was inside the
runtime at seven YOLOX-s 640 cameras, against 96 ms alone.

## Starting, restarting and stopping

**Graph compile at session start, and a cached compiled context.** On the QCS6490, opening a
session took 1,125 ms on the NPU against 142 ms on the CPU for the smallest model, because the
vendor's runtime compiles the graph on the device. With the compiled context cached in a file
beside the model, the compile library and the model file were no longer mapped: the vendor
library's pages went from 45.4 to 5.9 MB and the model file's from 21.4 to 0. One capture,
with two other memory changes applied at the same time. The start-up time saved was not
measured.

**Restarts and the Qualcomm NPU.** Twice, after about 25 sessions since boot, the QCS6490's
NPU stopped executing. Once every pass returned an error. Once passes ran at the CPU rate
(0.36 a second) while the model check at start-up still passed. Restarting the process or the
container did not clear either; a reboot did. The count was not swept and the cause was not
isolated. One session that stayed open ran 4.84 days. On the RK3566, 30 starts in a row showed
no drift (19.17 passes a second on the first, 19.20 on the last), and 117 container starts in
one day showed no fallback.

**Process exit during the vendor's deinit.** On the QCS6490, when sessions were released
wherever the process happened to exit, it aborted in roughly one run in four and hung in about
one in 15. When releases went through one thread and exit waited for it, 30 of 30 runs were
clean. The one-in-four figure is an estimate from a handful of runs. A process killed in the
middle of a pass was followed by a normal run (12.30 ms a pass).

**Not measured.** Any camera count at `performance`. The performance mode over hours. The
Qualcomm capacity runs on the replaced model files or with hardware decode. Capacity with the
motion check closing on still scenes.

## In Camera Assistant

- **One process per NPU carries over.** The plan has one detection module per kind of
  hardware, serving every camera, so one queue sits in front of the one-job-at-a-time NPU as
  it did in Cairn.
- **Duplicated contexts carry over.** `Backend::sibling` is this call, and a `Provider` names
  how many contexts to hold. Cairn's count of three was chosen at `schedutil`.
- **The governor is recorded, not set.** The governor is a host setting that an app does not
  own. A hardware profile records the governor its budgets were measured under, and the server
  benchmarks a model where the host runs another. The performance mode is outside the plans.
- **The planner stays below the ceiling.** The plan keeps expected load under a share of
  measured capacity, below the highest stream count that held, with a rate per camera, and
  steps down when a module drops frames. In Cairn the
  total fell and the spread appeared only once demand passed the ceiling; a per-camera rate
  set from the budget kept every camera even.
- **The `benchmark` message runs at rising stream counts.** It reports the highest count at
  which every stream kept its rate and the total passes a second there. Cairn's budgets that
  held came from runs at rising camera counts.
- **`stats` carries wait and run apart.** `health` times passes without the queue wait, and
  `stats` reports the wait for the model and the time of the pass apart. The plan's health
  margin quotes passes 1.4 to 1.7 times slower on two contexts; Cairn read 1.7 to 2.6 times on
  three, at `performance`.
- **A compiled-context cache has a place to write.** The module is its own process, so the
  memory saving lands there, and the core services give each module a writable cache folder.
- **Restarts are counted per board, and the plan does not count them.** Module supervision
  restarts with a back-off that grows steeply; the plan already notes that a restart may not
  bring an accelerator back and keeps a `degraded` module out. On the QCS6490 class the module
  keeps one session open while it runs and opens none for a probe. Cairn's Qualcomm limit was a
  number of sessions since boot, whatever the time between them.
- **Killing a wedged module rests on one run.** The plan kills a module whose call runs past
  its deadline, and on the QCS6490 class releases sessions on one thread before an exit.
  Cairn has one kill in the middle of a pass with a normal run after it, and aborts and hangs
  when a process exited during the vendor's release.
- **A module is never linked in** (decision 1 of the detection plan). Linked in, the exit
  aborts, the session limit and the compile time would sit in the server process. In Cairn
  the engine was linked into the host process, and that is where each was met.
