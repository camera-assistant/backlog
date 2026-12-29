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
| The `motion` message and `set_mode` name a changed area and motion zones; step 2 changes Cairn's gate to report the area and apply the zones. | The gate reports one share for the whole thumbnail and has no zones. | [Work not done](work-not-done.md) |
| The contract has no message that returns a picture. | Not measured. Cairn cut stills from the recording. | [Frames kept on the device](frames-on-the-device.md) |

## Models

| The plan says | Cairn measured | Chapter |
|---|---|---|
| What a Green carries on the CPU "with the smallest model, continuously or only on motion, is to be measured." | YOLOX-tiny 416 ran one camera at 1.13 to 1.35 passes a second on 3.2 of the 4 cores. The smallest model was not measured. | [The right model for the load](right-model.md) |

## Processes, memory and time

| The plan says | Cairn measured | Chapter |
|---|---|---|
| One worker process per camera, for its main stream and substream; about 15 MiB in rocko's load test on x86-64, with one connection. The server foundation plan measures a worker on a Green in its step 2. | Nothing. Cairn ran as one process; its 7 MB per added camera is growth inside a process. | [Memory](memory.md) |
| One worker maps both streams of a camera to one timeline where their sender reports show one clock, and applies no offset between them where they do not. Sender reports cannot show a delay a stream picks up before they are made, for example in a bridge. | One camera needed −1500 ms to line boxes from the substream up with the main stream's recording; another needed 0. | [Frames kept on the device](frames-on-the-device.md) |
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
- **Sandboxing on Rockchip's kernel.** The plan runs each camera worker with every sandbox
  layer the kernel offers, seccomp and Landlock among them, and reports a missing one in
  health. Cairn's containers on that kernel ran with seccomp unconfined, and nothing was
  recorded about either.
