# Tracking at low frame rates

What Cairn measured about following people from frame to frame when a small box can only look
a few times a second, and what it cost on a Home Assistant Green. Tracking is tier 2 in the
[detection plan](../plans/detection.md).

Every accuracy figure here is HOTA on two public pedestrian benchmarks (MOT17 and
PersonPath22). None comes from home-camera footage. Scenes are crowded and only people are
scored. Board figures are from one RK3566 on Rockchip's kernel with the NPU, in single
two-minute runs.

## The short version

| Question | What was measured |
|---|---|
| Does accuracy survive 1 to 5 looks a second? | Not with Cairn's baseline tracker: 42.2 at 10 a second fell to 34.9 at 1. With the changes below it stayed at 44 to 47 across that range. |
| What do the changes to the tracker's motion step cost? | Nothing measurable. They are arithmetic on boxes and timestamps, and gained 3 to 4 points. |
| What does the appearance model cost on a Green? | About 5 to 6 ms of NPU time for each person in each frame, plus 2 to 4 ms of CPU when the crop is prepared on the CPU. |
| Did detector and appearance model fit on the Green's NPU together? | Yes at two cameras with five people in every frame. At four cameras the appearance model fell 11 % short of that load. |
| How much CPU did the whole thing use? | 0.19 to 0.20 of a core at two cameras, against 0.17 for detection alone. |
| What was not measured? | The tracker's own CPU time on the board, a run longer than two minutes, home footage, and anything without the NPU. |

## Accuracy

**Cairn's baseline tracker lost a sixth of its accuracy between 10 and 1 looks a second.** On MOT17
it went from 42.2 to 34.9. Detection accuracy stayed flat (41.2 to 40.5). The loss was in
joining boxes into tracks (44.0 to 30.8).

**Scaling the motion step by elapsed time, and comparing grown boxes with a height term.** The
Kalman filter's step was scaled by the real time since the last frame. Boxes were grown by
30 % on each side before overlap was computed, and the overlap was weighted by how well the
heights agreed. Together they gained 3.1 points on the tuning split and 3.6 on held-out
sequences. Each alone gained less (1.5 and 2.1). One held-out point for the Kalman change
alone was negative (−1.1 at 1 a second on MOT17, with an interval spanning zero).

**An appearance embedding for every person box.** A small re-identification network
(OSNet-x0.25, 256×128 input, 512 numbers out) ran on a crop of every person box. A match was
refused when embeddings disagreed, and lost tracks were picked up again by embedding.

| Looks per second | Baseline tracker | Motion changes | Motion changes + embedding |
|---|---|---|---|
| MOT17, about 5 | 40.5 | 43.3 | 46.8 |
| MOT17, about 2 | 36.1 | 39.6 | 45.4 |
| MOT17, 1 | 34.9 | 38.2 | 44.4 |
| PersonPath22, 5 | 42.4 | 43.6 | 47.4 |
| PersonPath22, 2.5 | 39.4 | 43.2 | 47.1 |
| PersonPath22, 1 | 35.1 | 38.7 | 45.9 |

The two parts did not simply add: together they reached 0.68 to 0.84 of the sum of their
separate gains. At 5 a second on PersonPath22 the embedding on the unchanged motion step
scored slightly higher (47.7) than both together (47.4).

**8-bit embeddings matched float once calibrated on real crops.** Calibrated on real person
crops, the 8-bit model was within 0.3 points of float. Calibrated on synthetic images, its
output agreed with float at cosine 0.88 to 0.89.

**Embedding only the boxes that were hard to match.** This lost 0.3 to 1.1 points and still
embedded 49 to 94 % of boxes; the share rose as the frame rate fell. Embedding only new or
returning tracks computed 15 to 40 % of the embeddings and kept little of the gain.

**A larger detector at a lower rate against a smaller one at a higher rate.** With the full
recipe, YOLOv9-m at 1 a second scored 1.7 points above YOLOv9-s at 5 a second on
PersonPath22. On MOT17 the order was not stable: YOLOX-s led at two and three cameras, and the
differences had intervals spanning zero. In the seven sparse ten-second windows of the data,
YOLOv9-m at 1 a second had 8 identity switches and YOLOv9-s at 5 a second had none.

**A 640×384 input on 16:9 video.** At the same rate it scored within 0.3 points of 640×640 for
YOLOv9-m. On 4:3 centre crops it scored 2 to 3 points lower.

**Tried and not kept.**

| Tried | Result |
|---|---|
| Colour histograms as the appearance cue | Worse than the network at telling people apart (−0.05 to −0.10 AUC) |
| Features taken from the detector | Did not separate people |
| A 128×64 crop | −0.06 to −0.09 AUC against 256×128 |
| A larger embedding network | +0.004 to +0.012 AUC for three times the NPU time |
| Motion vectors from the video stream | Helped at 2 a second and below on fixed cameras; neutral or worse at 5 and above; needs software decode |
| SparseTrack | Ahead at full frame rate (45.0 against 43.5), behind below about 5 a second (29.4 against 34.9 at 1) |
| A box-distance association stage (BBD) | About 5 points lower at full frame rate, and lower at every reduced rate |

## Cost on a Home Assistant Green

**The embedding network on the NPU.** 5.8 ms per run, 6.4 ms per crop including moving the
data, about 5 ms per crop in batches of four or eight. CPU time was 1.7 to 4.4 ms per crop
with the crop prepared on the CPU, less in batches. The slowest 1 % of calls took 67 to
107 ms, because the NPU runs one job at a time and a crop waits behind a detector pass.

**The same network elsewhere on the board.** On one CPU core the fastest runtime took 19.7 ms
per crop. On the Mali GPU through OpenCL it took 15.6 ms per crop in batches of eight using
0.22 of a core, and about 1.2 to 1.6 ms of CPU per crop once its commands were recorded and
replayed. In batches of one the GPU route used 1.1 cores.

**Detector and embedding network sharing the NPU.** Each row is the highest rate that ran with
no dropped samples, with three NPU contexts.

| Detector | Cameras × looks per second | With an embedding for 5 people per frame |
|---|---|---|
| YOLOX-s 640 | 4 × 2.6 | Detector unaffected; the embedder reached 46 of 52 crops a second, NPU at 90 % |
| YOLOv9-m 640 | 2 × 1.84 | Ran; whole-machine CPU 0.19–0.20 cores against 0.17 alone |
| YOLOv9-s 640 | 2 × 4.0 | Ran |
| YOLOv9-m 640×384 | 2 × 4.15, 3 × 2.6, 4 × 1.84 | At 2 × 4.15 the NPU was at 98 % and adding the embedder made the detector drop 38–50 samples |

The embedding load in these runs was synthetic: a fixed two or five crops per frame at a set
pace, not crops chosen by a tracker.

**Without the NPU.** Detection alone on the Green's CPU ran one camera at 1.1 to 1.4 passes a
second using 3.2 of the 4 cores. The embedding network on the CPU would add 19.7 ms per person
per frame.

**Not measured.** The tracker's own CPU time on the board. Memory with both models loaded. Any
run longer than two minutes with both models. More than five people per frame. Home footage,
night footage, pets and vehicles.

## In Camera Assistant

- **The motion changes carry over.** They need boxes and a capture time per batch, no pixels,
  and can run on either side of the detection contract.
- **The embedding stays in the module.** The detection plan puts it, from a second model that
  shares the accelerator with the detector, inside the module after the MVP. A crop step after
  inference and one scheduler for both models, since they share one NPU, are not in the plans.
- **Its cost is per person, not per pass.** The detection plan's planner counts the cost per
  person where a second model runs per person. The four-camera case above was tipped over by the
  number of people.
- **Crops from the unscaled frame scored about 0.3 points higher** than crops from the
  detector's input. Using them means the decode stage keeps the source frame.
- **The tracker runs in the module.** The detection plan keeps it there, and a detection gains
  a track id. Embeddings never cross the contract, and a module restart loses every identity.
  In the core services, identities would survive a restart and each person box would send 512
  bytes across.
- **On a Green all of this depends on the NPU,** and so on Rockchip's kernel.
