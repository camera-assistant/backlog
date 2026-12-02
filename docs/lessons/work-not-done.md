# Work not done

What Cairn measured about skipping work before the model runs: decoding fewer frames, sampling,
a motion gate, and detecting on the substream. These are steps 2 to 6 of the chain in the
[detection plan](../plans/detection.md).

The decode-thinning and motion-gate figures come from recorded clips of two cameras, replayed
on an x86 CPU with software decode, mostly in single runs. The sampling and substream figures
come from five-minute runs of looped clips on a QCS6490 board and an RK3566 board. No saving
from the gate was measured on a board.

## The short version

| Question | What was measured |
|---|---|
| Can the decoder be given only the frames that will be analysed? | No. Person recall fell to 0.42 and 0.30, and to 0.02 and 0.004 when no keyframe was among them. The decoder reported no error. |
| Can it be given keyframes only? | It then looked 0.48 and 0.22 times a second. 46 % and 20 % of the seconds with an object got a detection. |
| Does a wall-clock sample gate deliver the rate it is set to? | No. On a 15-a-second stream, 2 delivered 1.88, 5 delivered 4.17 and 10 delivered 7.5. |
| What did the motion gate save? | On a still scene, 57 to 73 % of model passes. On a busy scene, none. |
| Did the gate's defaults hold on real scenes? | Not reliably. Two identical runs gated 67.0 % and 57.4 %; a distant scene never registered motion; the result changed with the shape of the thumbnail. |
| What did detecting on the substream save? | 10 to 12 % of a core per camera against 28 to 32 % on a 5 MP main stream (QCS6490, software decode). |
| Do the camera-count budgets include the gate? | No. Every budget was measured with the gate off. |

## Decoding and sampling

**Feeding the decoder only the sampled frames.** The decoder got only the access units (an
access unit is one compressed frame) at the sample instants, 5 a second. It returned frames
with no error: the still background was rebuilt and moving objects were left as stale blocks.
Against the same detector on fully decoded video, person recall was 0.42 on one camera and 0.30
on the other, and car recall 0.86 and 0.81. On the second camera the run reported 132 false
person detections beside 78 matched ones. When the sample phase missed every keyframe after the
first, person recall was 0.022 and 0.004. On one camera the output also lagged by up to 22 fed
frames (4.4 s).

**What that would have saved.** Decoding every frame cost 79.5 and 30.8 ms of CPU per second of
video on one x86 core; decoding only the sampled frames cost 28.8 and 6.8 ms.

**Decoding keyframes only.** With keyframes every 2 and 5 seconds, the detector ran 0.48 and
0.22 passes a second where 5 was configured. 46 % and 20 % of the one-second windows that held
an object got a detection.

These three results are from 45 night-time infrared clips of two cameras, with YOLOX-nano on a
CPU and a software decoder. The reference is the detector's own output, not human labels. No
hardware decoder, daylight footage or other model was tried.

**The rate a wall-clock sample gate delivered.** The gate admitted a frame when at least one
interval had passed since the last admitted frame. Frames arrive on the camera's own grid, so
the gate waited for the next frame after the interval.

| Configured, per second | Delivered on a 15-a-second stream (QCS6490) | Same, on the RK3566 |
|---|---|---|
| 2 | 1.88 (every 8th frame) | 1.84 |
| 5 | 4.17 | 4.06–4.14 |
| 10 | 7.5 | 7.1 |

On a 20-a-second main stream a configured 5 delivered 4.33 to 4.35. Forty cameras at a
configured 2 asked the engine for 75 passes a second, not 80. Cairn wrote its budgets in
delivered rates.

**Detecting on the substream.** On the QCS6490 with software decode, two to eight cameras at a
configured 5 a second used 28 to 32 % of a core each on 2560×1920 main streams and 10 to 12 %
each on 640×480 substreams. At a configured 2 a second, 40 substream cameras used about 6 % of
a core each and about 7 MB of memory each, and the limit moved to the inference engine. The
board's hardware decoder served four 5 MP streams; at six streams three delivered, and at eight
four. These runs had no recording and no tracker, and predate a change to the
inference runtime's threading, so the per-camera CPU figure may not describe a later build.

## The motion gate

The gate reduces the scaled frame to a grey thumbnail at most 96 pixels wide, keeps a
rolling-average background, and reports the share of pixels that differ from it by more than 25
of 255. The default floor for "motion" is 0.5 % of the thumbnail. The model runs on motion, for
12 s after the last motion, for 15 s after a stream epoch change (an epoch is one unbroken run
of a stream's timestamps), and once every 10 s regardless. There are no zones or masks.

**Passes saved on a still scene.** On a two-minute clip of a parked car:

| Floor | Passes a second, gate off → on | Samples gated |
|---|---|---|
| 0.5 % (default) | 4.36 → 1.44 | 67.0 % |
| 0.5 % (default), repeated | 4.75 → 2.02 | 57.4 % |
| 2 % | 4.36 → 1.18 | 73.0 % |

The car was reported in 118 of 118 seconds with the gate off and on. A potted plant that
scored 0.503 to 0.544 against a score floor of 0.5 was reported 16 times with the gate off, 7
and 10 times in the two default runs, and never at the 2 % floor. On a busy dusk clip the gate
skipped nothing: the median changed share was 17.3 %. Two clips, one camera, eight runs; the
gate-on and gate-off runs were not aligned frame for frame.

**The default floor against real scenes.** The still scene's changed share peaked at 0.20 to
0.35 % per five-second window, under the 0.5 % floor, and the two identical runs above
differed by 9.6 points. On a clip of distant traffic the share peaked at about 0.058 % and the
gate saw no motion in any of 360 frames. With the pixel threshold at 10 and the floor at 0.05 %
it saw motion in 64 of them. The defaults were tuned on no other clip.

**The thumbnail's shape follows the model's resize rule.** The same still clip gated 67.0 % of
samples under a model whose input is letterboxed (a 96×72 thumbnail for a 4:3 camera) and
31.7 % under one whose input is stretched to a square (96×96). One run each, on the clip whose
changed share sits at the floor.

**What a gated sample reports.** For a skipped sample Cairn repeated the boxes of the last real
pass, marked as not fresh. In a test of Cairn's tracker with shortened time limits, replacing
those repeats with empty results ended a parked object's track in the middle of the gated
stretch, and the next real detection got a new identity. With the repeats the track was kept.
This was a test on fixtures, not footage. In a separate run, 76 % of a clip's output lines were
empty, and the output could not tell a pass that found nothing from a skipped sample with
nothing remembered. Cairn then marked every result as a real pass or not.

**After a stream epoch change the gate ran the model.** A new epoch was announced 72 s into a
gated run. 65 consecutive real passes followed, spanning 14.9 s, against the 15 s setting; then
skipping resumed with one real pass about every 44 samples. One run.

**Not measured.** Any camera-count budget with the gate on: the capacity runs behind the
budgets on both boards had the gate off, and no gated run was compared with an ungated one on
a board. Per-frame
equality of detections with the gate on and off. Thinned decoding on a hardware decoder.

## In Camera Assistant

- **Decoding every access unit carries over.** The contract sends every access unit and the
  module host decodes all of them before the sample gate, which is the arrangement the recall
  figures support.
- **The sample gate's rate is stated in delivered terms.** `set_mode` carries a target in
  passes per second, the plan's gate admits by capture time on a fixed grid, `stats` reports
  the delivered rate, and the planner budgets with it. With a gate like Cairn's, 40 cameras at
  2 are 80 passes a second as configured and 75 as delivered, and a budget measured one way
  does not match a plan summed the other way.
- **The motion gate carries over.** The plan moves it to the engine crates; the Rust gate is
  the reference implementation. It reads the scaled frame, as step 5 of the chain does, so its
  thumbnail takes the shape of each `Board`'s resize rule.
- **Its defaults and its output do not match the plans yet.** The plan has no settings and does
  not say how the motion check's constants are set; Cairn's defaults were run against two quiet
  scenes and registered nothing on the distant one. The `motion` message and `set_mode` name a
  changed area and motion zones; the gate reports one share for the whole thumbnail and has no
  zones, and step 2 of the detection plan changes it to report the area and apply the zones.
- **The contract tells "skipped" from "found nothing".** The `detections` message marks a sample
  that the motion check skipped, and tier 1 presence counts only frames that got a model pass,
  with a recheck of a present label at a fixed interval. Cairn's test was of a tracker, which
  tier 1 does not run; no run on footage covers a presence rule with the gate on.
- **Running the model after an epoch change carries over.** The
  [ingest plan](../plans/rtsp-ingest-and-ring.md) starts a new epoch on a reconnect or a
  timestamp jump. The contract's `access_unit` message carries the epoch, and the motion check
  lets every sample through for a short time after a new one.
- **Detecting on the substream carries over;** it is the contract. Where the plan falls back to
  the main stream, Cairn's figures for 5 MP streams apply: 28 to 32 % of a core per camera with
  software decode, and four streams at most through the QCS6490's hardware decoder.
- **What the gate does to a camera count is learned, not measured.** The plan measures budgets
  with the motion check letting every sample through, and counts how often a camera has motion
  in its expected load, learned from what the motion check reports. Cairn has no budget
  measured with the gate on.
