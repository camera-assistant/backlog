# Memory

What Cairn measured about the memory of a process that decodes video and runs a detector, and
what each change to it saved. The process cost in Camera Assistant is in the
[server foundation plan](../plans/server-foundation.md); the detection module is in the
[detection plan](../plans/detection.md).

Almost every figure is from one QCS6490 board with two real cameras, hardware decode and the
NPU, one capture per step. Cairn ran as one process: the Erlang VM with the decoder and the
detector linked into it. No figure here is for a detection-only process or a Rust process. PSS
(proportional set size) is the memory a process holds, with shared pages divided among their
users.

## The short version

| Question | What was measured |
|---|---|
| Did the runtime's own memory figure show what the process held? | No. It read about 211 MB while the process held 988 MB PSS. |
| Where was the memory? | 748 MB anonymous, 108 MB hardware-decoder buffer pools, 45 MB vendor NPU libraries, 39 MB shared buffers. |
| What did all the changes together save? | 988 → 481 MB PSS, in one capture on one boot. |
| Which change was measured on its own? | Only the allocator arena cap: −34 MB, against an estimate of −100 to −200. |
| What was the largest part? | Transparent huge pages, about 300 MB. That share was found by subtraction, not measured alone. |
| What did an RK3566 hold? | 217 MB at nine cameras with the NPU; 372 to 429 MB with one camera detected on the CPU. |
| What was not measured? | A cost per camera process, a detection-only process, and each change apart from the arena cap alone. |

## What the process held

**The runtime's own figure was a fifth of the process.** After several days of running, the
Erlang VM reported about 211 MB. The process held 1,051 MB resident and 988 MB PSS, with a peak of
1,108 MB resident. The long run had sampled only the runtime's figure, so its memory slope was a slope
of that figure alone. With every change below applied, the runtime read 189 MB against
481 MB PSS. On an RK3566, the medians of a later long run were 199 MiB reported against
466 MiB resident.

**Where the 988 MB was, by class of mapping.**

| Class | PSS |
|---|---|
| Anonymous (heaps of the runtime and of native code, not split) | 748 MB |
| Hardware-decoder buffer pools, 72 mappings | 108 MB |
| Vendor NPU libraries | 45 MB |
| Shared memory and DMA buffers | 39 MB |
| Other libraries | 27 MB |
| ONNX Runtime and the engine | 17 MB |

The container's own counter read 5,146 MB at the same moment, of which 4,173 MB was file cache
from recording.

**Memory per added camera inside the one process.** In capacity runs with software decode and
detection only, resident memory rose about 7 MB for each added substream camera. It was still
rising at the end of the 300-second cells.

## What each change saved

The changes were applied in steps on the same board. Only the first was measured as a single
change.

| Step | Change | PSS after | Read after |
|---|---|---|---|
| — | Baseline | 988 MB | several days |
| 1 | Allocator arenas capped at two (`MALLOC_ARENA_MAX=2`, glibc) | 955 MB (−34) | 12.7 h |
| 2 | ONNX Runtime's CPU memory arena and memory pattern off for the NPU session | 911 MB (−44) | 4.5 h |
| 3 | Huge pages `always` → `madvise`, a cached compiled context, smaller decoder pools, together | 481 MB (−430) | 17.9 h |

**The allocator arena cap saved 34 MB.** The estimate before measuring was 100 to 200 MB. Two
64 MB arenas remained where there had been about eight arena-shaped blocks. A reading 25 minutes
after start showed −94 MB; it settled at −34 MB after 12.7 hours.

**Turning off ONNX Runtime's arena read −44 MB,** or about −25 once runtime warm-up is allowed
for. That allowance is an estimate, and the window was short.

**Transparent huge pages `always` against `madvise`.** With `always`, 540 MB of the process was
backed by huge pages. With `madvise` it was 0, and the anonymous class went from 637 to 267 MB.
The change was a run-time setting on the host, not in the application, and did not survive a
reboot. It was captured together with the two changes below. Those two were read from their own
mapping classes; the 300 MB or so beyond them was assigned to huge pages by subtraction.

**Smaller hardware-decoder buffer pools.** Asking the decoder for 8 capture and 8 output buffers,
instead of the defaults of 20 and 16, took the pools from 108 MB over 72 mappings to 65 MB over
52, for two cameras. Why a 1024×576 substream needed pools of that size was not explained.

**A cached compiled context.** Without a cache, the NPU runtime compiled the model's graph on
the device at every start, and the compile library (89 MB on disk) and the model file stayed
mapped. With the compiled context cached beside the model, vendor library pages went from 45 to
6 MB and the 21 MB model file was no longer mapped. The start-up time saved was not measured.

## On an RK3566

**Nine cameras with the NPU.** With nine YOLOX-tiny 416 cameras on one NPU context, the main
process peaked at 217 MB resident. Available memory on the board fell from 2.73 GB idle to
2.43 GB at the lowest, and swap was untouched. This was a bench harness on looped substream
clips, with no recording and no main streams. In later two-minute runs of other detectors, each
detector container held 198 to 271 MB.

**One camera detected on the CPU.** With software decode and a float model on the four cores,
the process held 372 to 374 MB resident with YOLOX-tiny 416 and 429 MB with YOLOX-s 640. Runs
were 4 to 5 minutes on one camera.

## In Camera Assistant

- **Health needs the process figure, not a runtime's.** The server foundation plan has health
  report memory per process, the workers included. Cairn's own counter missed four fifths of
  what the process held, and a container counter was mostly file cache.
- **The native memory measured belongs to the detection module.** Decoding and inference run
  inside the module process, so the decoder pools, the vendor libraries and the model file sit
  there, not in the server. Cairn's anonymous class also held the Erlang VM's heaps (about 190
  to 211 MB), which Camera Assistant does not have. How the rest splits was not measured.
- **Smaller decoder pools carry over to `DecodeStage`,** where the decoder is opened. The
  figure is for one Qualcomm decoder at one resolution.
- **A cached compiled context carries over to `Backend`** where a runtime compiles on the
  device. The detection plan gives each module a writable cache folder for such files.
- **The huge-page setting is the host's.** The server foundation plan leaves it to the host,
  and every process of the server turns transparent huge pages off for itself, the detection
  modules included. Cairn tried only the host setting, by hand, on one boot.
- **The arena cap is a glibc setting.** The project setup plan builds detection modules
  against what their runtime needs, which is glibc for vendor runtimes, so it can apply to a
  module. It builds the server's own binaries static on musl, so it does not apply to workers.
- **A process per camera has no measurement in Cairn.** The plan starts one sandboxed worker per
  camera, which holds the main stream and the substream, with capped memory. rocko's load test
  measured about 15 MiB per worker, with one connection, and 7 MiB for the process supervisor,
  on x86-64; the plan measures a worker with both streams on a Green and a Raspberry Pi. Cairn
  ran as one process, so its 7 MB per camera is growth inside a process, not the cost of a
  process.
- **A reading soon after start was wrong by a factor of three.** The plans' steps that measure
  memory per worker and per module read it after hours of running.
