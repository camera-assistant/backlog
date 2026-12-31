# Server foundation: a server that keeps every camera running and answers one API

This is the technical companion of the epic "Server foundation" on the project board. It is
written so a developer or a coding agent can pick up a step and start. The server lives in
`camera-assistant/camera-assistant` and is written in Rust.

Related plans, which build on this one:

- [RTSP ingest and the ring](rtsp-ingest-and-ring.md) (ingest, ring)
- [Recorder and playback](recorder-and-playback.md) (recorder, index, playback)
- [Storage locations](storage-locations.md) (storage manager)

## Problem

Camera Assistant has to run for months without attention, on small boxes such as a Home
Assistant Green or a Raspberry Pi. It has to keep recording while Home Assistant restarts,
while a camera drops off the network, and while one part of the server has a problem.

Every other part of the server needs the same base:

- a way to start, watch and restart work per camera, so one bad camera never stops the others;
- one place that knows which cameras exist, how to reach them and what to record;
- configuration and state on disk that survive a restart and an update;
- one API that Home Assistant, the web interface and other clients all use, with a version
  so clients and server can tell whether they fit together;
- authentication, health reporting and logs that help a user or a developer find a problem.

Part of this base comes with the code the server is built on (see "In rocko" below). This plan
fits that part to Camera Assistant and builds the rest, before the other parts land on top of it.

## What exists

**In Home Assistant.** Home Assistant already talks to several dedicated servers in the same
way: the Matter Server, Z-Wave JS and Music Assistant. Each one is a separate process with its
own registry and a WebSocket API with JSON messages and a schema version that is checked on
connect. A thin Python client library on PyPI wraps the API, and the integration installs and
starts the app through the Home Assistant Supervisor. Camera Assistant follows the same pattern.

- Z-Wave JS Server: [zwave-js/zwave-js-server](https://github.com/zwave-js/zwave-js-server),
  client [home-assistant-libs/zwave-js-server-python](https://github.com/home-assistant-libs/zwave-js-server-python).
- Matter Server: [matter-js/matterjs-server](https://github.com/matter-js/matterjs-server).
- Music Assistant: [music-assistant/server](https://github.com/music-assistant/server), client
  [music-assistant/client](https://github.com/music-assistant/client).

Home Assistant apps can declare a `watchdog` address that the Home Assistant Supervisor polls, can exclude
folders from backups with `backup_exclude`, and can be shown as a panel through ingress. All
three are used below.

**In rocko.** The server is built on [rocko](https://github.com/edenhaus/rocko), a media daemon
for Home Assistant, written in Rust and licensed under MIT or Apache 2.0. It brings a large part
of the base that this plan needs:

- A **process supervisor** that starts one worker process per camera connection. It starts a
  crashed worker again after 0.5 s, doubling up to 60 s. A worker sends its counters every second,
  and the process supervisor ends a worker that sends nothing for 10 s.
- A **sandbox** around each worker (seccomp and Landlock). A worker cannot open or write files and
  cannot start processes, and its memory is capped.
- A typed **control API**: JSON messages over a WebSocket and HTTP routes for media bytes, on a
  Unix socket in a private folder. It checks the user id of the peer, and it can also listen on
  TCP with mutual TLS. The message types are Rust types. A JSON Schema bundle is generated from
  them with `schemars`, a check fails when the committed bundle is stale, and a Python client is
  generated from the bundle.
- Structured logs through `tracing`, with secret types that redact themselves, and numbers per
  process (memory, tasks) and per stream.
- No configuration of its own: streams live in memory, and the client of the control API hands
  them over.

Its nightly load test runs four cameras (1080p, 3.7 Mbit/s) with sixteen viewers on an x86-64
machine. It measures about 15 MiB of memory per worker and 7 MiB for the process supervisor.
There is no published measurement on a Home Assistant Green or a Raspberry Pi.

**In Cairn.** [Cairn](https://github.com/bbangert/cairn-nvr) has an HTTP API for Home
Assistant (`docs/ha-api.md` in its repository): a camera inventory that never returns the
stream address, a list of events with filters and paging, media served with HTTP range
requests, and a stream of server-sent events (event started, updated and ended; clip and
snapshot ready; camera status; disk alert). It also keeps a health check that tells a stalled
pipeline from a busy one. These are useful as prior art for the API shape and for health.

**In other projects.** [Moonfire NVR](https://github.com/scottlamb/moonfire-nvr) (Rust) has its
own sessions with CSRF protection and a JSON API; its README states that the API is not stable
before version 1.0. [Frigate](https://github.com/blakeblackshear/frigate) has users with roles
and a separate internal port without authentication.

## Concept

### Parts of the server

The server is a small group of processes (see the next section). These names are used in every
plan:

| Part | What it does | Plan |
|---|---|---|
| **Ingest** | Takes video into the server: RTSP client, HTTPS endpoint for Matter Push AV uploads, and later a WebRTC peer | RTSP ingest and the ring; the Matter plan for Push AV |
| **Ring** | Per camera stream, the last seconds of video and audio in memory as compressed frames | RTSP ingest and the ring |
| **Recorder** | Turns frames into fMP4 fragments, writes segment files, keeps the event list and the index | Recorder and playback |
| **Storage manager** | Locations, checks, background copies | Storage locations |
| **Live and playback** | HLS and MP4 for recordings now; WebRTC live view later | Recorder and playback (recordings) |
| **Event logic** | Turns triggers into events | Recorder and playback (the small Preview part) |
| **Detection modules** | Separate processes, compressed substream in, detections out | Later plans |
| **API** | WebSocket and HTTP, versioned schema | This plan |
| **Camera registry** | Cameras, stream sources, credentials, recording mode | This plan |
| **Main process** | The container's first process. Starts, watches and restarts the process supervisor and the core services | This plan |
| **Process supervisor** | Starts, watches and restarts the camera workers; owns the shared WebRTC ports; answers the control API and hands each consumer the pipe it reads | This plan |
| **Camera worker** | One process per camera: holds all connections of that camera, their rings and the live sessions of their viewers | This plan; RTSP ingest and the ring |
| **Core services** | One process for the camera registry, the recorder's files and index, the storage manager, the event logic, playback, the API and the web interface. Starts, watches and restarts the detection modules and helper processes | This plan and the plans of those parts |

The process supervisor is part of the server. "Supervisor" alone, in every plan, means the Home
Assistant Supervisor.

### Process model and supervision

- The server is a small group of processes. Each one except the main process runs its own async
  runtime (Tokio).
- The **main process** is the first process of the container. It is small on purpose: it starts
  the process supervisor and the core services, watches both and starts either again. It opens no
  network port, takes no data from outside the server and has no async runtime.
- The **process supervisor** starts and watches one **camera worker** per camera. It owns the
  shared network ports for WebRTC live view and passes each worker its sockets. It answers the
  control API on a Unix socket and hands pipes over. It never reads video.
- A **camera worker** holds all connections of one camera: the main stream, the substream, the
  talk-back channel and, for a Matter camera, its WebRTC session. It owns everything that touches
  the bytes of that camera: the ingest sessions, the rings, the live sessions of its viewers, and
  the muxer that turns frames into fragments for the recorder. One process stamps both streams of
  a camera, so the ingest plan can put them on one timeline. The worker runs in a sandbox (see
  "The sandbox"): it cannot open or write files and cannot start processes, and its memory is
  capped.
- The **core services** run in one process of their own: the camera registry, the recorder's
  files and index, the storage manager, the event logic, playback, the API and the web interface.
  They are the client of the process supervisor's control API on a Unix socket (see "The API").
  They hand it the streams at start and on every change, and ask it for recordings and live
  outputs. The process that holds every camera connection runs no SQLite, no storage and no
  browser traffic.
- **Why this tree.** A process inherits the Landlock rules and the seccomp filter of the process
  that starts it, and can only narrow them. So the process supervisor keeps its own sandbox, and
  every process that needs storage locations, device files or vendor libraries is started
  outside it: the core services by the main process, the detection modules by the core services.
- **Media takes the shortest path.** A worker writes a recording or a live output into a pipe.
  The other end of the pipe goes to the process that consumes it: the recorder, the feed of a
  detection module, or the player's fallback stream, all in the core services. The process
  supervisor hands the pipe over; it does not copy media. Live view has two exceptions. The
  shared WebRTC ports have one reader, the process supervisor's receive thread, which passes
  each datagram that a viewer sends to the worker of its session: RTCP reports, connectivity
  checks and talk-back audio. And a viewer that is reached through a TURN relay over TCP or TLS
  gets its packets through the process supervisor, which owns that connection, because a worker
  may open TCP connections only to the ports of its camera's streams. All other video to viewers leaves the worker
  directly, and a WebRTC camera sends its media to sockets of the worker's own.
- When a camera is changed or removed in the registry, its worker is stopped and started again
  with the new settings. Nothing else in the server holds a camera's connections.
- **Watching and restart.** Every process is watched by the process that started it. The
  process sends a sign of life every second. Its parent ends it after 10 s of silence,
  and starts it again after an exit, a crash or that end, with a backoff that doubles from 0.5 s
  to 60 s. The backoff values are a constant in code, not a setting. A panic ends the process it
  happens in, and every restart is logged and reported to health.
  - Workers send their counters to the process supervisor.
  - The process supervisor and the core services each send their sign of life to the main
    process on a pipe they get at start. They send it from inside their async runtime, so a
    blocked runtime goes silent and the main process ends that process.
  - Detection modules send `health` to the core services. The detection plan sets their
    deadlines and their back-off, which grows more steeply for a module that keeps failing.
- **Watchdogs inside a process.** Inside a worker, the stream watchdog ends a connection that
  delivers nothing for longer than its limit, and the worker connects again. Ingest uses this for
  streams that stall without an error (see the ingest plan for the limits).
- **The container.** When the main process exits, the container exits, and its restart policy
  starts the server again. A restart policy reacts to the exit of the container's first process;
  it does not look at `/health`. On Home Assistant OS the app watchdog polls `/health` as well.
- **What a crash costs.** A crash of the core services leaves the camera connections and their
  rings standing. The recordings they were reading end, and once the main process has started
  them again, the recorder starts the recordings again from what the rings hold. A crash of the
  process supervisor ends its workers with it. The main process starts it again; the core
  services stay up, connect to the control API again and hand it the streams again. Health says
  so meanwhile.
- **Demand.** A connection inside a worker is opened only while a consumer needs that stream. The
  worker itself runs while any stream of its camera has a consumer, and ends when the last one
  leaves. In the Preview the recorder is the only consumer, so a camera with recording off has no
  worker and holds no connection to the camera at all. This keeps scarce camera connections free.
  When the core services end or lose the control connection, the process supervisor keeps every
  worker, connection and ring as it is. When the core services are back, they state again what
  they need, and what nobody asked for by then is closed.
- **Helper processes.** Later parts run as separate processes: detection modules, and perhaps
  a thumbnail helper (see the recorder plan). The core services start them, watch them and
  restart them, because they are the ones that speak to a module and know when it is wedged: a
  helper with the rule above, a detection module with the deadlines and the back-off of the
  detection plan. Modules and helpers end with the core services, as workers end with the
  process supervisor, so a restart of the core services never leaves a second copy running. A crash in a helper costs that helper's work, never a recording.
- **Memory.** Every process of the server turns transparent huge pages off for itself
  (`prctl` with `PR_SET_THP_DISABLE`) where the kernel allows it. A worker does this before its
  sandbox is applied, because its seccomp filter then allows `prctl` only for thread names. The
  host's huge-page setting is not the server's to change, and with the host set to `always`,
  huge pages held 540 MB of a two-camera process in Cairn ([memory](../lessons/memory.md)).
- **Shutdown.** On a stop signal the main process stops the core services first. They stop
  accepting API calls, end every recording so that open segment files are closed cleanly, and
  stop the detection modules. Then the main process stops the process supervisor, which stops
  the workers, and exits. A hard kill is safe as well: the recorder recovers open files at the
  next start.

### The sandbox

Every worker gets each layer that the running kernel and container allow. rocko's code has
these layers for a worker:

| Layer | What it does | Needs from the kernel |
|---|---|---|
| No new privileges | The worker and anything it runs cannot gain privileges. | `prctl` with `PR_SET_NO_NEW_PRIVS` |
| Resource limits | A cap on address space, at most 256 open files, no file that can grow, a lower scheduling priority that the worker cannot raise again, no core dump. The worker is not dumpable and ends with its parent. | `setrlimit`, `setpriority`, `prctl` |
| Landlock file rules | The worker can open no file. | Landlock ABI 1 (Linux 5.13) |
| Landlock network rules | The worker can open TCP connections only to its camera's ports and can bind none. | Landlock ABI 4 (Linux 6.7) |
| seccomp filter | An allowlist of system calls: no `execve`, no other process's memory, sockets limited to TCP and UDP, and on the shared WebRTC socket only sending. | seccomp filters |

The process supervisor runs in its own sandbox, as in rocko's code: it can read
`/etc/resolv.conf`, `/etc/hosts` and `/proc`, write `/dev/null` and its state folder, execute
only its own binary, bind no TCP port after start, and open TCP connections to any address,
because TURN servers arrive with each session. Its workers inherit these rules and narrow them.
The main process, the core services and the detection modules run outside this sandbox, for the
reason in "Why this tree".

A layer that the kernel or the container does not offer is left out, and the process runs with
the others. The server always starts. The process supervisor and each worker log their active
layers at start, and health shows them (see "Health reporting"). A layer that such a process
should have and lacks is a `warning` item with the reason. There is no setting for this.

### What fails, and what recovers it

| Failure | What is lost | What recovers it |
|---|---|---|
| A camera drops off the network | Footage during the outage | Ingest reconnects with a growing back-off (ingest plan). |
| A stream stalls without an error | Footage until the stall is noticed | The watchdog sees no progress; ingest tears the session down and reconnects (ingest plan). |
| A camera worker crashes or hangs | That camera's streams for a moment, with what its rings held | The process supervisor starts it again after a back-off; it ends a worker that sends nothing for 10 s. Other cameras are untouched. |
| A detection module crashes | Detections | The core services restart it with a back-off. Recording and the camera's own events carry on (detection plan). |
| A detection module hangs | Detections | Its health reports a hung call or stops arriving, and the core services kill and restart it (detection plan). |
| The process supervisor crashes or hangs | Footage of every camera until it is back, and what the rings held | The main process ends it after 10 s without a sign of life and starts it again with a back-off. Its workers end with it. The core services stay up, connect to the control API again and hand it the streams again; health says so meanwhile. |
| The core services crash or hang | The API and the web interface until they are back. Running recordings end, and footage is lost for the part of the restart that the rings do not hold. | The main process ends them after 10 s without a sign of life and starts them again with a back-off. The process supervisor keeps every worker, connection and ring, and the recorder starts again from what the rings hold. |

| A disk fills up | The oldest unprotected footage. New footage on that location, when nothing more can be deleted. | Emergency cleanup deletes the oldest unprotected footage. When only protected or open files are left, the recorder stops writing to that location and the rule for an unavailable primary applies. From the MVP, Home Assistant shows a repair (recorder plan, storage plan). |
| A copy location goes offline | Nothing, unless retention on the primary deletes a file before it is copied. That copy is then missed. | Its copy queue waits until it is back. Health reports a missed copy (storage plan). |
| Home Assistant restarts | Running recordings: nothing. Triggers that Home Assistant would have sent in that time, and the event clips they would have started. | The server does not depend on Home Assistant and keeps recording. The integration reconnects when Home Assistant is back. |
| The main process crashes, or the container is killed | Footage until the restart | The container exits, and its restart policy or the app watchdog starts the server again. The recorder recovers open files, and the index is rebuilt from the files if it is lost (recorder plan). |

### Camera registry

The registry is the list of cameras. It is part of the configuration (below) and is changed
only through the API.

A camera record:

| Field | Meaning |
|---|---|
| `id` | Stable id, created by the server. Used in paths on disk, so it never changes. |
| `name` | Shown to people. Can change at any time. |
| `owner` | `home_assistant` or `local`. A camera has one owner. A camera handed over by Home Assistant is changed by Home Assistant; a camera added in the app's own interface is changed there. |
| `source` | `rtsp` or `matter`. |
| `streams` | For `rtsp`: a `main` stream and an optional `sub` stream, each with its address. For `matter`: the node id on the Matter fabric (the Matter plan fills in the rest). |
| `credentials` | User name and password for the camera, stored apart from the address (see secrets). |
| `recording.mode` | `off`, `events` or `continuous`. |
| `recording.streams` | Which streams are recorded: `main`, or `main` and `sub`. |
| `recording.pre_roll` | Seconds before an event to keep, within a maximum the ring sets (ingest plan). A Matter camera gets it as the pre-roll of its push transport. |
| `enabled` | False stops the camera's worker without removing the camera. |
| `external_ids` | Ids that other systems use for this camera, such as the Home Assistant device or entity id. Opaque to the server. |

Rules:

- A stream address never contains the password in the stored record. The registry strips
  credentials from an address on input and stores them in `credentials`.
- The API never returns a password or an address with a password in it, also not in errors or
  logs.
- The API returns a stream address without its path and query, because a camera can carry a
  secret there too. A record says whether credentials are saved (`authenticated`), never what
  they are.
- `cameras/update` names only the fields it changes, and that is its only shape. What it leaves
  out stays as saved, the hidden part of an address and the credentials included. So a client
  can rename a camera without knowing either, and two clients that each change another field
  do not write over each other.
- Saved credentials only go where they went before. When a camera has saved credentials, a
  change that gives an address another scheme, host or port than the saved addresses have names
  the credentials again, or it is refused.
- A refused camera names the rule it breaks, as a fixed string in the schema and without the
  address, and the field when the rule is about one field, so a client can show its own text in
  the right place. A rule about several fields or about all cameras together names no field:
  the number of streams, an address that another camera uses, an address that is too long with
  its credentials.
- A camera with `owner: home_assistant` refuses changes from other clients, except for the
  settings that the app's own interface manages in the Preview (recording mode, streams and
  pre-roll).
  The exact split is an open question.
- Each change emits an event (`camera_added`, `camera_updated`, `camera_removed`).

The ingest plan adds the probe that tests a stream address. The Matter plan adds what a
Matter camera needs.

### Configuration and state on disk

The server has one **data folder**. On Home Assistant OS this is the app's `/data`; in a plain
container it is a volume; in development it is a folder given on the command line.

| File | What it holds | Can it be rebuilt? |
|---|---|---|
| `config.json` | Cameras, storage locations and their rules, users, settings. Has a `schema_version`. | No. This is the source of truth. |
| `secrets.json` | Camera passwords, API token hashes, the key that signs media links. File mode 0600. | No. |
| `index.db` | The SQLite index of recordings and events (recorder plan). | Yes, from the files on the storage locations. |
| `logs/` | Optional log files (see logging). | Not needed. |
| `cache/<module>/` | One writable folder per detection module, which the core services create, for files that a runtime can rebuild, such as a compiled context (detection plan). | Yes. Its loss costs only start-up time. |

Rules:

- Every write of `config.json` and `secrets.json` goes to a temporary file in the same folder,
  is flushed, and is then renamed over the old file. A crash never leaves half a file.
- At start the server reads `schema_version` and runs migrations in order. A config from a newer
  server is refused with a clear log line; the server does not start on a config it does not
  understand.
- The index is kept apart from the config on purpose: it can be deleted and rebuilt, the config
  cannot. On Home Assistant OS, `index.db` is excluded from backups with `backup_exclude`; a
  restore rebuilds it.
- The index is always in the data folder, on local storage. SQLite should not run over a
  network file system, because file locking there is not reliable
  ([SQLite: use over a network](https://www.sqlite.org/useovernet.html)).
- The process supervisor and the workers keep no configuration. The registry is the source of
  truth: it hands the streams to the process supervisor at start and on every change.

### The API

One API serves Home Assistant, the web interface and any other client. It follows the
pattern of the Matter Server, Z-Wave JS and Music Assistant.

**WebSocket** at `/ws`, JSON text frames, for commands and events.

- On connect the server sends a **server info** message before anything else:

  ```json
  {"server_id": "…", "server_version": "0.1.0", "schema_version": 1, "min_supported_schema_version": 1}
  ```

- The client then authenticates (see authentication) and sends commands:

  ```json
  {"message_id": "7", "command": "cameras/list", "args": {}}
  ```

- The server answers each command once:

  ```json
  {"message_id": "7", "result": […]}
  {"message_id": "7", "error_code": "not_found", "details": "No camera with id …"}
  ```

- Events are pushed after a client subscribes with `subscribe_events`:

  ```json
  {"event": "camera_updated", "data": {…}}
  ```

- Commands are named `<area>/<verb>`. Error codes are a fixed list of strings in the schema.
- `schema_version` is a whole number. It goes up when a command, a field or an event changes in
  a way an older client could not handle. Adding an optional field does not raise it. A client
  that needs a newer schema than the server offers tells the user to update the server; the
  Home Assistant integration raises a repair for that, as it does for the other servers.

**HTTP** on the same port, for things that are bytes rather than messages:

- media for playback (HLS playlists, segments, MP4, thumbnails; recorder plan);
- `/health` for the Home Assistant app watchdog (see health);
- the web interface's static files.

The Push AV upload endpoint for Matter cameras is a separate HTTPS listener with mutual TLS. It
is owned by the Matter plan, not by this API.

**The control API.** The process supervisor answers rocko's control API on a Unix socket in a
private folder: streams, live sessions, recordings, signalling for cameras that speak WebRTC, and
metrics. The core services are its only client. It is internal to the server: it keeps rocko's
message shape (`id` and `type`) and changes together with the server. It listens on that socket
only, never on TCP, and a browser cannot reach it. For a recording or a live output it hands the
read end of the worker's pipe to the core services (`SCM_RIGHTS`) and does not serve the bytes
itself. For the uploads of a Matter camera it makes a pipe in the other direction: the worker gets
the read end and the core services the write end (Matter plan).

**Schema as code.** The message types are Rust types with serde. A JSON Schema bundle is exported
from them with `schemars`, for the API above as rocko does for its control API, so the Python
client and the frontend do not copy types by hand. TypeScript types for the frontend come from the bundle or from `ts-rs`
(step 5 chooses). The export runs in CI and fails when the committed schema is out of date.

**Who owns which commands.** This plan builds the framework and these commands:

| Area | Commands | Events |
|---|---|---|
| server | `server/info`, `subscribe_events` | |
| auth | `auth/login`, `auth/token_create`, `auth/token_revoke`, `auth/tokens_list` | |
| cameras | `cameras/list`, `cameras/get`, `cameras/add`, `cameras/update`, `cameras/remove` | `camera_added`, `camera_updated`, `camera_removed` |
| health | `health/get` | `health_changed` |
| logs | `logs/get` | |

The ingest plan adds `cameras/probe` and stream status. The recorder plan adds events,
recordings, playback and `record_clip`. The storage plan adds locations. Each plan defines its
own commands with the same framework and the same rules.

### Authentication

The API and the web interface always require authentication. The server never needs, and
never stores, credentials for Home Assistant.

- **Users.** The server has its own users with a password (hashed with Argon2 or a similar
  password hash; to confirm in step 6). The first user is created on first start in the web
  interface.
- **Tokens.** A user can create long-lived API tokens. The Home Assistant integration uses one.
  The server stores only a hash of each token.
- **Sign-in attempts.** Attempts with a password are limited per address and in total. An
  attempt over the limit is refused with an error code of its own and the seconds to wait, so a
  client can tell it from a wrong password. Over the limit in total the seconds are the
  earliest moment, not a promise, because other addresses use the same room.
- **Ingress.** On Home Assistant OS the web interface is shown as a panel through Supervisor
  ingress. Requests that come from the Supervisor's ingress proxy carry the Home Assistant
  user; the server trusts them only from the ingress source address, and maps them to an
  administrator for the Preview.
- **Media links.** A video player cannot always send a header. Playback links therefore carry
  a short-lived signature (HMAC over the path and an expiry time, with the key in
  `secrets.json`). The recorder plan says which paths use it.
- The WebSocket accepts the token in the first message after server info (`auth/login` with a
  token or a user and password). Nothing else is accepted before that.
- **The control socket.** The control API on the Unix socket accepts only a peer with an allowed
  user id, and its folder is private to the server. It is never published outside the container,
  and the control API has no other listener.

### Health reporting

Health answers "is everything working, and if not, what is wrong" for a person and for Home
Assistant.

- Each part reports health items with a `key`, a `state` (`ok`, `warning`, `error`), a short
  message for people and optional numbers. Examples: a camera stream that is reconnecting, a
  location that is almost full, a helper process that keeps crashing.
- The health service keeps the current items in memory, sends `health_changed` when one
  changes, and answers `health/get`.
- Per camera: connected or not, the last time a frame arrived, the measured bitrate, the number
  of restarts. Ingest and the recorder fill these in.
- Per location: available, writable, free space, copy queue. The storage plan fills these in.
- Server: version, uptime, and memory and CPU use of each process: the main process, the process
  supervisor, the core services, each worker and each detection module. Memory is the kernel's
  figure for the process (resident and proportional set size from `/proc/<pid>/smaps_rollup`), as
  rocko's process supervisor reads it for itself and its workers, never a runtime's own count. Cairn's runtime counted a fifth of
  what its process held ([memory](../lessons/memory.md)).
- The sandbox layers of the process supervisor and of each worker (see "The sandbox"). A layer
  that such a process should have and lacks is a `warning` item that names the layer and the
  reason.
- The same numbers, with the per-stream counters, are rocko's metrics for Prometheus. The
  process supervisor serves them on its control socket, where the core services read them. A
  person who wants them in Prometheus reads them from the API with an API token, as every other
  client does.
- `/health` over HTTP answers 200 while the server's own loop runs, for the Home Assistant app
  watchdog. It does not fail because a camera is down; that is a health item, not a reason to
  restart the whole server.

### Logging

- Structured logs through the `tracing` crate, written to standard output, where the Home
  Assistant Supervisor and Docker collect them.
- A log level setting (`info` by default) and a per-part override for debugging, changed at
  run time through the API.
- Every log line about a camera carries the camera id.
- A redaction layer removes passwords from stream addresses and other secrets before a line is
  written. This is tested.
- `logs/get` returns the last lines from a ring buffer in memory, so the web interface can show
  them and a user can attach them to an issue.

## Decisions

Settled by the project:

1. **Rust, with a process per camera.** A process supervisor starts one sandboxed worker process
   per camera, which holds all of that camera's connections; detection modules are separate
   processes as well. Reason: one language for the engine, and a crash, a hang or a hostile
   stream costs one camera, never the others. The code that reads a camera's stream has no access
   to files. A process per stream would double the fixed memory of a camera on a small box for
   no gain in isolation. The price is memory per worker: about 15 MiB in rocko's load test, where
   a worker held one connection.
2. **Each camera in its own worker, with a watchdog for stalled streams and for silent
   workers.** Reason: one camera that stalls or crashes must never stop recording on the others.
3. **Standalone engine.** The server never calls Home Assistant and holds no credentials for
   it. Cameras, modes and storage arrive through its API. Reason: Home Assistant is one client;
   the server keeps recording while Home Assistant restarts.
4. **WebSocket and HTTP with a versioned schema**, in the style of the Matter Server, Z-Wave JS
   and Music Assistant. Reason: the integration can follow a known pattern.
5. **Authentication is always on.** Reason: the server holds video of people's homes.
6. **A camera has one owner.** Reason: no duplicate cameras between Home Assistant and the app.
7. **The SQLite index can be rebuilt from the files.** Reason: losing the index must never mean
   losing recordings.

Proposed in this plan (to confirm in review):

8. **Config in a JSON file, index in SQLite, kept apart.** Reason: the config is small, must be
   backed up and must never be lost; the index is large and can be rebuilt.
9. **A camera with recording off holds no connection.** Reason: many cameras allow only one or
   two connections.
10. **The process supervisor restarts workers; `/health` stays up while one camera is down.**
    Reason: a restart of the whole server for one camera would stop the others.
11. **The server is built on rocko's code.** Its crates come into the workspace with their tests,
    fuzz targets and checks, under the Apache 2.0 option of rocko's licence. Reason: rocko has the
    process model, RTSP ingest, the ring and live view over WebRTC, tested against real browsers
    and fuzzed. Building them again would cost the project its first phases.
12. **A small main process starts the process supervisor and the core services; the core services
    start the detection modules.** The core services run in a process of their own and are the
    client of the control API on a Unix socket. Every process is watched by the process that
    started it. Reason: a panic ends a process, and the process that holds every
    camera connection must not also run SQLite, storage and browser traffic. A crash in the core
    services leaves the camera connections and their rings standing. A process inherits the
    Landlock rules and the seccomp filter of the process that starts it and can only narrow them,
    so the process supervisor keeps its own sandbox, and every process that needs storage, device
    files or vendor libraries is started outside it.
13. **Media takes the shortest path.** A consumer outside a worker reads the worker's pipe
    directly; the process supervisor hands the pipe over and copies no media. Live view has two
    exceptions: the process supervisor's receive thread passes viewers' inbound datagrams on the
    shared WebRTC ports to their workers, and it carries the packets of a viewer that is reached
    through a TURN relay over TCP or TLS. Reason: a copy through the process supervisor costs
    memory and CPU on a small box and puts media in the process that holds every camera
    connection. The shared ports are what browsers and the container need: one UDP port and one
    TCP port to publish, for every viewer.
14. **The sandbox uses every layer the kernel offers and never stops the server from starting.**
    A missing layer is reported in health and in the log at start. It is never a setting and never
    a silent downgrade. Reason: the server must start on every supported box, including boards
    whose kernel is older than the newest Landlock rules.
15. **Every process opts out of transparent huge pages, and health reports memory from the
    kernel's figures.** Reason: the host's huge-page setting can multiply what a process holds,
    and a runtime's own counter can miss most of it ([memory](../lessons/memory.md)).
16. **The public API keeps the message shape of "The API" above, built on the framework of rocko's
    control API.** The control API keeps its own shape (`id` and `type`), because it is internal.
    Reason: the public API is used by the Home Assistant integration and the web interface. Its
    shape is the one of the Matter Server and Music Assistant, whose clients Home Assistant
    developers already maintain, and `args` keeps a command's fields apart from the envelope. The
    shape is a serde attribute, so both APIs use the same types, schema export and client
    generator.
17. **The control API listens on its Unix socket only.** rocko's TCP listener with mutual TLS and
    its pairing code stay switched off, and its metrics stay. Reason: a second network surface and
    a second way to sign in would sit next to the API's own authentication, for a case (the core
    services on another machine) that the server does not have.

## Steps

1. **[server] Crates and process skeleton.** Bring rocko's crates into the workspace of the
   project setup plan, with their tests, fuzz targets and checks. They keep their split and get
   the `ca-` prefix (`ca-core`, `ca-codec`, `ca-rtsp`, `ca-mux`, `ca-webrtc`, `ca-supervisor`,
   `ca-worker`, `ca-ipc`, `ca-sandbox`, `ca-api` and the others). Add `ca-registry` and empty
   crates for the parts that later plans fill (`ca-recorder`, `ca-storage`). The allowed
   dependencies between crates are written down in one file and checked in CI. Two of its rules:
   the media crates never depend on `ca-api`; the server's crates depend on detection only
   through `ca-detect-contract`, so FFmpeg and inference runtimes are never linked into the
   server. Command line and environment variables for the data folder and the port. Start, and a
   graceful stop on SIGTERM and SIGINT.
2. **[server] Process supervisor and watchdogs.** From rocko: the process
   supervisor, the worker, the sandbox, restart with backoff, the end of a silent worker, and the stop order. This step
   changes or adds five things. First, a worker per camera: rocko's worker runs exactly one source
   connection. Here it runs every connection of one camera, opens each only while its stream has
   a consumer, and ends when no stream has one. When the core services end or lose the control
   connection, the process supervisor keeps every worker as it is until they state their needs
   again. Second, the main process, which is new: it starts the process supervisor and the core
   services, watches the sign of life each sends on its pipe, restarts them with the backoff, and
   stops them in order (the core services first). As the container's first process it also
   collects the exit of any process left without a parent, such as the workers of a process
   supervisor that ended. rocko's process supervisor sets no parent-death signal for itself, so
   it outlives whoever started it; here it ends with the main process, as a worker ends with it.
   Third, the pipes: rocko's process supervisor keeps the read end of a recording's or a live
   output's pipe and serves the bytes on its control socket, and it fills the LL-HLS window from a
   pipe itself. Here it hands the read end to the core services, and the LL-HLS window, where the
   live view plan uses one, lives in the core services. Fourth, the sandbox: rocko's `sandbox`
   setting (`require` by default, `on`, `off`) is removed, and the process supervisor and every
   worker run with each layer the kernel offers, as rocko's `on` does. A worker that cannot lower
   its scheduling priority starts and reports it, as for any other missing layer. Fifth, every
   process turns transparent huge pages off for itself, a worker before its seccomp filter. The
   step also gives the core services the same start, watch and restart rules for helper
   processes. It measures memory and CPU of a worker with a main stream and a substream, and of
   the core services, on a Home Assistant Green and a Raspberry Pi, with and without pre-roll. It
   reads the figures after hours of running, not minutes after start. Tests with workers that
   fail, crash and hang; with a crash, a hang and a blocked runtime in each of the process
   supervisor and the core services, including a crash of the core services while recordings
   run; with a kernel that lacks each sandbox layer; and with a recording whose bytes never pass
   through the process supervisor.
3. **[server] Data folder, config store and secrets.** `config.json` with schema version and
   migrations, `secrets.json` with mode 0600, atomic writes, refusal of a newer config.
4. **[server] Camera registry.** The camera record, validation, credentials split from the
   address, the owner rule, change events, and starting and stopping camera workers on change.
5. **[server] API framework.** WebSocket with server info, commands, results, errors and
   events; HTTP router on the same port; the commands of this plan for server, cameras and
   logs; schema export checked in CI. It builds on the framework of rocko's control API (typed
   commands, one result per command, a bounded queue per client, the schema bundle), with the
   message shape of decision 16. The core services reach the process supervisor as a client of
   the control API. From rocko: the control API's TCP listener with mutual TLS, switched on by
   `--control-listen`, `CA_CONTROL_LISTEN` or `control.listen` in its config file, and the pairing
   command. This step removes that option and the pairing command, so the control API listens on
   its Unix socket only (decision 17).
6. **[server] Authentication.** Users, password hashing, API tokens, ingress trust, signed media
   links, and the first-start flow.
7. **[server] Health reporting.** The health model and service, `health/get`,
   `health_changed`, process numbers, and `/health` for the app watchdog. From rocko: the memory
   of each process from the kernel's figures, the report of each process's sandbox layers, and
   the metrics. This step turns them into health items and serves the metrics through the API,
   behind its authentication.
8. **[server] Logging.** Structured logs and redaction of secrets come with rocko's code. This
   step adds levels at run time and `logs/get`.
9. **[documentation] API reference.** A page generated from the schema export, with an example
   session (connect, authenticate, list cameras, subscribe).
10. **[server] Camera changes and refusals for the web interface.** The saved-credentials flag on
    the camera record; a change that names only the fields it changes as the only shape of
    `cameras/update`, with the rule for saved credentials and another scheme, host or port; the
    rule, and the field where there is one, in the error of a refused camera; the error code and
    the waiting time of a sign-in over the limit. The schema and its tests.

## Order

Step 1 needs the workspace of the project setup plan. Steps 1 and 2 come first. Step 3 follows step 1. Step 4 needs steps 2 and 3. Step 5 needs
step 1 and can run next to steps 3 and 4; the camera commands land once step 4 is in. Step 6
needs step 5. Steps 7 and 8 need only step 1 and can start at any time. Step 9 needs step 5.
Step 10 needs steps 4 to 6.

The other plans can start their own work as soon as steps 1 and 2 are in: ingest and the
ring need the process supervisor; the recorder and the storage manager need the config store and
the API framework to expose their commands. The recorder's file writer runs in the core services
and reads the pipes that step 2 hands over.

## Open questions

1. **How does the Home Assistant integration get its API token?** Options: (a) the user creates
   a token in the app's interface and pastes it in the config flow; (b) the app hands a token to
   the integration through Home Assistant Supervisor's discovery when the integration installs it; (c) on Home
   Assistant OS, calls from the integration over the internal network are trusted. (b) gives
   the simplest setup; (c) weakens "authentication is always on".
2. **Which settings may the app's interface change on a camera that Home Assistant owns?** The
   Preview sets everything in the app's interface; the MVP moves setup to Home Assistant.
   Proposal: Home Assistant owns the source and credentials; the recording settings can be
   changed from both, and the last change wins.
3. **Are camera passwords encrypted at rest?** A key stored next to the file protects little
   against someone who can read the data folder, but it does keep passwords out of a copied
   config.
4. **Do users have roles in the Preview?** Proposal: one role (administrator) in the Preview;
   roles such as viewer come later.
5. **One port or two?** The web interface and the API on one port is simplest. A separate port
   for media could help when the interface goes through ingress (see the recorder plan,
   question on how a player reaches the media).

## Later, and what this must not block

- **Setup from Home Assistant (MVP).** Cameras handed over by their integration with trigger
  entities. The `owner` and `external_ids` fields are there for this.
- **Detection modules.** Helper processes, started and watched with the same rules.
- **Users and roles, per-camera access.** The auth model must allow roles without a change of
  the token format.
- **Other hosts.** The data folder and the API do not assume Home Assistant OS.
- **A full product without Home Assistant.** The registry and the API already work without it.
