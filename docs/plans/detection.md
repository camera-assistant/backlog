# Local object detection that scales by itself

This is the technical companion of the epic "Local object detection that scales by itself" on the
project board. It is written so that a developer or a coding agent can start on a step without
asking what was meant. Phase: MVP.

## Problem

A camera that only reports "motion" sends a notification for every shadow, cat and passing car.
People want to know what moved: a person at the door, a car on the drive, a parcel on the step.

Some cameras tell this themselves, but many do not, and the ones that do each use their own
labels and protocols. Local object detection fills the gap. It is also the most expensive thing
the server does:

- Recording only rewraps the compressed stream and is cheap. Detection needs decoded pictures and
  a neural network.
- The boxes people run differ a lot. One pass of a small model takes about 650 ms on the CPU of a
  Home Assistant Green (as reported by Cairn) and well under 50 ms on Intel graphics or an NPU.
- Accelerators need their own drivers, runtimes and model formats, and some vendor runtimes are
  closed libraries.

Existing systems solve this with a setting per hardware type, a model to pick and a container
image per accelerator. Camera Assistant has no such knobs: the server measures the host and
decides how much it can analyse.

## What exists

**In Home Assistant.**

- Integrations already expose the camera's own events as entities. The Reolink integration has
  person, vehicle, pet, face, package and visitor sensors
  (https://www.home-assistant.io/integrations/reolink/). The ONVIF integration maps motion and
  "human shape" events (https://www.home-assistant.io/integrations/onvif/).
- Matter cameras report motion per zone (Zone Management cluster). Labels for person, pet,
  vehicle and package exist in Matter only as provisional tags (Ambient Context Sensing in 1.6,
  AV Analysis in the 1.7 draft). They are not on certified cameras today.
- Home Assistant OS enables the Intel NPU driver for x86-64 boards
  (home-assistant/operating-system#4816). On the Home Assistant Green, Home Assistant OS does not
  ship an NPU driver today (see "First modules" below). Its image for the Green is built from a
  mainline kernel. That kernel has decoder and scaler drivers of its own (`hantro`, `rkvdec`,
  `rockchip-rga`), which Rockchip's decoder and scaler libraries do not use.

**In Cairn** (https://github.com/bbangert/cairn-nvr and https://github.com/bbangert/cairn-rockchip,
Apache 2.0). Its detection engine is donated to this project and is the starting point.

- `plugins/cairn-detect` (Rust): everything between a compressed access unit and a detection.
  Software and hardware decoding through FFmpeg 7.1 (`rsmpeg`), a motion gate, a model catalog
  (YOLOX and others), output-head decoding and NMS, a `Backend`/`Provider` seam, and a command-line
  host that takes RTP in and writes newline-delimited JSON out. It does not depend on the Elixir
  runtime.
- `plugins/cairn-ort` (Rust): an inference engine on ONNX Runtime (the `ort` crate) with a pool of
  slots. Its engine files are plain Rust; a few files carry Rustler (Elixir) types and need a thin
  rewrite.
- `cairn-rockchip` (Rust): bindings for Rockchip's NPU runtime, video decoder and scaler, loaded with
  `dlopen`, and a probe binary. Only two files import Rustler. On the Green it runs on Rockchip's
  own kernel: the decoder (MPP) and the scaler (RGA) are drivers of that kernel, and the scaler
  takes the decoder's frame without a copy. Its profile for the RK3566 requires the hardware
  decoder, so that decoding does not take the CPU cores that the rest needs
  (`docs/npu-rknn.md`, `priv/profiles/rk3566-tier1.yml`).
- Tooling (Python): model export, quantisation, parity checks and COCO scoring
  (`tools/qdq-export`, `cairn-rockchip/tools/rknn-export`).
- Ideas this project takes over:
  - Hardware profiles with a ladder of models: the most accurate model whose measured budget
    covers the number of cameras is picked.
  - Budgets come from measured runs, not from arithmetic on a latency.
  - No silent fallback to a slow path: a named backend works or reports why it does not.
  - Two capability tiers: presence (no tracker) and tracking.
  - Score-fidelity checks of quantised models on the target accelerator. One quantisation defect
    in Cairn's notes passed every CPU check and only showed on the NPU itself.
- Measured on a QCS6490-class NPU: 8.5 to 17 ms per pass for YOLOX tiny to small
  (the evidence files in cairn-nvr's `docs/evidence/`).

**In other projects.**

- Frigate (https://github.com/blakeblackshear/frigate) has 13 detector plugins and 7 container
  images per release. The user picks the image, the detector and the decoder preset. Several
  accelerators are marked "community supported". Its `zmq_ipc` detector runs a detector out of
  process.
- ONNX Runtime (https://onnxruntime.ai/docs/execution-providers/) reaches the CPU, OpenVINO (Intel
  CPU, graphics and NPU), CUDA and TensorRT, and Qualcomm QNN through a separate plugin package. It
  does not reach Hailo or Rockchip's NPU runtime.
- OpenVINO (Intel) chooses between the CPU, graphics and NPU of an Intel host.
- Measured on an Intel N100's graphics with OpenVINO: about 15 ms (SSDLite MobileNet v2) to 30 ms
  (YOLOv9-s at 320) per pass (Frigate's hardware documentation).

## Concept

### Detection modules

A detection module is a separate process, one per kind of hardware. It serves every camera that
the server gives it. The core services start and watch it, send it the access units and read its
detections. A module needs device files and vendor libraries, which a process started below the
sandboxed process supervisor could not reach (server foundation plan, "The sandbox").

A module is a library first: a `Board` value, which holds everything that differs per hardware
family, plus the shared module host, which runs the chain around it (see "Inside a module"). A
small binary hosts that library as a separate process. The core services reach detection only
through one trait, `Detector` (see "The server's side"). A module is always a process of its
own, never linked into the server (decision 1).

- **In:** the compressed substream of a camera, as access units with their stream epoch and
  capture time, plus the codec parameters.
- **Out:** detections (label, score, box, capture time), motion results and statistics.
- **Inside the module:** decoding, scaling, the motion check and inference. They share memory
  there without copies. The server never decodes video.

Why a separate process:

- A vendor's closed library never loads into the server.
- A driver crash cannot stop a recording. It costs detections, and the core services restart
  the module.
- A module can be built, tested, released and owned by the people who have the hardware.
- The input is compressed video, so little data crosses the process boundary. No shared memory
  is needed.

A module has a name and a contract version. The server refuses a module with an unknown major
version.

### Inside a module

The module host runs one chain per stream:

1. **Wait for a keyframe.** Access units before the first keyframe are dropped.
2. **Decode every access unit,** also the ones that are not analysed, because a decoder needs its
   reference frames.
3. **Sample gate.** It admits frames by their capture times, never by the wall clock, at the
   rate that `set_mode` targets. The admit times sit on a fixed grid, so waiting for the next
   frame does not lower the rate. Frames arrive on the camera's own grid, so the delivered rate
   can still differ from the target; `stats` reports it.
4. **Scale** an admitted frame to the model's input size (width and height).
5. **Motion check** on the scaled frame. After a new stream epoch it lets every sample through
   for a short time while it learns the new background (15 s in Cairn's gate).
6. **Model pass,** when the mode and the motion check ask for one.
7. **Detections out,** as `motion` and `detections` messages. A sample that the motion check
   skipped is marked as skipped, so "nothing found" and "not looked" differ.

A board supplies decode and scale (one stage, on its own decoder and scaler where it has them) and
the inference backend. The module host and the engine crates supply the rest: the contract, the
chain, the sample gate, the motion check, decoding model outputs into boxes, the canary and
health.

The sketches below show the shape, not final signatures. `Board` and `DecodeStage` live in the
module host crate; `Backend` and `Provider` live in the engine crates. They come from Cairn's
design (https://github.com/bbangert/cairn-nvr): `Board` is the Rust form of the
`Cairn.Stage.Board` behaviour that Cairn's boards implement in Elixir.

```rust
/// Everything that differs between hardware families, in one value.
pub trait Board: Send + Sync + 'static {
    fn name(&self) -> &'static str;

    /// Inference runtimes this board brings.
    fn backends(&self) -> &'static [Provider];

    /// Decode and scale for one stream, delivering frames at the model's input size.
    /// A refusal says why; the module host reports it.
    fn decode_stage(&self, stream: &StreamSpec, input: &InputSpec)
        -> Result<Box<dyn DecodeStage>, Unavailable>;

    /// Hardware profiles: per chip, a ladder of models with a measured budget each.
    fn profiles(&self) -> &[HardwareProfile];

    /// Vendor runtime files to fetch at first start, each pinned by sha256.
    fn artifacts(&self) -> Vec<Artifact>;

    /// What cannot work on this host, and why, before any stream opens.
    fn preflight(&self) -> Vec<Unavailable>;
}

/// Decode and scale as one stage, because the cheapest path differs per chip.
pub trait DecodeStage: Send {
    /// Decodes every unit. Returns a frame only when `sample` is set.
    fn push(&mut self, unit: &[u8], pts: i64, sample: bool) -> Result<Option<Frame>>;
}

pub enum Frame {
    /// Pixels in host memory.
    Host(RgbFrame),
    /// A frame that stays on the device. Dropping it returns the buffer.
    Device(Box<dyn DeviceFrame>),
}
```

Cairn's decode stream (`DecodeStream` in `plugins/cairn-native`) takes access units the same
way: it decodes every unit, and the caller says per unit whether it wants a frame.

`Backend` is one inference runtime. It exists in Cairn (`plugins/cairn-detect/src/infer/backend.rs`)
and moves over as it is:

```rust
pub trait Backend: Send {
    /// Loads the model. A bad file fails here, not on the first frame.
    fn open(model: &Path, options: &SessionOptions) -> Result<Self> where Self: Sized;
    fn descriptor(&self) -> &'static Descriptor;
    /// The model's inputs and outputs.
    fn io(&self) -> &ModelIo;
    /// Infers one frame.
    fn run(&mut self, input: InputTensor) -> Result<Box<dyn Tensors + '_>>;
    /// A second context on the same model that shares its weights, where the runtime can.
    fn sibling(&mut self) -> Result<Option<Box<dyn Backend>>> { Ok(None) }
}
```

A board registers a backend through a `Provider`: its descriptor, its open function and the number
of contexts to hold, so that passes for several cameras can run at once.

`run` takes a tensor in host memory. A backend may keep a path for device buffers inside itself,
as Cairn's Rockchip code does beside this trait, but the trait does not carry one: on the RK3566,
handing the scaler's buffer to the NPU saved about 1 ms of a 46 to 51 ms sample (about 2 %).
A `Frame::Device` is copied to host memory before the pass, unless its board's backend takes it
directly.

The outputs (`Tensors`) are floats. A backend may keep a faster path inside itself here as well,
where it is checked for the model. On the RK3566, reading the outputs of YOLOv9-t as 8-bit codes
from bound memory took fetching and decoding them from 7.4 + 2.5 ms to 0.1 + 1.5 ms a pass. It
needed a bound input and a sync call per output, and YOLOX's output came back wrong that way and
stayed on the float fetch.

Besides the chain, the module host:

- **Loads a model first in a short-lived child process (a canary),** because a vendor runtime can
  abort the whole process on a bad model file. Only a model that loaded there is opened in the
  module. The check after the load also runs passes and compares their time with the CPU
  baseline: a model that loads cleanly and runs at the CPU's speed is reported `degraded` before
  a stream uses it. In Cairn the load in a child process passed in that state, and only the
  speed comparison showed it.
- **Takes the CPU baseline in a process that never loaded the accelerator's runtime.** In Cairn a
  "CPU" session in the process that held the accelerator ran on the NPU and read a ratio of 1.04.
- **Keeps the model load out of a stream's way.** A decoder open never waits behind a model load.
  A module answers `open_stream` once the stream's decoder is open and its model is loaded; the
  deadlines of that stream's calls start from there. A model load has a deadline of its own. In
  Cairn the first camera's decoder open waited behind a model load at a cold start and timed out.
- **Gets a writable cache folder of its own** from the core services, for files that a
  runtime can rebuild, such as a compiled context. Its loss costs only start-up time. On the
  QCS6490 a cached compiled context took the vendor library's pages from 45.4 to 5.9 MB.
- **Fetches the vendor's runtime** that its board lists, where that runtime may not be shipped:
  at first start, from a pinned address, checked against a pinned sha256 (the rule of the project
  setup plan). Models are fetched by the server (see "Models").
- **Reports health** (see "Health and restarts").

### The contract, version 1

Messages over a Unix socket. The exact encoding is an open question. The shapes:

| Message | Direction | Content |
|---|---|---|
| `hello` | module → server | contract version, module name and version |
| `probe` / `probe_result` | both | devices found, decoders available (codec, maximum size), models it can run, why something is not available; per model, an optional measured budget from the module's hardware profile |
| `benchmark` / `benchmark_result` | both | for one model and input shape: run on a reference clip at rising stream counts, the highest count at which every stream kept its rate and the total passes per second there, and latency p50 and p95 of a pass |
| `open_stream` | server → module | stream id, codec (H.264 or H.265), codec parameters, picture size, the model and input shape to use, and a lossless flag that only the conformance kit sets |
| `access_unit` | server → module | stream id, stream epoch, capture time, keyframe flag, bytes |
| `set_mode` | server → module | stream id, mode (`motion`, `detect_on_motion`, `continuous`), target passes per second, optional motion zones |
| `detect_window` | server → module | stream id, from, until (capture times): detect in this window whatever the mode (for a camera event, or to recheck a label that is present) |
| `motion` | module → server | stream id, stream epoch, capture time, active or not, changed area |
| `detections` | module → server | stream id, stream epoch and capture time of the frame, whether the frame got a model pass or the motion check skipped it, list of `{label, score, box}` with the box in coordinates from 0 to 1 |
| `stats` | module → server | per stream: frames decoded, passes run and passes delivered per second, samples skipped by the motion check, frames dropped, queue length; the time a frame waited for the model and the time of the pass, apart |
| `health` | module → server | `healthy`, `degraded` or `wedged`, with the time of completed model passes and, per stream, the age of its outstanding call, whether its decoder returns pictures and whether it fell back to software decoding; `degraded` means passes run at the speed of the CPU baseline, `wedged` means a call ran past its deadline |
| `close_stream` | server → module | stream id |

Rules:

- Labels are the tier 1 set: `person`, `pet`, `vehicle`, `package`. A module may add a finer
  label (`dog`, `cat`, `car`, `truck`) next to the coarse one. The names follow Matter's
  `IdentifiedObject` tag list, which is provisional in the spec.
- When a module falls behind, it drops frames up to the next keyframe and says so in `stats`. It
  never blocks the server. The server never waits on a module.
- A module reports a failure as a message, not as a crash, where it can.

### The server's side: the `Detector` trait

The core services see detection only through the `Detector` trait in `ca-detect-contract`. Each
message of the contract is one of its calls or events; `hello` is part of connecting. It has two
implementations: the module client, which speaks the contract over a socket to the module that
the core services started, and the fake module used in tests.

```rust
pub trait Detector: Send {
    async fn probe(&mut self) -> Result<ProbeResult>;
    async fn benchmark(&mut self, model: &ModelId, input: InputShape) -> Result<BenchmarkResult>;
    async fn open_stream(&mut self, stream: StreamSpec) -> Result<()>;
    /// Never blocks. A module that is behind drops to the next keyframe itself.
    fn push(&self, stream: StreamId, unit: AccessUnit);
    async fn set_mode(&mut self, stream: StreamId, mode: Mode) -> Result<()>;
    async fn detect_window(&mut self, stream: StreamId, from: Timestamp, until: Timestamp)
        -> Result<()>;
    async fn close_stream(&mut self, stream: StreamId) -> Result<()>;
    /// The next motion, detections, stats or health event, in order.
    async fn next_event(&mut self) -> DetectorEvent;
}
```

### Health and restarts

The module host sends `health` at a fixed interval. It rests on three measurements:

- **The time of completed model passes,** without the time a frame waited in the module's queue,
  compared with a CPU baseline. An accelerator whose passes are not several times faster than
  the CPU is treated as fallen back to it and is `degraded`. The margin is wide on purpose. On
  the RK3566, Cairn notes about 75 ms for a pass on the NPU against about 690 ms on the CPU, and
  passes on two contexts at once are 1.4 to 1.7 times slower, so they stay well inside it. Load
  alone never makes a module `degraded`; the planner sees load in `stats`. With too few passes
  in an interval there is no verdict.
- **The age of each stream's outstanding decode or inference call.** A call that runs past its
  deadline makes the module `wedged`, also while its other streams still complete passes.
- **Pictures out per stream.** A decoder can open without an error, take every access unit and
  return no picture: on the QCS6490, sessions past the hardware decoder's limit did. A stream
  whose decoder has taken a set number of access units, a keyframe among them, and returned no
  picture is reported in `health` with the reason. Cairn's check used 400 access units and
  reported each such stream within 20 s.

The planner plans without a module that is `degraded` or `wedged`, and without a stream whose
decoder returns no pictures, and health tells the person why.

The core services restart a module that crashes, and kill and restart one that is `wedged` or
whose `health` does not arrive in time. When a module keeps failing, the back-off grows steeply.
A module ends when the core services end, so a restart of the core services never leaves a
second module on the accelerator.
Every restart opens new sessions on the accelerator, and a runtime can keep state of old sessions
that only a reboot clears: Cairn's export tools for the QCS6490 class reboot the board after a
fixed number of sessions for that reason. So a restart does not always bring an accelerator back.
A module that comes back `degraded` stays out of the plan, and health reports it.

### Measuring the host and choosing what to do

The server decides per camera how much analysis it runs. Nobody picks a model or a rate.

**What it can tell (tiers).**

| Tier | What it does | Phase |
|---|---|---|
| 1. Presence | A person, pet, vehicle or package is there, or is gone | MVP |
| 2. Tracking | Follows objects from frame to frame and knows when one stops moving | After the MVP |
| 3. Recognition | Faces and licence plates, optional and local | Later |

**How often it looks (steps).** Per camera, the highest step the host can sustain:

1. **The camera's own events.** A Reolink person event or a Matter zone event. This costs nothing
   and works on every box.
2. **A motion check** on the substream, to decide when a closer look is worth it.
3. **Detection only when something moves**, or when the camera reports an event, at a low rate,
   to confirm and label it.
4. **Continuous detection** at a fixed rate.

**The loop.**

1. **Probe.** At start, and when a module appears or goes, the server asks every module what it
   can do.
2. **Measure.** For each module, model and input shape it runs a short benchmark on a reference
   clip, at rising stream counts. A budget worked out from the latency of one stream was about
   19 % under the measured limit in Cairn for one model. It stores the result per host, and measures again after
   an update of the module or the model. Where the module's hardware profile gives a measured
   budget for a model, the server uses that budget and runs no benchmark for it.
3. **Plan.** It chooses per camera a step, a rate, a model and its input shape, so that the
   expected load stays under a share of the measured capacity. The input shape follows the
   camera's aspect ratio. It budgets with the rate that a module delivers, as `stats` reports it,
   not with the target rate. Past a module's ceiling the total falls and cameras are served
   unevenly (in Cairn, 75 passes a second at 18 cameras and 68 at 20), so the plan stays below
   the highest stream count that held. It prefers, in this order: a step for every camera, then a
   higher step, then a larger model.

   Budgets are measured with the motion check letting every sample through, so a budget is the
   cost of continuous detection. For a camera that detects on motion, the expected load counts
   how often that camera has motion, learned from what the motion check reports. Until it has
   learned that, the camera counts at its full rate. When the share proves too low, step 4 steps
   down.
4. **Watch.** When a module drops frames or its queue keeps growing, the server steps down. When
   there is room again for some time, it steps back up.
5. **Re-plan** when a camera is added or removed, or a module appears or goes.

Stepping down goes in this order: a lower rate, a smaller model, detection only on motion or
camera events, the motion check only, the camera's own events only. The person sees the result as
a status ("Detection: on motion, person and vehicle"), not as a setting.

With several modules on one host (for example the CPU and Intel graphics), the planner gives each
camera to one module and fills the fastest one first.

**Hardware profiles.** For a chip that a module knows, the module ships a hardware profile: a
ladder of models, each with its input shape and a measured budget, measured by the module's bench
scripts on that hardware. The module reports these budgets in `probe_result`, and the planner uses them as it uses
benchmark results. The benchmark runs only for models without such a budget, for example on the
CPU and on Intel graphics, where hosts differ too much for profiles.

A budget counts only when it was measured on this project's module, with the decode path that the
module uses. A ladder that comes from Cairn brings its models, except a rung whose model licence
is not on the project's licence list; each budget is measured again before it counts, and until
then the model is benchmarked like any other.

A hardware profile records the CPU governor that its budgets were measured under. Budgets moved
with the governor on both of Cairn's boards. Where the host runs another governor, the server
treats the budget as missing and benchmarks the model.

### Tier 1 output

The server turns detections into presence per camera and label: `present` from the first
confirmed detection, `cleared` after the label has not been seen for some time. Confirmation and
the clear time are constants in code, tuned on the reference clips. Only frames that got a model
pass count: a sample that the motion check skipped neither confirms nor clears a label. While a
label is present, the server asks for a detection window (`detect_window`) at a fixed recheck
interval, a constant in code, so a pass runs even when the motion check sees nothing. A label is
then cleared by passes that find nothing, and something that stands still stays present. Presence
goes to the event logic, which builds events with a start, an end and labels. Tier 1 runs no
tracker.

### Models

- YOLOX (Apache 2.0, https://github.com/Megvii-BaseDetection/YOLOX) is the default family: nano,
  tiny and small, at square input sizes such as 320, 416 and 640, and 640×384 for 16:9 cameras.
  Every accelerator vendor's tools support it, and its head is simple. Which sizes ship for a
  target is decided by the accuracy check of its build, not by this list: YOLOX-nano failed at
  8 bits in three places in Cairn (the quantised file on a CPU, Rockchip's simulator, and INT8
  on x86).
- A 640×384 input took 37 to 40 % less NPU time on the RK3566, with person AP50 at 50.6 against
  50.7 on 16:9 video and about 4 lower on 4:3 material. Cairn measured this on another model
  family; the builds measure it for YOLOX. The planner picks the input shape by the camera's
  aspect ratio, with no setting.
- An NPU needs the model compiled per chip, with a fixed input size. The widths of weights and
  activations (8 or 16 bits) are chosen per target and model in the model build: on the Qualcomm
  NPU the width of the activations decided speed (1.3 to 2.5 times) and whether a model worked.
  The CPU and OpenVINO run ONNX directly.
- Every model file is built in CI, scored against a reference set, and published with a sha256.
  A model is scored on the target itself before it is released; a simulator is for development.
  On the RK3566 board and simulator scores differed, and one score defect showed only on the
  Qualcomm NPU. The server fetches the file at first start and checks the hash.

Model families that cannot be used, and why:

| Family | Licence | Why not |
|---|---|---|
| Ultralytics YOLOv5, v8, 11, 26 | AGPL-3.0 | Copyleft over the network. Everyone who ships or hosts the product would be bound by it. |
| YOLOv10, YOLOv12, YOLOv13 | AGPL-3.0 | Same. |
| YOLOv9 (original repository), YOLOv6 | GPL-3.0 | Copyleft. Not compatible with shipping under Apache 2.0. |
| YOLO-NAS pretrained weights | non-commercial licence | The weights may not be used commercially, and anyone may ship this product on hardware they sell. |

Apache 2.0 alternatives to evaluate later, for accuracy on stronger hardware: D-FINE, RT-DETR,
RF-DETR (the Nano, Small, Medium and Large sizes; other sizes have a different licence),
NanoDet-Plus and PP-PicoDet.

### First modules

| Module | Decoding | Inference | Phase |
|---|---|---|---|
| CPU | software (FFmpeg) | ONNX Runtime, CPU | MVP |
| Intel graphics | Quick Sync or VAAPI through FFmpeg | OpenVINO (graphics, or the NPU on Intel Core Ultra) | MVP |
| Rockchip (Home Assistant Green) | Rockchip's decoder and scaler (MPP, RGA) | RKNN | MVP, depends on Rockchip's kernel |
| Qualcomm QCS6490 class | to be settled | QNN, through ONNX Runtime's QNN execution provider | Later |
| Hailo (for example the Raspberry Pi AI HAT+) | software | HailoRT | Later |
| NVIDIA | NVDEC | CUDA or TensorRT | Later |

**CPU.** The reference module. It runs everywhere and is the reference in CI. On a Green's CPU,
Cairn ran one camera with YOLOX-tiny at 416 at 1.13 to 1.35 passes a second, on 3.2 of the 4
cores. What a Green or a Raspberry Pi 4 carries with the smallest model, continuously or only on
motion, is to be measured.

**Intel graphics.** About half of the Home Assistant OS installs are x86 (virtual machine 31.8%,
generic x86-64 19.9%, https://analytics.home-assistant.io/). The stack is open and already works
under Home Assistant OS. A virtual machine needs the graphics device passed through; the module
reports when it is not.

**Rockchip (Home Assistant Green).** The module depends on Rockchip's own kernel. It uses that
kernel's NPU driver, and its decoder (MPP) and scaler (RGA) drivers, so that decoding and scaling
run on the board's hardware. Home Assistant OS builds the Green's image from a mainline
kernel, which has none of the three. The route is being worked out with the Home Assistant OS
maintainers (see home-assistant/operating-system#3089). The module is built from Cairn's Rockchip
code so it is ready when the kernel is. Until then a Green records, uses the camera's own events
and detects on the CPU. That baseline ships in any case.

No other module depends on this kernel. The CPU module runs on every box, a Raspberry Pi and a
virtual machine included, and the Intel module runs on what Home Assistant OS ships today.

Rockchip's NPU runtime (`librknnrt`) is a closed library. The module loads it with `dlopen`.
Whether it may be shipped inside the module or must be downloaded at first start is an open
question; Cairn downloads it at first start, pinned by sha256.

**Qualcomm QCS6490 class (later).** On Cairn's QCS6490-class board the NPU stopped executing
after about 25 sessions since boot, until a reboot, and a process that exited while the vendor's
runtime released its sessions aborted in about one run in four. So sessions are scarce there, and
every start of the module costs one, also after a restart of the core services: the module keeps
one open while it runs, never opens one for a probe, and releases its sessions on
one thread before it exits (30 of 30 clean runs in Cairn).

### Conformance kit

Every module ships with a conformance kit and passes it before release:

- **Reference clips.** Short substream-sized clips in H.264 and H.265: day and night, people,
  pets, vehicles, a parcel, and empty scenes with moving trees and rain. All under a licence that
  allows redistribution.
- **Expected detections.** Per clip, the labels and boxes that must be found, with a tolerance on
  score and box overlap, and the frames where nothing may be found.
- **A time budget.** Per model, the maximum time per pass on the module's reference hardware.
- **Behaviour.** The handshake, refusing an unknown contract version, a stream that stops, a
  corrupt access unit, a restart after a crash.
- **A fixed feed.** The kit feeds a clip's access units in order, with the clip's own capture
  times, never paced by the wall clock. It opens the stream in the lossless mode of `open_stream`: there
  the module host never drops, and when it is behind it stops reading from the socket, so the
  kit's writes wait. At the end of the clip the kit closes the stream and waits for the last
  results. It checks that the module dropped none. So two runs of one build give the same
  detections. In Cairn, two runs of one build sampled by the wall clock
  shared three of 88 results.

The kit is a command that runs against a module binary and writes a report. CI runs it for the CPU
module on every change. Hardware modules run it on runners that have the hardware.

### Where the code lives

- `camera-assistant/camera-assistant`: the contract crate, the shared engine crates, the server's
  module supervisor and planner, the CPU and Intel modules, the conformance kit.
- A board-specific module can move to its own repository (`camera-assistant-rockchip`,
  `camera-assistant-qualcomm`). It depends on the contract crate and the engine crates by version.

### What moves from Cairn, and where it lands

Paths are in https://github.com/bbangert/cairn-nvr unless the row says otherwise.

| In Cairn | Lands in |
|---|---|
| Model handling: backends, output decoding, labels, quantisation parameters (`plugins/cairn-detect/src/infer/`) | The engine crates |
| Decode and scale (`plugins/cairn-detect/src/decode.rs`, `hwdecode.rs`, `glscale.rs`; the decode stream in `plugins/cairn-native/src/decoder.rs`) | The engine crates. The V4L2 decoding path and the GL scaler go to `camera-assistant-qualcomm`. |
| Motion check (`plugins/cairn-detect/src/motion.rs`, `gate.rs`) | The engine crates |
| Engine and per-camera streams (`plugins/cairn-ort/src/engine.rs`, `stream.rs`) | The engine crates, without the Rustler types |
| The stand-alone detect binary (`plugins/cairn-detect/src/bin/cairn-detect.rs`, `cli.rs`, `multiplex.rs`, `emit.rs`, `control.rs`, `rtp.rs`) | The starting point for the module host crate. Its RTP input is replaced by the contract. |
| The Rockchip code (the cairn-rockchip repository, https://github.com/bbangert/cairn-rockchip: RKNN, MPP, RGA, the DMA buffer pool, the probe) | `camera-assistant-rockchip` |
| The Qualcomm backend (QNN through ONNX Runtime, in `plugins/cairn-detect/src/infer/backend/onnxruntime.rs`) and V4L2 decoding | `camera-assistant-qualcomm` |
| Hardware profiles (`priv/profiles/generic/qcs6490-tier1.yml`; `priv/profiles/rk3566-tier1.yml` in cairn-rockchip) | The repository of each board family. The ladders come along, except a rung whose model licence is not on the project's licence list; the budgets are measured again on the new module. |
| Export and verification tools (`tools/qdq-export`, `tools/board-bench`, `tools/board-soak`, `plugins/cairn-detect/verify`; `tools/rknn-export` in cairn-rockchip) | The model builds step and the conformance kit |
| Behaviour that Cairn has in Elixir: the picker (`lib/cairn/pipeline/picker.ex`), the sample gate (`Cairn.Stage.SampleGate`), ladder selection (`lib/cairn/config.ex`), fetching files (`lib/cairn/artifacts.ex`), health and the canary (`lib/cairn/native/health.ex`, `canary.ex`) | Written again in Rust: ladder selection in the server's planner, the rest in the module host crate |

Of the model catalog, the server only picks families that the "Models" section allows.

Does not come along:

- the Membrane pipeline and its elements;
- the FFmpeg bridge process;
- the Rustler bindings, and the board loader with its manifest;
- the LiveView pages;
- camera configuration in a YAML file.

## Decisions

1. **Modules are separate processes, one per kind of hardware, and are never linked into the
   server.** Reason: closed libraries stay out of the server, a driver crash costs detections and
   never recordings, and modules can be owned and released apart from the server. Linked in, a
   vendor library that aborts or a native call that hangs would stop recordings, and each board
   family would ship its own build of the whole server.
2. **The contract is compressed substream in, detections out.** Reason: decoding, scaling and
   inference share memory inside the module, and little data crosses the process boundary.
3. **No settings for models, rates or tiers.** The server measures and decides. Reason: the
   product is plug and play. An advanced override is added only where real cases show that the
   automatic choice falls short.
4. **Only tier 1 (presence) in the MVP.** Reason: it fits every box that can detect, and it runs
   no tracker.
5. **YOLOX is the default model family.** Reason: Apache 2.0, supported by every accelerator's
   tools, and already used by Cairn.
6. **The first modules are CPU, Intel graphics and Rockchip.** Reason: the CPU runs everywhere,
   about half of the installs are x86, and the Green is the most common single board.
7. **The detection engine comes from Cairn,** moved into this project as Rust library crates
   without the Elixir runtime. Reason: it holds working decode, motion, model and Rockchip code
   with tests, under Apache 2.0.
8. **Every module passes a conformance kit before release.** Reason: quantisation defects can
   pass every CPU check and only show on the accelerator.
9. **No silent fallback.** A module that cannot use its hardware says why, and the server plans
   without it. Reason: a slow path that looks like a fast one breaks the plan.
10. **The Rockchip module depends on Rockchip's own kernel,** for the NPU, the decoder and the
    scaler. Reason: Cairn's code decodes and scales on the board's hardware through these
    drivers, and decoding in software takes the CPU cores that the rest of the server needs. No
    other module depends on it.
11. **Time in a module is the stream's capture time, never the wall clock.** The sample gate,
    `detect_window`, the detections and the conformance kit all use the capture time and stream
    epoch of each frame. Reason: a wall-clock gate delivered 1.88, 4.17 and 7.5 passes a second
    for a set 2, 5 and 10 in Cairn, and two wall-clock runs of one build shared almost no
    results.
12. **Rates are targets; the planner budgets with delivered rates.** Reason: the rate a module
    delivers depends on the camera's frame grid, and Cairn's budgets held when they were written
    in delivered rates.
13. **Budgets come from runs at rising stream counts, under a recorded CPU governor.** Reason: a
    budget from the latency of one stream missed the measured limit, past the limit the total
    falls, and budgets moved with the governor.
14. **A model ships for a target only after it is scored on that target.** The widths of weights
    and activations are part of its build. Reason: quantisation defects can show on one
    accelerator only, and a simulator's score is not the board's.
15. **`Backend` takes its input in host memory and gives its outputs as floats; a backend may keep
    faster paths inside itself.** Reason: every backend has the float path, and it is the one that
    gave right outputs for YOLOX. A device-buffer input saved about 1 ms a pass (about 2 %) on the
    RK3566. Reading outputs as 8-bit codes from bound memory saved about 8 ms a pass for another
    model family there, but it needs a bound input and gave wrong outputs for YOLOX. Such a path
    is a backend's own, checked per model.

## Steps

1. **[server] The module contract, version 1.** A crate (`ca-detect-contract`) with the message
   types of the contract, the encoding, the version handshake and a written specification in
   `docs/`. The `Detector` trait and its child-process client. Includes a fake module for tests
   that implements `Detector`.
2. **[server] Move the engine from Cairn.** Bring `cairn-detect` and the engine part of
   `cairn-ort` into the repository as library crates with the `ca-` prefix, as the table "What
   moves from Cairn, and where it lands" says. Remove the Rustler types, keep the tests, keep the
   licence notices and credit Cairn by its repository link in the README. From Cairn: the motion
   gate reports one changed share for the whole thumbnail and has no zones. This step changes it
   to report the changed area and to apply the motion zones of `set_mode`.
3. **[CI / tooling] The conformance kit.** On the skeleton of the project setup plan (case format,
   `ca-conformance` runner, report): connect the runner to the real contract, add the behaviour
   checks, the fixed feed by capture time, the first set of reference clips with expected
   detections, and run it for the CPU module in CI.
4. **[server] The module host.** A shared crate that every module uses: the socket, the
   handshake, one pipeline per stream (decode, scale, motion check, inference), the sample gate
   by capture time, the skipped mark, dropping to the next keyframe when behind, the lossless mode for the conformance kit, and `stats` with
   delivered rates and wait and pass times apart. The `Board` and `DecodeStage` traits with an
   input width and height, the canary for model loads with the speed comparison after it, the
   CPU baseline in a process that never loaded the accelerator, stream opens that never wait
   behind a model load, the module's cache folder, fetching a board's vendor runtime, and
   `health` from the time of completed passes, the age of outstanding calls and pictures out per
   stream.
5. **[server] The CPU module.** Software decoding, ONNX Runtime on the CPU, the YOLOX ladder.
   Passes the conformance kit in CI on x86-64 and aarch64.
6. **[server] The module supervisor.** The core services find the installed modules, start them
   with their cache folders, restart a module that crashes with a back-off that grows steeply
   when it keeps failing, kill and restart a module that is `wedged` or whose `health` does not
   arrive in time, run the handshake and report module health in the API. A module crash never affects ingest or
   recording; a test proves it.
7. **[server] Feed the substream to a module.** The core services read a camera's substream from
   its worker's pipe, which the process supervisor hands over, and send it to the module as
   access units with their stream epoch and capture time. rocko's pipes carry fMP4; this step
   adds a pipe output of the worker that carries the frames themselves, each with its stream
   epoch, capture time and keyframe flag. Uses the main stream when a camera has no substream
   and flags that in the camera's health. Never blocks ingest.
8. **[CI / tooling] Model builds.** Export YOLOX nano, tiny and small to ONNX at square inputs and
   at 640×384, quantise with the widths of weights and activations chosen per target and model,
   compile per target, score each result on the target itself before release (a simulator only
   during development), and publish the files that pass with their sha256. A size that fails the
   accuracy check on a target does not ship for it. A fetcher in the server downloads and checks
   the files at first start.
9. **[server] Benchmark the host.** Runs the benchmark per module, model and input shape at rising
   stream counts, stores the results with the CPU governor, and runs again after an update of a module
   or a model. Skips models that have a budget from the module's hardware profile, unless the
   host's governor differs from the profile's.
10. **[server] The planner.** Chooses the step, rate, model, input shape and module per camera,
    budgets with delivered rates, watches the `stats`, steps down and up, and re-plans on
    changes. Exposes the chosen level per camera in the API.
11. **[server] Detection on camera events.** A camera event from Home Assistant or a Matter zone
    event opens a detection window on that camera, whatever its step.
12. **[server] Tier 1 presence.** Turns detections into present and cleared per camera and label,
    counting only frames that got a model pass, with the recheck of a present label, and hands them to the event logic. The label set follows Matter's `IdentifiedObject` tags.
13. **[hardware] Intel module: OpenVINO inference.** Inference on the graphics, or on the NPU of
    an Intel Core Ultra, with software decoding first.
14. **[hardware] Intel module: Quick Sync decoding.** Hardware decoding of H.264 and H.265 for
    the substream. Where the hardware decoder cannot take a stream, that stream decodes in
    software, and `health` reports it as a state of that stream with the reason (decision 9).
15. **[hardware] Rockchip module.** The RKNN module from Cairn's Rockchip code: runtime loaded
    with `dlopen` and fetched at first start, models compiled for the RK3566, its hardware profile
    for the RK3566 with budgets measured on this module and the governor they were measured
    under, decoding and scaling through MPP and RGA. Passes the conformance kit on a Green once Rockchip's kernel is available there.
16. **[os] Rockchip's kernel on the Green.** Work out the route with the Home Assistant OS
    maintainers to the NPU, decoder and scaler drivers of Rockchip's kernel on a Green
    (home-assistant/operating-system#3089), and test the Rockchip module on it. Tracking issue.
17. **[frontend] Detection status in the interface.** Per camera: what the box does now
    ("Detection: on motion, person and vehicle") and, when it stepped down, why. No settings.
18. **[server] Map COCO classes to the tier 1 labels.** One table in the engine from COCO class
    to `person`, `pet` or `vehicle`, with the fine class kept next to it, and tests.
19. **[documentation] How to write a module.** The contract, the conformance kit, model builds and
    how a module is released.
20. **[hardware] Measure the cost of the process boundary.** On a Home Assistant Green and on an x86
    host: memory and CPU of the CPU module as a process, with no stream and per added stream,
    read after hours of running and not just after start, and the time a restart costs.

## Order

- Steps 1 and 2 come first and can run side by side. Step 3 needs step 1 and the conformance kit
  skeleton of the project setup plan.
- Step 4 needs steps 1 and 2. Step 5 needs steps 3 and 4.
- Step 6 needs step 1 and can start with the fake module. Step 7 needs step 6 and the ring.
- Step 8 can start early; steps 5, 13 and 15 use its output.
- Steps 9 and 10 need steps 5 and 6. Step 11 needs step 10 and the camera events from the Home
  Assistant integration. Step 12 needs step 7 and feeds the event logic.
- Steps 13 and 14 need step 4. Step 15 needs step 4 and, to finish, step 16.
- Step 17 needs step 10 and the panel. Step 18 stands alone and is used by step 12. Step 19
  follows steps 1, 3 and 8.
- Step 20 needs steps 5 and 6.

## Open questions

1. **Encoding of the contract.** Options: length-prefixed MessagePack or CBOR, Protocol Buffers,
   or JSON lines for control with binary frames for access units.
2. **How a module reaches the box.** Options: all modules inside the app image, released with
   their own version; modules fetched by the server at first start after it probed the host; or a
   separate app or container per module. The first is simplest; the others keep the image small
   and let a module ship apart from the server.
3. **Shipping Rockchip's runtime.** May `librknnrt` be shipped inside the module, or must it be
   downloaded at first start? This needs a licence answer.
4. **Device access in the app.** Does Rockchip's runtime need `/proc/device-tree` inside the app
   container (home-assistant/supervisor#4863)? Which device entries does each module need in the
   app configuration?
5. **FFmpeg build.** Which FFmpeg build do the modules use, so that the whole stays shippable under
   Apache 2.0? Options: an LGPL-only build that the project makes, or a distribution build checked
   for GPL parts.
6. **Packages.** COCO-trained YOLOX has no "package" class. Options: leave `package` to camera
   events in the MVP, or train a model on camera images with an open licence.
7. **COCO weights.** Do weights trained on COCO carry any restriction? The legal position is not
   settled. Options: accept, as most projects do, or train on an own data set later.
8. **Intel inference path.** OpenVINO directly, or ONNX Runtime with the OpenVINO execution
   provider, which reuses the engine from Cairn?
9. **Headroom.** Which share of measured capacity does the planner use, and how long does it wait
   before it steps up again? A starting value comes from runs on real hosts.
10. **Rockchip's kernel on the Green.** The Rockchip module needs the NPU, decoder and scaler
    drivers of Rockchip's kernel, and Home Assistant OS builds the Green's image from a mainline
    kernel. How these drivers reach a Green is worked out with the Home Assistant OS maintainers
    (step 16). The fallback, if only the NPU driver comes: decode through the mainline kernel's
    decoder and scaler drivers (V4L2), which Home Assistant OS already builds and which need a
    decode stage of their own, or decode in software with fewer cameras. Either has to be
    measured on a Green. Until then a Green detects on the CPU.
11. **Runners with hardware.** Who hosts CI runners with an Intel host and a Green, so that hardware
    modules run the kit on every release?

## Later, and what this must not block

- **Tier 2, tracking.** The contract returns boxes per frame with their capture time, which a
  tracker's motion step needs. Following people at low rates used an appearance embedding per
  person box, from a second model that shares the accelerator with the detector. That model and
  its embeddings stay inside the module, and the tracker that uses them runs there too; a
  detection then gains a track id. The planner counts the cost per person where a second model
  runs per person: on the RK3566 it was about 5 to 6 ms of NPU time per person.
- **Tier 3, recognition.** Faces and licence plates as optional local modules. They return labels
  with extra attributes; the `detections` message leaves room for that.
- **More modules.** Qualcomm QCS6490 class (QNN), Hailo, NVIDIA, and others through the same
  contract and kit.
- **The Matter AV Analysis Node role.** Detections already use Matter's labels. When Matter 1.7 is
  final, the server can report them as standard Matter events.
- **Detection from other sources.** A camera's own analysis or another analysis node as a source
  next to the local modules.
- **Zones drawn in the interface.** `set_mode` takes motion zones, and presence can be per zone.
- **Sound events.** A module for audio follows the same contract with a different input.
