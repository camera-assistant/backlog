# Matter cameras record to Camera Assistant

Status: draft plan for the Preview phase. Epic: 06. This is the technical companion of the epic on the project board. It is written so a developer or a coding agent can start on a step without asking what was meant.

Terms used here:

- **Matter Server**: the Matter controller that Home Assistant uses ([matter-js/matterjs-server](https://github.com/matter-js/matterjs-server)). Camera Assistant talks to it over its WebSocket API, next to Home Assistant.
- **Push AV**: the Push AV Stream Transport cluster. The camera uploads its video as CMAF segments over HTTPS to an address the controller sets.
- **Upload endpoint**: the HTTPS server inside Camera Assistant that receives those uploads.
- **Data model**: the public XML description of every Matter cluster in the Matter SDK ([connectedhomeip/data_model](https://github.com/project-chip/connectedhomeip/tree/master/data_model)). The full specification text is not public, so facts below come from the data model and the SDK code.

## Problem

A Matter camera has no recorder in the home today.

- Matter defines one thing for recording: the camera can be told to push its video to an HTTPS address. Whoever owns that address stores, indexes and plays back. Matter has no recorder device type, no clip catalogue, no timeline and no retention rules.
- Home Assistant shows Matter cameras with live view through the Matter Server, but it records nothing from them. The Matter Server passes Push AV commands on, but nothing uses them, and it does not protect a recording stream.
- The one platform that records Matter cameras today records to its own cloud. A household that wants its video to stay at home has no option.

Camera Assistant becomes the place a Matter camera uploads to. The camera then records to local and network storage, on its own motion events, continuously, or on command, without a cloud.

## What exists

**In Matter (data model 1.6.1, with the 1.7 draft noted).**

| Part | What it gives | Source |
|---|---|---|
| Camera device type | Push AV Stream Transport is **optional** on a camera. A certified camera may offer only WebRTC live view and no upload at all. | `data_model/1.6.1/device_types/` |
| Push AV Stream Transport (0x0555) | `AllocatePushTransport`, `ModifyPushTransport`, `DeallocatePushTransport`, `SetTransportStatus`, `ManuallyTriggerTransport`, `FindTransport`. Events `PushTransportBegin` and `PushTransportEnd`. The configuration is fabric-scoped. Allocation needs Manage privilege. | [data model](https://github.com/project-chip/connectedhomeip/tree/master/data_model) |
| TLS Certificate Management (0x0801) | The controller installs trusted root certificates on the camera (`ProvisionRootCertificate`, at most 3000 bytes DER). The camera generates a key and a signing request (`ClientCSR`). The controller signs it and installs the result (`ProvisionClientCertificate`). Needs Admin privilege. | data model |
| TLS Client Management (0x0802) | A "TLS endpoint": host name (4 to 253 bytes), port, which root to trust and which client certificate to present. Needs Admin privilege. | data model |
| Zone Management (0x0550) | Zones with motion triggers and sensitivity. Events `ZoneTriggered` and `ZoneStopped`. Optional on a camera. | data model |
| Camera AV Stream Management (0x0551) | Streams per usage (recording, live view, analysis), encoder limits (`MaxConcurrentEncoders`, `MaxEncodedPixelRate`, `MaxNetworkBandwidth`, `MaxContentBufferSize`), privacy switches. | data model |

Facts from the data model and the SDK code that shape the upload endpoint:

- **Transport options.** Stream usage and lists of video and audio streams, a TLS endpoint id, a URL of 13 to 2000 characters, trigger options, the ingest method (only CMAF ingest) and container options (only CMAF, with a segment duration of 500 to 65500 ms and an optional chunk duration of at most half a segment). An optional expiry time.
- **URL rules** (SDK `PushAVStreamTransportLogic::ValidateUrl`, [source](https://github.com/project-chip/connectedhomeip/blob/master/src/app/clusters/push-av-stream-transport-server/PushAVStreamTransportLogic.cpp)): `https` only, a host is required, the path must end with `/`, no query string and no fragment. There is no room for a token in the URL: the camera is known by its client certificate.
- **Mutual TLS is mandatory.** The SDK refuses a push transport whose TLS endpoint carries no client certificate.
- **The camera is the HTTP client.** The SDK camera uploads with libcurl, HTTP/2 and PUT, and verifies the server's certificate and host name ([pushav-uploader.cpp](https://github.com/project-chip/connectedhomeip/blob/master/examples/camera-app/linux/src/uploader/pushav-uploader.cpp)).
- **Path layout** under the URL, as the SDK's reference ingest server validates it ([validation.py](https://github.com/project-chip/connectedhomeip/blob/master/src/tools/push_av_server/src/validation.py)):
  - `session_<N>/index.mpd` or `session_<N>/index.m3u8`
  - `session_<N>/<track>/index.m3u8`
  - `session_<N>/<track>/<name>.init`
  - `session_<N>/<track>/segment_<M>.m4s`
  - A dynamic MPD marks the start of a session. A static MPD marks its end.
- **Triggers.** `Continuous` (streams while the transport is active), `Motion` (camera motion, optionally limited to zones, sensitivity 1 to 10) and `Command` (only through `ManuallyTriggerTransport`, with a reason: user, automation, emergency or doorbell press). The 1.7 draft adds a provisional trigger on detected context.
- **Clip timing** for motion: initial length, extension on new motion, maximum length, and a cool-down after a clip. Pre-roll (`MaxPreRollLen`) is required for motion and command triggers. A pre-roll that conflicts with the key-frame interval is refused.
- **One trigger is one session** (`session_<N>`). `PushTransportBegin` and `PushTransportEnd` carry the connection id, trigger type, activation reason and, since revision 2, the CMAF session number. That lets a controller match uploads to triggers. Session numbers count per transport: a new transport of the SDK camera starts at `session_1` again, and a connection id can come back after its transport is removed.
- **Codecs.** Video: H.264 is mandatory, H.265 and AV1 are optional. Audio: Opus is mandatory, AAC is optional. Streams arrive as the camera encodes them.
- **Time.** TLS certificates have dates, so a camera needs a clock to check them. The SDK camera refuses a root certificate that is expired or not yet valid with the status `DynamicConstraintError` (207). It takes the setup without a Matter time, because it uses its system clock. A status `InvalidTime` exists in the data model; when a camera returns it is not known.
- **Large commands need Matter over TCP.** The data model marks the commands that install certificates, create the TLS endpoint and allocate the push transport as large messages. They go over Matter over TCP only. The WebRTC commands for an offer and an answer are marked the same way.

**In the Matter SDK.** A reference ingest server ([push_av_server](https://github.com/project-chip/connectedhomeip/tree/master/src/tools/push_av_server)) in Python runs on a local address with its own certificate authority. It signs camera requests, accepts the uploads and validates them. It is a test tool, not a product. The certification tests (`TC_PAVST_*` in [python_testing](https://github.com/project-chip/connectedhomeip/tree/master/src/python_testing)) show the exact order of setup: root certificate, signing request, TLS endpoint, allocation. A Linux reference camera ([camera-app](https://github.com/project-chip/connectedhomeip/tree/master/examples/camera-app)) implements the uploader, pre-roll and zones. No production-grade open-source upload server was found.

**In the Matter Server.** The WebSocket API ([websockets_api.md](https://github.com/matter-js/matterjs-server/blob/main/docs/websockets_api.md)) has:

- generic commands: `device_command` and `batched_device_commands` for any cluster command, `read_attribute`, `write_attribute`. `device_command` returns the camera's answer, and does the whole Push AV setup: both TLS clusters, the streams and the transport;
- `node_event`, which forwards Matter events from devices to every listening client, decoded by field name. The Push AV events arrive this way too;
- a camera API for live view: `camera_get_capabilities`, `camera_start_stream`, `camera_stop_stream`, `camera_snapshot`, `camera_release_stream`, and the events `camera_session_ended` and `camera_stream_evicted`.

The server manages a camera's limited encoders for its clients. When a camera is full it reuses streams, asks for smaller ones, and can free idle streams of other controllers. `allow_eviction: false` turns that off for one request ([CAMERA_LIMITATIONS.md](https://github.com/matter-js/matterjs-server/blob/main/docs/CAMERA_LIMITATIONS.md)). It does not look at push transports when it frees streams. Its time sync is off by default; without it, it only pushes the time to a camera that refuses a TLS-based ICE server because its clock is not set. The matter.js library has generated client types for Push AV but no ingest server ([matter.js](https://github.com/matter-js/matter.js)).

What this plan says about the behaviour of a camera (setup, streams, restart, clock) was seen with the SDK's Linux camera app, not with a camera on sale ([results](../research/matter-push-av-spike.md)). Step 1 checks it on real cameras.

**In other projects.** The UGREEN ID500 Pro sends its recordings to a local hub; whether that is Push AV is not confirmed ([Matter Alpha](https://www.matteralpha.com/news/ugreen-matter-camera-id500-pro-opens-for-preorder-with-homeagent-hub)). A SmartThings community thread describes Push AV uploads with the same session layout to its cloud, and bugs in motion-triggered clips ([SmartThings community](https://community.smartthings.com/t/matter-cameras-device-initiated-recording-never-produces-a-clip-the-upload-url-only-accepts-one-session/310641)).

**In rocko.** The server is built on [rocko](https://github.com/edenhaus/rocko), a media daemon for Home Assistant, written in Rust (see the [server foundation plan](server-foundation.md)). It has no Push AV support. Its code has WebRTC cameras as a source, which the WebRTC fallback (component 8) needs:

- rocko makes the offer, and the client of its control API relays the signalling to the camera and back.
- H.264, H.265, Opus, PCMU and PCMA. The offer carries host candidates only.
- It is tested against a simulated camera, and a recording from such a source passes an end-to-end test.

**In Cairn.** [Cairn](https://github.com/bbangert/cairn-nvr) has no Matter support. Its event clips and SQLite index are a reference for the recorder, not for this epic.

## Concept

```
            Matter fabric (Home Assistant's)
  camera  <---------------------------------  Matter Server  <--- WebSocket ---  Camera Assistant
    |                                                                               |
    |  HTTPS PUT, mutual TLS, CMAF segments                                         |
    +------------------------------------------------------------------>  upload endpoint
                                                                                    |
                                                                     recorder, ring, event logic
```

Control runs from Camera Assistant through the Matter Server to the camera. Video runs from the camera straight to Camera Assistant. Home Assistant is not in either path.

### Components in the server

**1. Certificate authority (`matter::ca`).**

- One root key and root certificate per Camera Assistant installation, created on first start and kept in the app's data folder. The private key never leaves the app.
- The root certificate must fit in 3000 bytes DER. An ECDSA P-256 key keeps it small.
- A server certificate for the upload endpoint, signed by the root, with subject alternative names for every host the app hands to cameras (an IP address, a local DNS name, or both; see the open questions).
- Signing a camera's request: input is the DER request from `ClientCSR`, output is a client certificate for that camera. The app stores the certificate's fingerprint with the camera id. That record is how the upload endpoint knows which camera is uploading.
- Rotation: the server certificate can be reissued without touching cameras, because cameras trust the root. A new root means a new setup on every camera.
- Libraries worth evaluating: `rcgen` for certificates and signing, `rustls` for the TLS server with client certificate checks.

**2. Upload endpoint (`ingest::push_av`).**

- An HTTPS server on its own port, separate from the API port, so its TLS settings (client certificates required) never mix with the API's.
- TLS ends in the core services, which hold the server's key and know the camera from its client certificate ([server foundation plan](server-foundation.md)). The bytes of an upload are not parsed there: they go through a pipe to the camera's worker, because a camera's bytes are always checked first in that camera's worker. The worker checks the segments and hands them to the recorder through its pipe, as it does for any other source.
- The process supervisor starts the camera's worker when an upload begins, and ends it when the camera has been idle for a short time. A camera that uploads only on events costs no worker memory in between. A camera that records continuously keeps its worker, as an RTSP camera does.
- HTTP/2 and HTTP/1.1. The SDK camera uses HTTP/2; whether real cameras also use HTTP/1.1 is for the spike.
- Mutual TLS: a client certificate signed by the app's root is required. The fingerprint maps to a camera. An unknown certificate is refused at the TLS layer.
- The URL given to a camera is `https://<host>:<port>/push/<camera id>/<transport>/`. `<transport>` is a value that the app makes new for every transport it allocates: session numbers start again with a new transport, and two transports of one camera can upload at the same time. The path must end with `/`. The camera id in the path must match the camera of the certificate; a mismatch is refused with 403. A transport value that the app does not know gets 404.
- Accepted: `PUT` of `.init`, `.m4s`, `.mpd` and `.m3u8` under `session_<N>/` and `session_<N>/<track>/`, following the path layout above. Anything else gets 404 or 405. A size limit per request protects the disk.
- Each init segment and media segment is handed to the recorder as it arrives, once the worker has checked it (`intake_init`, `intake_segment` in the recorder plan). The `session` it hands over is the transport value together with the session number, so two transports of one camera never give the recorder the same session. The recorder owns the files, the index and retention; this component only receives, checks and hands over.
- The stored segments are CMAF already, so playback can serve them as HLS without any conversion.

**3. Session tracking (`ingest::push_av::session`).**

- A session is known by its camera, the transport value in its URL and its session number (`session_<N>`).
- A session with a motion or command trigger is one event with its clip: its camera, start, end, tracks, codecs and trigger.
- A session with the continuous trigger is continuous footage (recording spans in the index), not an event. Events on top of it come from the camera's own zone and motion events (component 7).
- Start: the first upload of a session, or a dynamic MPD. End: a static MPD, the `PushTransportEnd` event, or a timeout when neither arrives (a camera that reboots mid-session).
- `PushTransportBegin` and `PushTransportEnd` give the trigger type and the reason (motion, command with its reason, continuous). The connection id leads to the transport, and the CMAF session number to its uploads.
- For continuous recording the sessions are long. The recorder decides how they map to its segments on disk.

**4. Matter Server client (`matter::server`).**

- A WebSocket client for the Matter Server's API: connect, check the schema version, `start_listening`, keep the node list current, reconnect with backoff.
- Finds camera endpoints by device type (Camera, Video Doorbell, Floodlight Camera; Audio Doorbell and Snapshot Camera are not video recorders) and reads which clusters each has. A camera without Push AV is shown as "live view only" or falls back to WebRTC (component 8). A camera that cannot be reached over Matter over TCP cannot be set up: the first large command fails. The app then shows that this camera cannot record, with the reason. The WebRTC fallback does not help, because its commands are large too.
- Receives `node_event` for the clusters it cares about: Push AV, Zone Management, the doorbell's switch.
- Receives `camera_stream_evicted`. The Matter Server sends it only to connections that have issued a `camera_*` command, and `device_command` is not one. So the client calls `camera_get_capabilities` for each camera after every connect.
- The address of the Matter Server comes from settings. With Home Assistant on Home Assistant OS, the integration can hand it over later; in the preview the user enters it or the app finds the Matter Server app on the same host (see the open questions).

**5. Camera setup (`matter::setup`).** Every command goes through the Matter Server's `device_command`, one at a time. The TLS and time clusters are on endpoint 0, the stream and Push AV clusters on the camera's endpoint. Certificates, the nonce and the host name are byte strings and go in as base64. A new id is asked for with `null`.

1. Read the camera's TLS and Push AV attributes. Set its time (`SetUTCTime`, Time Synchronization cluster, 0x0038). A refusal is harmless: a camera may keep its own clock.
2. Install the app's root certificate (`ProvisionRootCertificate`), unless it is there already. Keep the returned id.
3. Ask the camera for a signing request (`ClientCSR`), sign it, install the result (`ProvisionClientCertificate`). Keep the id.
4. Create the TLS endpoint (`ProvisionEndpoint`) with the upload host, port, root id and client certificate id.
5. Allocate the camera's video and audio streams for recording (`VideoStreamAllocate`, `AudioStreamAllocate`). The video stream is asked for with one size, the minimum equal to the maximum, so a live view that shares it cannot narrow it (see open question 11). Nothing holds these streams until the Matter Server can (see "What the Matter Server must gain"), so step 6 follows at once. If the stream is freed in between, step 6 fails and the setup allocates again.
6. Allocate the push transport (`AllocatePushTransport`) with a URL of its own (component 2), the trigger options of the recording mode, the segment duration and the pre-roll.
7. Switch the transport on (`SetTransportStatus`, active). A new transport is inactive, and an inactive transport uploads nothing and refuses a manual trigger.
8. Store the connection id, the transport value of the URL and everything needed to undo the setup.

A certificate that is valid by the server's clock and that the camera refuses because of its dates (status 207) is shown as a clock problem, of the camera or of the server.

Teardown, when the camera is removed or recording is switched off, in this order: the transport, the TLS endpoint, the client certificate, the root certificate, the streams. The camera refuses to remove a certificate that is still in use. Then the app forgets the fingerprint.

Compare and repair runs on every start of the app, when the Matter Server or the camera reconnects, on `camera_stream_evicted`, and when expected segments stay away. The app compares what it stored with what the camera reports (`FindTransport`, the allocated streams) and repairs differences:

- **The recording stream is gone.** The transport still reads as active and still names the stream, so the app checks that the stream itself exists. Repair: remove the transport, allocate the stream again, create a new transport and switch it on.
- **The camera restarted.** The SDK camera keeps its certificates, streams and transport, and the transport reads as active, but uploads do not resume. Switching it off and on does not help. Repair: remove the transport, create a new one on the same streams and switch it on. On a continuous transport the missing segments show the problem; for the other triggers see open question 12.

**6. Triggers and recording modes (`matter::triggers`).**

| Recording mode in Camera Assistant | Push AV trigger |
|---|---|
| Off | No transport, or the transport set inactive (`SetTransportStatus`) |
| On events | `Motion`, with the camera's zones when it has them, a pre-roll and clip timing |
| Continuous | `Continuous` |
| A clip on request (`record_clip` from Home Assistant, a doorbell press) | `ManuallyTriggerTransport` with the reason `Automation`, `UserInitiated` or `DoorbellPressed` on a `Command` transport |

Whether one camera accepts a `Command` transport next to a `Motion` or `Continuous` transport, given its few encoders, is for the spike. If it does not, a clip on request on a continuous camera is cut from the continuous footage instead.

Pre-roll is the camera's one per-camera setting (`recording.pre_roll`, server foundation plan). The camera does the buffering, so the server sends that value as `MaxPreRollLen` when it allocates the transport, clamped to what the camera supports. Proposed defaults, to confirm in the spike: a segment duration of 4 seconds (cameras tested with the Matter Server only accepted a 4000 ms key-frame interval, and a segment should start on a key frame), and clip timing from the camera's own defaults where it reports them.

**7. Event following (`matter::events`).**

- `ZoneTriggered` and `ZoneStopped` become motion events with the zone, handed to the event logic, which links them to the recording of the same time.
- `PushTransportBegin` and `PushTransportEnd` open and close recordings (component 3).
- A doorbell press (the switch cluster of a Video Doorbell) becomes a doorbell event and can start a clip.
- The event model follows the labels and per-zone triggers of Matter, so the later AV Analysis Node role fits without a new model.

**8. WebRTC fallback, for cameras without Push AV (MVP).**

- Camera Assistant holds a WebRTC session to the camera through `camera_start_stream` with the usage for recording and `allow_eviction: false`.
- It uses a receive-only WebRTC peer, rocko's WebRTC source, on the WebRTC library chosen in the live view plan. The session runs in the camera's worker, as an RTSP connection does. The worker puts the camera's frames into the ring, and its muxer turns them into fMP4 fragments for the recorder.
- Camera Assistant makes the offer, as rocko's WebRTC source does. Matter allows it: the controller sends its offer to the camera with `ProvideOffer` (WebRTC Transport Provider cluster, 0x0553), and the camera answers through the controller's WebRTC Transport Requestor cluster (0x0554) with `Answer` and `ICECandidates` (data model). The Matter Server relays the offer, the answer and the candidates between Camera Assistant and the camera through `camera_start_stream`, which takes the offer, and `webrtc_callback`, which brings the camera's answer and candidates back.
- A non-browser peer can offer a higher H.264 level than a browser and so get 1080p or more.
- It costs an encoder slot all the time, so it is only used for a camera without Push AV, and only in the continuous or events mode the user picks.

### What the Matter Server must gain

One thing: **protection of recording streams.** The rest is there: `device_command` for the TLS and Push AV clusters, decoded events, the time (`SetUTCTime`), and the signalling for the WebRTC fallback.

**The gap.** When a camera is full, the Matter Server frees a stream that the camera reports as not referenced. The SDK camera reports no reference for a recording stream, also while its push transport is active. A live view with the default options then frees the recording stream, and uploads stop without an error: the transport still reads as active. When no transport exists yet, `AllocatePushTransport` fails instead. A recording stream with a wide size range is shared and not freed, but the live view narrows it, and the recording loses resolution.

**What is asked of the Matter Server:**

1. Never free a stream that a push transport in the camera's `CurrentConnections` uses.
2. A way for a client to allocate and hold a stream before its transport exists, and to release it.
3. Avoid narrowing such a stream for a live view, when the camera has room for another stream.

**Until then, Camera Assistant:**

- asks with `allow_eviction: false` for every live view it starts itself through the Matter Server. The recording goes on, and on a camera with one encoder the live view can be refused (error 103);
- watches for `camera_stream_evicted` and for missing segments, and repairs the setup (component 5).

This does not cover live views that others start, such as Home Assistant's, which Camera Assistant's own player uses for Matter cameras in the MVP ([live view plan](live-view.md)). They can still stop a recording until the repair (see open question 11).

This work lands in [matter-js/matterjs-server](https://github.com/matter-js/matterjs-server) as pull requests there. The interface is agreed with its maintainers first, in an issue in that repository.

### Data shapes

A Matter camera in Camera Assistant's registry:

```
MatterCameraSource {
  node_id, endpoint_id,               // in the Matter Server
  device_type,                        // camera, video doorbell, floodlight camera
  has_push_av, has_zones, has_doorbell,
  video_codecs, audio_codecs,         // as the camera states them
  push: {                             // empty until set up
    root_cert_id, client_cert_id, client_cert_fingerprint,
    tls_endpoint_id, connection_id,
    trigger, segment_ms, pre_roll_ms,
  },
  state: not_set_up | setting_up | recording | idle | error(reason)
}
```

An upload session, handed to the recorder:

```
PushSession {
  camera_id, transport, session_number, connection_id,
  trigger, activation_reason,         // from PushTransportBegin
  tracks: [{ name, kind: video|audio, codec, init_path }],
  started_at, ended_at,               // ended_at empty while open
  segments: [{ track, number, path, size, duration }]
}
```

## Decisions

1. **Camera Assistant is the upload endpoint, and it runs the certificate authority.** The spec leaves recording to whoever owns the upload address. Only then does video stay in the home and need no cloud.
2. **Camera Assistant works through the Matter Server, not as a Matter controller of its own.** The Matter Server already holds the camera on Home Assistant's fabric and manages its streams. A second fabric would need a second commissioning and would compete for the same few streams without coordination.
3. **Push AV first, WebRTC as the fallback.** Push AV delivers finished CMAF segments, so recording needs no media pipeline. WebRTC costs an encoder slot all the time and a full WebRTC stack. The fallback comes in the MVP.
4. **Segments are stored as they arrive.** No conversion. HLS playback serves the CMAF segments directly.
5. **The camera is known by its client certificate.** The URL cannot carry a token, and the spec requires mutual TLS.
6. **A spike with real cameras comes first.** Three points are unproven, and they decide the design of the endpoint (see the open questions).
7. **The changes to the Matter Server are made there, in the open,** with an agreed interface before the code.
8. **Uploaded bytes are checked in the camera's worker first.** TLS ends in the core services; the bytes go through a pipe to the camera's worker, which checks the segments and hands them to the recorder. The process supervisor starts the worker when an upload begins and ends it when the camera is idle. Reason: a camera's bytes are first read in a sandbox for every source, so a camera that sends broken or hostile segments costs its own recording, never the recordings of the other cameras or the API. A camera that uploads only on events costs no memory between uploads. The same worker holds the camera's WebRTC session, and later puts a near-live feed from Push AV into the ring.
9. **Camera Assistant makes the WebRTC offer for the fallback, and the Matter Server relays it.** Reason: Matter lets a controller provide the offer (`ProvideOffer`), and rocko's WebRTC source makes the offer already.
10. **All TLS, stream and Push AV commands go through the Matter Server's generic `device_command`.** Reason: it covers the whole setup, returns the camera's answers, and needs no change in the Matter Server. Typed commands would add nothing that a first version needs, except a way to hold a stream, which is asked for separately.
11. **Camera Assistant's own live views never take a recording stream, and the recorder repairs a setup that others break.** It asks with `allow_eviction: false`, watches for `camera_stream_evicted` and for missing segments, and sets the transport up again. Reason: a recording that stops does so without an error, and the Matter Server does not protect it yet.

## Steps

1. **[matter] Spike: Push AV from real cameras to a local endpoint.** Run the SDK's reference ingest server, or a small prototype, on the local network. Set up Push AV on as many certified cameras as can be found, through a Matter controller that can send the cluster commands (the SDK's camera controller or the Matter Server's `device_command`). Answer, per camera: is Push AV there at all; is an IP address accepted as host; is the host name checked against the certificate; does it support Matter over TCP; how is the clock set, and what does a camera with a wrong clock do; which triggers, segment durations and pre-roll values are accepted; HTTP/2 or HTTP/1.1; can a command transport live next to a motion or continuous one; how events and uploads line up in time, and whether the session number of an event matches its uploads; does the camera report a reference for a stream that a push transport uses; do uploads resume after a restart, for each trigger, and do the session numbers go on; how many encoders does it have, and what does a live view do to a running recording. Write the results in `docs/research/matter-push-av-spike.md` in the backlog.
2. **[server] Certificate authority.** Root key and certificate on first start, server certificate with the right names, signing of a camera's request, the fingerprint record, server certificate renewal. Unit tests with requests made by `openssl` and by the SDK's tools.
3. **[server] Upload endpoint.** HTTPS with mutual TLS on its own port in the core services, HTTP/2 and HTTP/1.1, the path layout, PUT only, the camera check, size limits. The bytes go through a pipe to the camera's worker, which the process supervisor starts when an upload begins and ends when the camera is idle; the worker checks the segments and hands them to the recorder (decision 8). rocko's worker reads only from the network. This step adds a source that reads uploaded segments from a pipe, and the control API command by which the process supervisor makes that pipe and gives the worker its read end and the core services its write end. Tests with a client that uses a signed client certificate, with requests the SDK server's validation would refuse, with broken segments that the worker refuses, and with a camera that uploads again after its worker has ended.
4. **[server] Upload sessions become recordings.** Start and end of a session from manifests, events and timeouts. Tracks and codecs read from the init segments. A motion or command session opens and closes one event in the recorder; a continuous session is footage without an event. Segment files closed at the end.
5. **[matter] Matter Server: agree how recording streams are protected.** An issue in matter-js/matterjs-server with the gap and the three asks of "What the Matter Server must gain", settled with its maintainers: which asks they take, how a client holds and releases a stream, and how long a hold lasts. The TLS clusters need no new commands.
6. **[matter] Matter Server: protected recording streams.** Build there what step 5 agreed: streams in use by a push transport are never freed, a client can hold a stream before its transport exists, and narrowing is avoided. With tests. Push AV needs no new commands.
7. **[server] Matter Server client in Camera Assistant.** WebSocket connection, schema check, node list, camera endpoints and their clusters, events. Works against a recorded set of Matter Server messages in tests.
8. **[server] Set up and tear down a camera.** The setup order of component 5, stored state, compare and repair on start, on reconnect, after an evicted stream and when segments stay away, teardown. State and errors per camera for the health view.
9. **[server] Recording modes and triggers.** The mapping table of component 6. A clip on request through `ManuallyTriggerTransport`. Defaults from the spike.
10. **[server] Follow the camera's events.** Zone, Push AV and doorbell events into the event logic and the index.
11. **[server] End-to-end test with the SDK's Linux camera.** Build the SDK camera app in a container, set it up through a Matter Server, and check that a clip lands in the index. Also check that recording comes back after a camera restart and after a live view that frees its stream. The setup and the upload work by hand with this camera, a Matter Server and the SDK's reference ingest server ([results](../research/matter-push-av-spike.md)). Run it in CI if the build time allows, otherwise on demand.
12. **[server] WebRTC fallback for cameras without Push AV (MVP).** Hold a recording session through `camera_start_stream`, into the ring and the recorder. From rocko: the WebRTC source, which makes the offer, puts the camera's frames into the ring and records from them. This step relays its signalling through the Matter Server (decision 9, component 8), checks that host candidates are enough on a home network, and tests it on real Matter cameras.
13. **[documentation] Docs: recording a Matter camera.** What a household needs, which cameras were tested and what works on each, what to do when a camera has no Push AV.

## Order

- Step 1 comes first and decides details of steps 2, 3, 8 and 9. Steps 2 and 3 can start in parallel with it on the parts the spike does not touch.
- Step 3 needs step 2. Step 4 needs step 3 and the recorder's index.
- Steps 5 and 6 run in the Matter Server's repository. Step 5 can start at once, and step 6 needs it. No other step waits for them: step 8 uses `device_command`. Until step 6 is there, a live view can interrupt a recording.
- Step 7 can start at once. Steps 8, 9 and 10 need step 7.
- Step 11 needs steps 3, 4, 7, 8 and 9.
- Step 12 builds the receiving WebRTC peer from rocko's WebRTC source, on the library chosen in step 1 of the live view plan, and needs the ring and step 7. It belongs to the MVP.
- Step 13 comes last and is updated with every camera tested.

## Open questions

1. **IP address or DNS name as upload host.** The host is a free field of 4 to 253 bytes, and libcurl checks the server certificate's names against it. The SDK camera accepts an IP address, with a server certificate that has it as common name; an IP entry in the subject alternative names is not tried. Whether cameras on sale accept an IP address, and whether the specification requires a DNS name, is not verified. Options: an IP address with an IP entry in the certificate; a local DNS name (mDNS `.local`) that every camera can resolve; both in the certificate. The spike decides.
2. **Clock on cameras.** The setup sets the time itself (component 5). Still open is how a camera keeps it afterwards (NTP, its own clock, Matter time sync), whether it loses it in a restart, and what a camera with a wrong clock does with a running upload. Options: setting the time in the setup is enough; Camera Assistant sets it again after every camera restart and at intervals; the user switches on the Matter Server's time sync. The spike decides.
3. **How complete vendors' Push AV support is.** Push AV is optional, and only uploads to one cloud are documented. Which shipping cameras support it to another endpoint, and with which triggers, is not verified. The answer decides how soon the WebRTC fallback is needed.
4. **The Matter Server interface.** Settled: see decision 10.
5. **Where the Matter Server address comes from** without Home Assistant handing it over. Options: a setting; discovery of the Matter Server app through the Supervisor; mDNS.
6. **Content encryption.** No field for per-segment encryption was found in the data model. Whether the specification requires it is not verified.
7. **Battery cameras.** Continuous recording is not realistic on a battery camera. Does the app offer only "on events" for them, and how does it know a camera runs on a battery?
8. **Certificate lifetimes.** How long are client and server certificates valid, and how does the app renew a camera's client certificate without a gap in recording?
9. **Several Camera Assistant installations, or another recorder on the same camera.** Push AV transports are per fabric. Two recorders on one fabric would both need streams from the camera. Out of scope for the preview, but the setup should detect a transport it did not create.
10. **Pre-roll limits.** The data model has no fixed maximum for `MaxPreRollLen`. A value that conflicts with the key-frame interval is refused, and the camera's buffer size is `MaxContentBufferSize`. How to turn these into the clamp for the per-camera setting is not clear from the research; the spike measures what cameras accept.
11. **A camera that cannot keep a recording and a live view at the same time.** A camera with one encoder has one stream to share. Options: the recording wins, and a live view that does not fit is refused; the live view wins, and the recording has a gap until the repair can get a stream again; the recorder allocates a wide size range, so both share one stream and the recording loses resolution while someone watches. The first option also needs Home Assistant's live view to ask with `allow_eviction: false`, or the protection in the Matter Server. What decides: how many encoders cameras on sale have, what the Matter Server's maintainers take, and what a household expects.
12. **Repair after a camera restart without continuous recording.** With a motion or command trigger no segments are expected, so a transport that no longer uploads is not noticed until a clip is missing. Options: always create the transport again after a camera restart; do it only for cameras known to need it; wait for a `PushTransportBegin` without uploads and lose that clip. The spike decides, by showing whether cameras on sale resume uploads.

## Later, and what this must not block

- **Matter live view through Camera Assistant** (after the MVP). One WebRTC session from the camera, passed on to every viewer. The Matter Server client and the WebRTC peer of this epic are the base.
- **Near-live from a continuous upload.** A few seconds behind, from the ring.
- **The AV Analysis Node role** once Matter 1.7 is final: Camera Assistant reports its detections as standard Matter events. That makes the app a Matter node of its own, not only a client of the Matter Server. The event model of this epic follows Matter's labels and zones so it fits.
- **The camera's own analysis as a detection source,** when cameras report person, pet or vehicle (provisional in 1.6, on cameras from 1.7 at the earliest).
- **Detected context as a trigger** (`AmbientContext`, 1.7 draft).
- **Hand-over from Home Assistant** (MVP). In the preview a Matter camera is picked in the app's own interface; later Home Assistant hands it over with the other cameras. The registry entry above stays the same.
