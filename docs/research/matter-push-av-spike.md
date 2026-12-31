# Spike: Push AV from a camera to a local endpoint

The results of step 1 of the [Matter cameras plan](../plans/matter-cameras.md).

| Part | State |
|---|---|
| The Matter SDK's Linux camera app, set up through the Matter Server | Done, on this page |
| Cameras on sale | Not done |

Everything on this page was seen with the camera app of the Matter SDK. A camera on sale can behave differently. The last section lists what only a real camera can answer.

## What ran

- The Matter Server 1.6.2, unchanged: `ghcr.io/matter-js/matterjs-server:1.6.2`, schema 15.
- The camera app `chip-camera-app` in two builds: the one in `connectedhomeip/chip-cert-bins:e91ea83caae4adb1871aa4bbe93c4be2dd9e1abf`, and the program of the newer tag `267e7397b18760ec305e6453cec64a3c65c179a0`. Both gave the same results, except where a row says otherwise. The app has one video encoder.
- The SDK's reference ingest server (`push_av_server`) as the upload endpoint.
- All in containers on one internal network (linux/arm64). A script sent the commands over the Matter Server's WebSocket and read the answers and events.

The live views used a hand-written offer, so no live video flowed.

## The setup that worked

Every command went through the Matter Server's `device_command`, and went to the camera over Matter over TCP.

| # | Command | Endpoint | Cluster |
|---|---|---|---|
| 1 | `SetUTCTime` | 0 | Time Synchronization (0x0038) |
| 2 | `ProvisionRootCertificate` | 0 | TLS Certificate Management (0x0801) |
| 3 | `ClientCSR`, and the result signed by the controller | 0 | TLS Certificate Management (0x0801) |
| 4 | `ProvisionClientCertificate` | 0 | TLS Certificate Management (0x0801) |
| 5 | `ProvisionEndpoint` | 0 | TLS Client Management (0x0802) |
| 6 | `VideoStreamAllocate` | 1 | Camera AV Stream Management (0x0551) |
| 7 | `AudioStreamAllocate` | 1 | Camera AV Stream Management (0x0551) |
| 8 | `AllocatePushTransport` | 1 | Push AV Stream Transport (0x0555) |
| 9 | `SetTransportStatus`, active | 1 | Push AV Stream Transport (0x0555) |

- Certificates, the nonce and the host name go in as base64. A new id is asked for with `null`.
- The camera's answers come back decoded, by field name. So do the events `PushTransportBegin` and `PushTransportEnd`, in `node_event`.
- A new transport is inactive. It uploads nothing and refuses a manual trigger until step 9.
- After step 9 the endpoint received the index, the init files and a segment every 4 seconds.

Teardown worked in this order: the transport, the TLS endpoint, the client certificate, the root certificate, the streams. The camera refuses to remove a certificate that is still in use (`InvalidInState`, 203).

## The questions of step 1

| Question | Result with the SDK camera app |
|---|---|
| Is Push AV there | Yes, with both TLS clusters. |
| An IP address as host | Accepted. The server certificate had the address as its common name. An IP entry in the subject alternative names is not tried, and neither is a DNS name. |
| Is the host name checked against the certificate | Yes. The camera refuses a server certificate with another name. |
| Matter over TCP | Yes. All setup commands went over TCP. |
| The clock | The app uses its system clock. The setup works on an app with no Matter time set. `SetUTCTime` is refused while the app has a time, and accepted when it starts without one; it keeps reporting its system time. A root certificate that is expired or not yet valid is refused with `DynamicConstraintError` (207). |
| Triggers, segment durations, pre-roll | A continuous and a command trigger work, with segments of 4 seconds. A motion trigger and a pre-roll are not tried. |
| A command transport next to a continuous one | Works, on the same streams. |
| Events and uploads | `PushTransportBegin` arrives for each trigger. With a command trigger the uploads go to `session_1`, `PushTransportBegin` carries session number 1 and the matching `PushTransportEnd` carries 2. |
| Session numbers | They count per transport. Every new transport starts at `session_1`, so each transport had a URL of its own. After a restart a new transport got the connection id of the one just removed. |
| A reference for a stream that a push transport uses | No. `ReferenceCount` stays 0 while the transport is active. |
| Uploads after a restart | They do not resume. See "A camera restart". |
| Encoders, and a live view next to a recording | One encoder. See "A live view next to a recording". |

## A live view next to a recording

The recording used one video stream of 1920x1080, allocated with `device_command`. A live view was then asked for through the Matter Server's `camera_start_stream`.

| Situation | What happened |
|---|---|
| Default options, the stream allocated but no transport yet | The Matter Server frees the recording stream. `AllocatePushTransport` then fails with `InvalidCommand` (133). |
| Default options, while the transport uploads | The Matter Server frees the recording stream and sends `camera_stream_evicted`. Uploads stop without an error: 7 files, and still 7 nine seconds later. The transport still reads as active and still names the stream. |
| `allow_eviction: false`, while the transport uploads | The live view is refused with error 103, "Camera has no capacity for this stream". Uploads go on: 9 files, and 13 nine seconds later. |
| A recording stream with a size range of 640x480 to 1920x1080 | The live view shares the stream. Its largest size drops to 1280x720. Uploads go on: 7 files, and 11 nine seconds later. |

The Matter Server's log gives its reason for the first two rows: the stream "has no listeners and the camera has no capacity left, but this server did not allocate it".

`camera_stream_evicted` only reaches a connection that has sent a `camera_*` command before.

## A camera restart

- The certificates, the TLS endpoint, the streams and the transport survive a restart of the app. The transport reads as active.
- Uploads do not resume.
- Switching the transport off and on makes the app try again, but it connects without its client certificate, and nothing arrives.
- Removing the transport, creating a new one on the same streams and switching it on brings the uploads back. This is tried with the newer build only.
- A live view after the restart frees the recording stream, as in the table above.

## Not found out

Needs a camera on sale:

- whether it reports a reference for a stream that a push transport uses;
- whether it resumes uploads after a restart;
- what a live view does to a recording on a camera with more than one encoder;
- how a camera with a wrong clock behaves;
- the other questions of step 1, per camera.

Not tried with the SDK camera app:

- a motion trigger, a pre-roll and HLS;
- a live view with a real client and video;
- two controllers on one camera;
- the Matter Server's time sync option;
- a DNS name as host.
