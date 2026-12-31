# RTSP ingest and the ring: each camera stream taken once and kept in memory for everyone

This is the technical companion of the epic "RTSP ingest and the ring" on the project board. It
is written so a developer or a coding agent can pick up a step and start.

Related plans:

- [Server foundation](server-foundation.md): the process supervisor, the camera workers, the
  camera registry, the API and health that this plan builds on.
- [Recorder and playback](recorder-and-playback.md): the first consumer of the ring; it owns
  the segment files on disk.
- [Storage locations](storage-locations.md).

This plan owns the **fragment format**: the init segment and the fMP4 fragment that the muxer
writes and the recorder stores. The recorder plan owns the **segment file**, which is built
from these fragments. No other plan describes either format again.

## Problem

Most cameras in homes today are RTSP cameras. They send a main stream (full resolution) and
often a substream (small, for previews and detection). Video is H.264 or H.265; audio, when
there is any, is AAC, Opus or G.711.

Many of these cameras allow only one or two connections at a time. Each viewer, recorder or
detector that opens its own connection takes one, and the next one fails. Cheap cameras also
stall without closing the connection, send odd timestamps, and drop off the network.

Camera Assistant takes each stream once and passes the compressed video to everything that
needs it, without converting it. It also keeps the last seconds of every stream in memory, so
a recording can start a few seconds before the moment that triggered it (pre-roll), and so a
viewer can start without waiting for the next keyframe.

## What exists

**In Home Assistant.** Live view runs through the bundled go2rtc, which opens its own
connection to the camera. The `stream` integration decodes and muxes inside Home Assistant's
own process; `camera.record` writes from its buffer and is limited to 3600 seconds, one
recording at a time per camera. In the Preview, Home Assistant's live path stays as it is, so
go2rtc keeps its own connection to the camera next to Camera Assistant's.

**In rocko.** The server is built on [rocko](https://github.com/edenhaus/rocko), a media daemon
for Home Assistant, written in Rust (server foundation plan). Its code brings most of the parts
of this plan, under the crate names that the server foundation plan gives them:

- An **RTSP source** (`ca-rtsp`): `rtsp` and `rtsps`, RTP over TCP (interleaved) by default and
  over UDP on request, basic and digest authentication, keepalives, RTCP receiver reports and
  TEARDOWN. It takes the first video stream and the first audio stream of the camera's SDP.
- **Depacketizing** (`ca-codec`) of H.264, H.265, AAC, Opus, G.711 and G.722 into frames.
  Parameter sets are put in-band before every keyframe; a keyframe is an IDR or IRAP picture, or
  a frame with an SEI recovery point. RTCP sender reports feed a clock mapper, and every frame
  gets a capture time on the server's monotonic clock.
- A **source runner** (`ca-core`) with reconnect and a stall watchdog. A timestamp jump or a
  reconnect starts a new epoch for all tracks.
- The **ring** (`ca-core`): the last seconds as frames per track, kept while a pre-record window
  is set on the stream.
- The **muxer** (`ca-mux`): fMP4 from frames, without I/O.
- **Audio conversion** (`ca-codec`): G.711 and G.722 to Opus for a recording, AAC to Opus for
  WebRTC viewers. There is no AAC encoder.
- **Tests**: a simulated RTSP camera with fault injection, and interop tests where FFmpeg
  publishes a synthetic stream through MediaMTX.

The steps below say what each part does differently from this plan.

**In Cairn.** [Cairn](https://github.com/bbangert/cairn-nvr) keeps a per-camera ring of fMP4
(CMAF) fragments in memory, `pre_window_seconds` long, with an atomic "drain and subscribe": a
new consumer gets the buffered fragments and then the live ones, with no gap and no duplicate
(`docs/architecture.md`, section "The ring buffer"). It detects on the substream and records
from the main stream. Its ingest is an FFmpeg process as an RTSP to MPEG-TS bridge by default,
with a native RTSP client per camera as an option. These ideas carry over; the code is Elixir
and is not reused.

**In other projects.**

- [Retina](https://github.com/scottlamb/retina) is an RTSP client library in Rust, in
  production use in Moonfire NVR. Its README lists: digest and basic authentication; RTP over
  TCP (interleaved) and over UDP (experimental, out-of-order packets are dropped because there
  is no reorder buffer); depacketizing of H.264, H.265, AAC, Opus and G.711; receiving RTCP
  sender reports. It also lists what is missing, among them "multiple SPS/PPS" and "periodic
  intra refresh" for H.264, a stable API, and good test coverage. It has one main maintainer.
  rocko's code uses the sans-I/O core of Retina's 0.5 prototype, from a fork pinned to a
  commit. It opens the TCP or TLS connection to the camera itself and does its own
  depacketizing (`ca-codec`), so Retina's depacketizers are not used.
- [Moonfire NVR](https://github.com/scottlamb/moonfire-nvr) records without decoding and,
  according to its README, handles six 1080p streams at 30 frames a second on a Raspberry Pi 2
  at less than 10% CPU. Its design notes (`design/time.md`) describe how it handles the drift
  between a camera's clock and the server's clock.
- [MediaMTX](https://github.com/bluenviron/mediamtx) is a Go media server with a widely used
  RTSP stack (gortsplib). It is useful here as a test source: FFmpeg publishes looped sample
  files to it, and the server under test reads them as RTSP streams.
- [go2rtc](https://github.com/AlexxIT/go2rtc) knows the quirks and address formats of many
  consumer cameras. Camera Assistant reuses that knowledge as a reference, not its code.

## Concept

### Pieces

Each camera has one camera worker (server foundation plan). It holds the connections of every
stream of the camera that is opened (`main`, `sub`). Everything in this plan runs in that
worker, once per opened stream:

```
RTSP session ──► depacketizer ──► ring ──► muxer ──► pipe ──► recorder
 (one per stream)  (frames)       (frames)  (init + fMP4)       (outside the worker)
                                    └────► live view and detection (later)
```

- **RTSP session**: one connection per stream (`main`, `sub`), RTP over TCP by default.
- **Depacketizer**: turns RTP packets into whole frames (access units) with their timestamps.
- **Ring**: keeps recent frames per track and hands them to consumers.
- **Muxer**: turns frames from the ring into init segments and fMP4 fragments, one track each,
  on the way to the recorder. It writes them into a pipe; the recorder reads the pipe outside
  the worker (recorder plan).

The ring's input does not know about RTSP. Later, the Matter WebRTC path and a near-live
feed from Push AV can put frames into the same ring.

### The fragment format

This is the one description of the fragments that the muxer writes. The recorder writes these
bytes to disk unchanged.

**Track set.** Each stream of a camera has one video track and zero or one audio track.

| Track | Codecs | Sample entry | Timescale |
|---|---|---|---|
| Video | H.264, H.265 | `avc1` with `avcC`; `hvc1` with `hvcC` (parameter sets in the sample entry) | 90000 |
| Audio | AAC | `mp4a` with `esds` | the sample rate |
| Audio | Opus | `Opus` with `dOps` | 48000 |
| Audio | G.711 (A-law, µ-law) | converted in the worker before the muxer (open question 2) | — |

`hvc1` (parameter sets in the sample entry, not in the stream) is chosen because Apple's
players require it for H.265 in fMP4. New parameter sets therefore always mean a new init id.

**One track per fragment.** Video and audio are kept as separate CMAF tracks: each has its own
init segment and its own fragments. This is how CMAF defines a track, and it is how Matter
cameras upload (one folder per track), so their segments can be stored as they arrive (see the
Matter plan). The audio fragments are cut at the same moments as the video fragments, so the
two tracks always line up.

**Init segment.** `ftyp` + `moov`, with one `trak`. Each stream has an **init id** (a counter
per stream) that covers the init segments of all its tracks. A new init id is made when the
codec, the resolution or the parameter sets (SPS, PPS, VPS) change, or when an audio track
appears or goes away.

**Fragment.** `moof` + `mdat`, one track.

- A video fragment **starts with a keyframe** (an IDR frame for H.264, an IRAP frame for
  H.265) and runs to the frame before the next keyframe. So a fragment is one group of
  pictures. Any fragment that starts with a keyframe can be the first one a consumer gets.
- **The one exception: a group of pictures larger than the muxer's bound.** The muxer holds a
  fragment in memory until it is complete. When the fragment reaches the muxer's memory bound
  before the next keyframe, the muxer ends it there, and the next fragment continues the same
  group of pictures. Such a fragment is marked as not starting with a keyframe (the sync flag of
  its first sample, ISO/IEC 14496-12, `sample_is_non_sync_sample`). It never starts a segment
  file or a playback.
- The audio fragment of the same span holds the audio samples from the start of that video
  fragment to the start of the next one.
- A video fragment and its audio fragment together are a **fragment pair**. The muxer, the
  recorder and playback work in fragment pairs, so a cut always falls on the same moment in both
  tracks. A stream without audio has pairs with only a video fragment.
- `mfhd` carries a sequence number that goes up by one per fragment pair of the stream; both
  fragments of a pair carry the same number.
- `tfdt` carries the decode time of the fragment's first sample, in the track's timescale,
  counted from the start of the init id.
- A `prft` box (producer reference time) carries the wall-clock time of the first sample.
  Together with `tfdt` it makes every fragment say when it was recorded, which the recorder
  needs to rebuild its index from files.
- Composition time offsets are written when a camera sends B-frames.

**Fragment metadata.** The muxer writes into the pipe in **records**: a header of a fixed
length with the details, then the bytes that they describe. One pipe carries one recording:
one stream of one camera, with all its tracks. There are two kinds of record:

| Record | Details in the header | Bytes after it |
|---|---|---|
| Init | init id, byte size per track | the init segment of the video, then that of the audio |
| Fragment pair | sequence number, wall-clock start, duration, whether the video fragment starts with a keyframe, byte size per track | the video fragment, then the audio fragment |

- An init record comes at the start of the recording and with every new init id: at new codec
  settings and at a gap (a lost connection, a timestamp jump, or frames that the recording
  dropped because it fell behind). The header does not say which. The recorder sees new settings
  in the init segment, and a gap in the time that is missing (recorder plan, "The index").
- The camera and the stream are not in the header. The recorder knows them from the recording
  whose pipe it reads, so a worker cannot name another camera.
- A record without audio has size zero for the audio.
- The header is for the recorder only and never reaches a file. Every detail that the index
  keeps is in the boxes of a file as well (`mfhd`, `tfdt`, `prft`, the sync flag, the sizes), so
  an index that is rebuilt from the files is the same as one written from the headers.
- The recorder does not trust the header: it checks every field, the size against a bound (64 MiB
  for one record, as for a live output), and the order (an init record first, then sequence
  numbers that go up by one). A record that breaks a rule ends the recording, and the recorder
  starts it again as after a crash of the worker.
- The end of the pipe is the end of the recording. A record that was cut off is dropped.

**Gaps.** After a reconnect or a timestamp jump the muxer starts a new init id, even if
the codec settings are the same. A consumer then sees a new init segment and knows that time
did not run on without a break.

**Long groups of pictures.** Some cameras can be set to send a keyframe only every 10 seconds or more. A
fragment is then that long, up to the muxer's memory bound (above). This costs memory, not
correctness. A live viewer with low delay
needs smaller pieces; that is for the live view plan (see "Later").

### Timing

- The video timestamp comes from the RTP timestamp (90 kHz for video).
- **Capture time.** Every frame carries a capture time on the server's monotonic clock and its
  stream epoch. Where the camera sends RTCP sender reports, the worker maps each track's RTP
  timestamps through them, so the audio and the video of a connection share one timeline. The
  main stream and the substream share one timeline as well where their sender reports show one
  clock: the worker compares the reports of the two streams, and where they agree within a
  limit, it maps both streams through them. The camera's wall clock may then be wrong; only the
  offset between the streams counts. Where the reports do not agree, or a stream sends none,
  each stream is mapped by its own arrival times, no offset between the streams is applied, and
  stream health says so. Sender reports cannot show a delay that a stream picks up before they
  are made, for example in a bridge between the camera and the server.
- The wall clock of a frame comes from its capture time, through one mapping from the server's
  monotonic clock to its wall clock. All streams of a camera share that mapping, and it stays
  across reconnects, so a detection on the substream and the recording of the main stream agree
  on the moment. When the server's wall clock and that mapping drift apart by more than a
  limit, the muxer re-anchors and marks a gap. The limit and the method are open question
  4; Moonfire's `design/time.md` is the reference to read first.
- The camera's own wall clock is not trusted for the wall clock in the Preview.

### The ring

One ring per opened stream (so a camera with main and sub stream has two), in the camera's
worker.

- It keeps compressed frames (access units) per track, each with its capture time, newest
  last. The video track keeps whole groups of pictures; the audio track follows the video.
- **Always the current group of pictures.** While a stream is open, its ring always holds at
  least the current group of pictures, from its last keyframe on. So a new viewer gets a first
  picture at once, a recording starts at a keyframe without waiting, and a viewer's keyframe
  request is answered from the ring. This costs one group of pictures of memory per open
  stream. The memory limit below wins over this rule: when the current group of pictures alone
  reaches the limit, the ring drops that group and keeps frames again from the next keyframe.
  Until then a new viewer and a new recording wait for that keyframe, and health reports it.
  A recording that already runs is not touched, because it has every frame after its start.
- **Size.** It is longer only by the camera's pre-roll. It keeps at least the configured
  pre-roll back to a keyframe: the oldest group of
  pictures it keeps starts at or before "now minus pre-roll". So pre-roll always starts with a
  keyframe. A hard memory limit per ring guards against a camera with a very high bitrate or a
  very long group of pictures; when it is reached, the oldest group goes first, and health
  reports it.
- **Memory.** Roughly bitrate × seconds kept. For example, 8 cameras at 4 Mbit/s with 10
  seconds kept need about 40 MB. The substream adds little.
- **Subscribe.** A consumer calls `subscribe(start)`, where `start` is `Now` (from the next
  keyframe) or `Back(duration)` (from the newest keyframe at or before now minus the
  duration). It gets, in one atomic step, the buffered frames from `start` and a receiver for
  every frame after them. No gap, no duplicate.
- **Consumers never slow ingest down.** Each consumer has a bounded queue. When a consumer's
  queue is full:
  - a live viewer (later) skips ahead to the next keyframe;
  - a recording drops to the next keyframe and reports the gap; the muxer starts a new init id
    there, and the recorder closes its current segment files at the gap, reports it to health,
    and continues. The recorder plan handles this.
- Frames are shared, not copied (reference-counted byte buffers), so ten consumers cost
  the same memory as one.

### Session lifecycle, reconnects and stalls

- A stream's session runs in the camera's worker while a consumer needs the stream (server
  foundation plan, "Demand"), and stops a short time after the last consumer leaves. The
  process supervisor starts the worker when the first stream of the camera is needed.
- **Connect**: OPTIONS, DESCRIBE, SETUP per track, PLAY, with digest or basic authentication.
  The session keeps itself alive within the timeout the camera gives (keepalive requests).
- **Reconnect** after any error with a backoff that grows from one second to sixty seconds, with
  jitter, and resets after a stable minute. The exact values are constants in code.
- **Stall detection** (the watchdog of the server foundation plan): a stream counts as stalled
  when no video frame has arrived for a fixed limit (5 seconds in rocko's code). A stalled
  session is torn down and reconnected, even though the TCP connection is still open. A silent
  audio track never ends a session whose video still flows: stream health reports the audio as
  silent.
- **A stream without keyframes**: when no keyframe has arrived for a fixed limit, the session
  is torn down and reconnected as well, because a camera normally starts a new connection with
  a keyframe. The
  limit is a constant in code (a starting value of 60 seconds, which step 2 checks against real
  cameras). Stream health reports it, and the probe's warning tells the user to set a fixed
  keyframe interval in the camera. This bounds what one group of pictures can cost: memory in
  the ring, the length of a segment file, and the wait of a new viewer.
- **Timestamp problems**: a timestamp that goes backwards or jumps far ahead starts a new init
  id (a gap) instead of passing on a broken timeline.
- **Health**: per stream: state (`connecting`, `streaming`, `reconnecting`, `refused`), codec,
  resolution, measured bitrate and frame rate, keyframe interval, last frame time, silent audio,
  whether its capture times come from sender reports, reconnects in the last hour, and the last
  error in words a person understands ("wrong password", "the
  camera refused another connection").

### Cameras that allow only one or two connections

Camera Assistant opens at most one connection per stream it uses. What it can still not
control is who else connects to the camera: in the Preview, Home Assistant's own live view
(go2rtc) keeps its connection.

- **Open only what is used.** The recorder needs the main stream. The substream is opened only
  when the camera is set to record it (registry field `recording.streams`), and later when
  detection needs it. In the Preview nothing else asks for it.
- **Recognise a refusal.** A camera that is full can answer in different ways: an RTSP error
  (for example 453 "Not Enough Bandwidth" or 503), a closed connection right after SETUP or PLAY, or
  a stream that never sends a frame. The session classifies these as `refused` and reports
  "the camera refused another connection; it may allow only a few at a time".
- **Give way in a fixed order.** When the substream is refused while the main stream works,
  the substream is given up and retried at a slow pace; the main stream is never given up for
  the substream.
- **Say it once at setup.** The probe (below) opens the streams the way the recorder will and
  warns when a second connection fails.
- **What solves it for good** comes later: when Camera Assistant serves live view (MVP), Home
  Assistant no longer needs its own connection. Until then, a restream from Camera Assistant
  for go2rtc is an option (open question 5).

### Probe

`cameras/probe` (an API command of this plan) takes a stream address and credentials, opens
the stream once and answers with what it found: codecs, resolution, frame rate, keyframe
interval, audio, and warnings. Warnings include: H.265 on every stream (it does not play in
every browser), no keyframe within a few seconds (only an IDR or IRAP picture counts; the
warning asks the user to set a fixed keyframe interval in the camera), G.711 audio
(converted), a refused second connection. The web interface calls it when a camera is added, and the user sees the result
before saving. The probe opens its connection in a camera worker, like every connection to a
camera.

### Libraries worth evaluating

The RTSP client and the fMP4 writer come from rocko. The audio encoder is open.

- **RTSP client**: rocko's RTSP source on Retina's sans-I/O core, with depacketizing of its
  own. Points to check against real cameras: H.264 cameras that change SPS/PPS during a
  stream, periodic intra refresh (which this plan does not take as a keyframe, decision 12),
  UDP, and `rtsps`. Fallback option for odd cameras: an FFmpeg process as a bridge
  (as Cairn does by default).
  The [camera notes](https://github.com/camera-assistant/camera-assistant/blob/b8e2877bf0230d60926f97b563a65fa27f0610fb/docs/camera-notes.md)
  cover all five sample streams over TCP and UDP. The source follows the H.264 resolution
  changes in one session. The SPS changes and the PPS stays the same. The longest keyframe
  interval is 10 seconds. All video gaps stay below 5 seconds and all complete video groups
  fit within 8 MiB. No sample needs a bridge. A simulated camera covers `rtsps`.
  An RTSP endpoint with an EvoStream server delivers H.264 and AAC-LC on both streams
  over TCP and UDP without a bridge. Its longest observed video gap was 161 ms, its
  largest complete video group was 759,807 bytes and its longest wait for an IDR was 5.020 seconds.
  Read-only queries on the Reolink Video Doorbell WiFi confirmed configurable GOP
  ranges of 1–2 seconds on the main stream and 1–4 seconds on the substream.
  At the configured frame rates the main stream sends an IDR every two seconds
  and the substream every four seconds. Both intervals span 40 frames.
  The Reolink main stream delivers 2560×1920 H.264 and AAC-LC directly over TCP and
  UDP at about 20 fps with 40 frames between IDRs. The longest video gap was 893 ms,
  the longest wait for an IDR was 2.266 seconds and the largest complete video group was
  1,085,376 bytes.
  The direct Reolink substream delivers H.264 and AAC-LC over TCP. The first observer
  could count time after disconnection as silence. A repeat with source exit tracking
  and a separate FFmpeg run showed no gaps over one second after startup. An initial
  UDP timeout did not recur in two source runs or an independent UDP-only FFmpeg run.
  The source received the first RTP packet 195 ms and 850 ms after PLAY respectively.
  Separate loopback tests delivered changing H.264 PPS values on both transports.
  The source flags recovery-only pictures as keyframes, which step 3 addresses.
  In a synthetic test with 310-frame groups at 5 fps, the longest stretch without
  an IDR exceeded 60 seconds while video kept arriving. The proposed limit still needs
  evidence from cameras with long intervals.
- **fMP4 writing**: rocko's muxer (`ca-mux`, on the `mp4-atom` crate), changed where it differs
  from the fragment format above (steps 4 and 5).
- **G.711 conversion**: decoding G.711 is a lookup table and needs no library. rocko's code
  encodes to Opus with libopus; an AAC encoder is not there (open question 2).

## Decisions

Settled by the project:

1. **Each stream is taken once and passed on compressed.** Nothing is transcoded to record.
   Reason: recording then runs on every box, and the camera's few connections are used once.
2. **The ring holds the last seconds per camera stream in memory as compressed frames, per
   track.** The muxer makes fMP4 fragments from these frames on the way to the recorder.
   Reason: pre-roll without writing to disk all the time, and one place for every consumer:
   the recorder, live viewers and detection each take the frames in the form they need.
3. **H.264 and H.265 video; AAC and Opus audio recorded as they arrive; G.711 converted.**
   The conversion runs in the camera worker, before the muxer. Reason: these are what home
   cameras send; G.711 does not play in browsers or in fMP4 players, and converting audio
   costs little.

Proposed in this plan (to confirm in review):

4. **A fragment starts with a keyframe and spans one group of pictures, except where a group
   of pictures outgrows the muxer's memory bound.** There the muxer ends the fragment at the
   bound, and the next one continues the group of pictures, marked as not starting with a
   keyframe; it never starts a segment file or a playback. Reason: a fragment that starts with
   a keyframe can start a recording or playback, and a cut falls on a keyframe. A camera that
   sends a very long group of pictures, or no further keyframe, keeps its footage, and the
   muxer's memory stays bounded.
5. **One track per fragment, with audio cut at the same moments as video.** Reason: this is a
   CMAF track, Matter cameras upload the same way so their segments are stored as they arrive,
   and aligned cuts keep both tracks in step for recording and playback. The price is a merge
   step for an MP4 download and an audio rendition in HLS, both cheap.
6. **`prft` carries the wall clock in every fragment.** Reason: the files then say when they
   were recorded, so the index can be rebuilt from them.
7. **A gap always starts a new init id.** Reason: one simple rule for consumers, whatever the
   cause of the gap.
8. **Consumers never block ingest.** Reason: a slow disk or a slow viewer must not stall the
   camera for everyone else.
9. **RTP over TCP by default.** Reason: no packet loss and no reordering on a busy Wi-Fi
   network. Over UDP, rocko's RTSP source has no reorder buffer and drops a packet that
   arrives after a later one.
10. **The ring always holds the current group of pictures of an open stream,** up to the ring's
    memory limit, and more only by the camera's pre-roll. Reason: a viewer gets a first picture at once, a recording starts at
    a keyframe without waiting, and a viewer's keyframe request is answered from the ring. The
    cost is one group of pictures of memory per open stream.
11. **Fixed stall limits, for video only.** A stream without a video frame for a fixed limit is
    reconnected; a silent audio track is reported, and never ends a session whose video flows.
    Reason: a fixed limit is simpler, and a camera whose video frames come further apart than
    the limit has not been shown to exist. Silent audio says nothing about whether the video
    still arrives, and ending the session for it would cost video. A stream without a keyframe
    for a longer fixed limit is reconnected as well, which bounds what one group of pictures can
    cost in the ring, in a segment file and in a viewer's wait.
12. **Only an IDR or IRAP picture is a keyframe.** A picture with an SEI recovery point is not a
    place to cut, to start pre-roll or to start a viewer. The probe warns about a camera that
    sends no keyframe within a few seconds. Reason: a recording that starts at a recovery point
    shows a broken picture until the refresh is complete, and most cameras can be set to a fixed
    keyframe interval.
13. **RTSP is the ingest that this plan promises.** rocko's HLS and MPEG-TS sources (`ca-http`)
    stay in the code, chosen by the `http` or `https` scheme of a stream address, but no plan
    promises them. Reason: they cost nothing at run time and weaken no sandbox: a worker that
    runs one may connect only to the port of the stream address, as for an RTSP camera, and the
    source follows only addresses of the same origin.
14. **The details of a fragment travel in the pipe, in a header before its bytes.** One pipe
    carries both tracks of a recording. Reason: details and bytes are one ordered stream, so they
    cannot drift apart or arrive in another order, and a crash cuts both at the same point.
    rocko's code already writes the pipe of a live HLS output as records behind a header. That
    header holds only a kind, a keyframe flag, a duration and a length, so a recording gets a
    header of its own. The process supervisor passes the pipe of a recording on without reading
    it.

## Steps

1. **[server] Sample streams for tests.** A set of short sample recordings (H.264 and H.265;
   AAC, Opus and G.711 audio; one without audio; one with a long keyframe interval; one with a
   resolution change) and a script that serves them as RTSP through MediaMTX with FFmpeg, for
   local development and for CI. A README that says how each file was made and under which
   licence. From rocko: a simulated RTSP camera with fault injection, and interop tests where
   FFmpeg publishes a synthetic stream (H.264 or H.265; AAC, PCMU, Opus, G.722 or no audio; a
   keyframe every second) through MediaMTX. This step adds sample files for what the synthetic
   stream does not cover, such as a long keyframe interval and a resolution change.
2. **[server] RTSP client on real cameras.** The client is rocko's RTSP source. Connect it to
   the sample streams and to as many real cameras as contributors can test. Write down per
   camera what works and what does not, with the points listed under "Libraries worth
   evaluating". The result goes into this plan and the camera notes (step 12).
3. **[server] RTSP session.** From rocko: one session per stream with authentication, TCP and
   UDP transport, keepalive, clean teardown, and frames with timestamps out, in the camera
   worker. This step hands the stream address and credentials from the registry to the
   worker, and checks that credentials never reach a log line. rocko's source takes the first
   video stream and the first audio stream of the SDP; this step tests on real cameras that
   these are the streams to record. rocko's depacketizer (`ca-codec`) also marks a frame with
   an SEI recovery point as a keyframe; this step marks only IDR and IRAP pictures (decision
   12), so the ring, the muxer and live view all start at the same pictures. rocko's clock
   mapping reads the sender reports per connection; this step shares it between the
   connections of one camera where their reports show one clock, so the main stream and the
   substream are on one timeline ("Timing"), and it gives the camera's streams one mapping from
   the monotonic clock to the wall clock. Tests with a picture that is not an IDR and has a recovery frame count above
   zero, with two streams whose sender reports share one camera clock, and with two streams whose
   reports disagree.
4. **[server] H.264 and H.265 to fMP4.** From rocko: the muxer (`ca-mux`) with parameter sets
   in `avcC` and `hvcC`, keyframe detection, `mfhd`, `tfdt` and composition offsets, on frames
   from the ring. This step brings it to the fragment format above: a fragment is cut at
   keyframes, where rocko's muxer also cuts every second by default (decision 4); `prft` with
   the wall clock (decision 6); and a new init id with a new init segment at a gap or a change
   of parameter sets (decision 7), where rocko's muxer puts a gap as a hole in one timeline and
   ends the recording at a codec change. rocko's muxer also ends a fragment that reaches its
   memory bound (the recording's queue bound, 8 MiB by default), because the frames of an
   unfinished fragment are outside the limits of the ring and the queue; that bound stays, and
   the fragment after it is marked as not starting with a keyframe, in its sample flags and in
   the fragment metadata (decision 4). It also adds the records with the fragment metadata to the
   pipe of a recording (decision 14), next to the records that rocko's code has for a live HLS
   output. Tests that feed the sample streams and check the boxes, a test with a stream that sends
   no further keyframe, and tests that the records are read back whole however the pipe splits
   them and that a broken header ends the recording.
5. **[server] Audio into fMP4.** AAC and Opus as their own track, cut at the same moments as
   the video into fragment pairs. rocko's muxer writes video and audio into one `moof` with one
   init segment for both; this step writes one track per init segment and per fragment
   (decision 5), and both tracks into the records of the one pipe (decision 14). Tests with each
   sample stream.
6. **[server] G.711 conversion.** From rocko: G.711 decoding and an Opus encoder, in the
   camera worker before the muxer; rocko's code converts G.711 and G.722 to Opus for a
   recording. This step encodes to the codec chosen in open question 2, and adds an encoder if
   that is AAC. Tests on a sample stream.
7. **[server] The ring.** From rocko: a ring per track with whole groups of pictures, audio
   that follows the video, a bound by time and by bytes, shared frames, a join at a point in
   the ring without a gap, and a recording queue that drops to the next keyframe and reports a
   gap. rocko's code always keeps the newest group of pictures of a video track in a cache of
   its own, which a new viewer starts from, and keeps its ring only while a pre-record window is
   set. This step adds `subscribe(start)` with `Now` and `Back(duration)`, the size rule from
   the camera's pre-roll on top of the current group of pictures (decision 10), and the health
   report when the memory limit drops a group of pictures. Unit tests with fake frames,
   including slow and fast consumers and a group of pictures larger than the memory limit.
8. **[server] Reconnects and stall detection.** From rocko: reconnect with a backoff from 1 s
   to 60 s with jitter, reset after a minute of streaming; a stall watchdog; a new epoch on a
   timestamp jump or a reconnect; and the start and stop of a worker on demand. rocko's
   watchdog also ends the connection after 10 s without audio, while video still flows; this
   step reports silent audio in stream health instead (decision 11), and it adds the reconnect
   of a stream that sends no keyframe within the limit. Gaps become new init ids in the muxer
   (step 4). Tests with rocko's simulated camera, which stalls, closes and jumps, a test with a
   stream whose audio goes silent while its video flows, and a test with a stream that sends no
   further keyframe.
9. **[server] Stream health.** The health items per stream and the `stream_status` event, so
   the web interface and Home Assistant can show them. They build on the numbers per stream
   that rocko's code reports.
10. **[server] Connection limits.** Classify refusals, give way in the fixed order, and the
    health message. rocko's source does not tell a refused connection (453, 503, a close after
    SETUP or PLAY) from other errors; this step adds that. Tested with a MediaMTX setup that
    limits readers, and on real cameras.
11. **[server] Probe command.** `cameras/probe` with the result and the warnings described
    above. rocko's code has no probe command; this step builds one on its RTSP source, run in
    a camera worker.
12. **[documentation] Camera notes.** A page where users and contributors list cameras they
    tested, with the stream addresses and quirks they found.

## Order

Step 1 comes first; it feeds every test. Step 2 needs step 1.
Steps 4 and 7 can start in parallel with step 3, against recorded frames from step 1. Step 5
needs step 4. Step 6 needs step 5 and open question 2. Step 8 needs steps 3 and 7 and the
process supervisor of the server foundation plan. Steps 9 and 10 need step 8. Step 11 needs step 3.
Step 12 can start at any time.

The recorder plan can start writing segment files as soon as steps 4 and 7 are in, with
fragments from the sample streams.

## Open questions

1. **Do Matter cameras cut video and audio at the same moments?** Fragment pairs assume that
   they do. If a camera's audio segments do not line up with its video segments, the recorder
   stores them as they arrive and pairs them by time instead of by number. The Matter spike
   answers this.
2. **G.711 converted to what?** AAC plays everywhere, HLS included; an encoder in Rust has to be
   found or bound (FFmpeg's AAC encoder, or another). Opus has a mature open encoder
   (libopus), but support for Opus in fMP4 differs between players and has to be tested
   in Safari. rocko's code converts to Opus and has no AAC encoder. Recommendation: decide
   after a test of both in the browsers that the web interface supports.
3. **How long is the ring?** It has to cover the camera's pre-roll (registry field
   `recording.pre_roll`, a setting in the web interface), so the maximum pre-roll decides the
   ring's memory. Proposal: a maximum of some tens of seconds, a default of a few seconds, and a
   ring sized from the camera's own setting plus one group of pictures. rocko's code allows a
   window of at most 300 s by default.
4. **Wall clock and drift.** How far may the server's clock and a stream's capture times drift
   apart before a re-anchor? Read Moonfire's `design/time.md` and decide.
5. **A restream for go2rtc before the MVP?** Camera Assistant could offer an RTSP stream from
   the ring so Home Assistant's live view stops taking its own connection. That needs an RTSP
   server in Rust, which Retina does not have. Proposal: not in the Preview; the MVP replaces
   it with live view from Camera Assistant.
6. **Which substream setting by default?** Recording only the main stream in the Preview keeps
   connections free. Recording the substream as well makes thumbnails cheaper and helps
   playback on weak devices later. Proposal: main only by default; substream on request.

## Later, and what this must not block

- **Live view (MVP).** WebRTC for RTSP cameras, and live fMP4 over HTTP. rocko's code serves
  WebRTC from the camera worker: a viewer gets the camera's RTP packets as they arrive and
  starts from the newest group of pictures, and AAC is converted to Opus. The live view plan
  fits it to Camera Assistant.
- **Detection modules (MVP).** The core services read the substream's compressed frames from
  the worker's pipe, like any consumer of the ring, and send them to the module (detection
  plan).
- **Matter live view through the server, and a near-live feed from continuous Push AV.** Both
  put frames into the same ring.
- **Cameras that only offer WebRTC.** A WebRTC peer as another ingest.
- **ONVIF discovery and two-way audio.** Not part of ingest in the Preview.
- **Recovery points as places to cut,** when tested cameras need it: some H.264 cameras send no
  IDR picture after the first one and refresh the picture in parts, marked with an SEI recovery
  point. A recovery point would then start a fragment as well, and the file would say how many
  frames the picture needs to recover (the `roll` sample group of ISO/IEC 14496-12). Decision 12
  keeps the keyframe flag in one place, the depacketizer, so this is a change there and in the
  muxer.
