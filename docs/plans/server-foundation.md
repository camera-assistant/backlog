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
| **Process supervisor** | Starts, watches and restarts the camera workers and the helper processes | This plan |
| **Camera worker** | One process per camera connection: holds the connection, the ring and the live sessions of that stream | This plan; RTSP ingest and the ring |

The process supervisor is part of the server. "Supervisor" alone, in every plan, means the Home
Assistant Supervisor.

### Process model and supervision

- The server is a small group of processes. Each one runs its own async runtime (Tokio).
- The **process supervisor** starts one **camera worker** per camera connection. A camera with a
  main stream and a substream has two workers. The process supervisor owns the network ports for
  live view and passes each worker its sockets. It never reads video.
- A **camera worker** owns everything that touches the bytes of its stream: the ingest session,
  the ring, the live sessions of its viewers, and the muxer that turns frames into fragments for
  the recorder. It runs in a sandbox: it cannot open or write files and cannot start processes,
  and its memory is capped. It writes a recording into a pipe that it is given. The recorder
  reads the pipe outside the worker and writes the files.
- The **core services** run outside the workers: the camera registry, the recorder's files and
  index, the storage manager, the event logic, playback, the API and the web interface. Whether
  they share a process with the process supervisor is open question 6.
- When a camera is changed or removed in the registry, its workers are stopped and started again
  with the new settings. Nothing else in the server holds a camera's connections.
- **Restart.** A panic ends the process it happens in. When a worker ends with an error or
  crashes, the process supervisor logs it, reports it to health and starts the worker again after
  a backoff that doubles from 0.5 s to 60 s. The backoff values are a constant in code, not a
  setting.
- **Watchdogs.** There are three. Inside a worker, the stream watchdog ends a connection that
  delivers nothing for longer than its limit, and the worker connects again. Ingest uses this for
  streams that stall without an error (see the ingest plan for the limits). Between the processes,
  each worker sends its counters every second, and the process supervisor ends a worker that sends
  nothing for 10 s. This also catches a worker whose runtime is blocked. The server has one main
  process, the first process of its container. Every other process is started and watched by a
  process of the server, with the rules above. The main process has no process above it, so it
  runs a watchdog on a thread of its own, outside the async runtime. It reads progress counters
  and ends the process when its runtime is blocked, so a hang becomes an exit. When the main
  process exits, the container exits, and its restart policy starts the server again. A restart
  policy reacts to the exit of the container's first process; it does not look at `/health`. On
  Home Assistant OS the app watchdog polls `/health` as well. Where the core services have a
  process of their own (open question 6), one of the two is the main process, and it starts and
  watches the other.
- **Demand.** A worker is started only when a consumer needs its stream. In the Preview the
  recorder is the only consumer, so a camera with recording off holds no connection to the camera
  at all. This keeps scarce camera connections free.
- **Helper processes.** Later parts run as separate processes: detection modules, and perhaps
  a thumbnail helper (see the recorder plan). The server starts them, watches them and restarts
  them with the same rules. A crash in a helper costs that helper's work, never a recording.
- **Shutdown.** On a stop signal the server stops accepting API calls, ends every recording so
  that open segment files are closed cleanly, stops the workers and exits. A hard kill is safe as
  well: the recorder recovers open files at the next start.

### What fails, and what recovers it

| Failure | What is lost | What recovers it |
|---|---|---|
| A camera drops off the network | Footage during the outage | Ingest reconnects with a growing back-off (ingest plan). |
| A stream stalls without an error | Footage until the stall is noticed | The watchdog sees no progress; ingest tears the session down and reconnects (ingest plan). |
| A camera worker crashes or hangs | That camera connection for a moment, with what its ring held | The process supervisor starts it again after a back-off; it ends a worker that sends nothing for 10 s. Other cameras are untouched. |
| A detection module crashes | Detections | The server restarts it with a back-off. Recording and the camera's own events carry on (detection plan). |
| A detection module hangs | Detections | Its health reports a hung call or stops arriving, and the server kills and restarts it (detection plan). |
| The server's main process hangs | Footage until the restart | Its watchdog thread ends it, so the hang becomes an exit of the container; the container's restart policy or the app watchdog starts the server again. |
| The other top-level process crashes or hangs, where the core services have a process of their own (open question 6) | The work of that process, until it is back | The main process ends it when it sends nothing, and starts it again with a back-off, as it does a worker. |
| A disk fills up | The oldest unprotected footage. New footage on that location, when nothing more can be deleted. | Emergency cleanup deletes the oldest unprotected footage. When only protected or open files are left, the recorder stops writing to that location and the rule for an unavailable primary applies. From the MVP, Home Assistant shows a repair (recorder plan, storage plan). |
| A copy location goes offline | Nothing, unless retention on the primary deletes a file before it is copied. That copy is then missed. | Its copy queue waits until it is back. Health reports a missed copy (storage plan). |
| Home Assistant restarts | Running recordings: nothing. Triggers that Home Assistant would have sent in that time, and the event clips they would have started. | The server does not depend on Home Assistant and keeps recording. The integration reconnects when Home Assistant is back. |
| The server crashes | Footage until the restart | The container's restart policy or the app watchdog starts it again. The recorder recovers open files, and the index is rebuilt from the files if it is lost (recorder plan). |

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
| `enabled` | False stops the camera's workers without removing the camera. |
| `external_ids` | Ids that other systems use for this camera, such as the Home Assistant device or entity id. Opaque to the server. |

Rules:

- A stream address never contains the password in the stored record. The registry strips
  credentials from an address on input and stores them in `credentials`.
- The API never returns a password or an address with a password in it, also not in errors or
  logs.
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

**The control API.** The code from rocko answers a control API of its own on a Unix socket in a
private folder: streams, live sessions, recordings and signalling for cameras that speak WebRTC.
A browser cannot reach it. Under open question 6 it is either the seam between the core services
and the media processes, or the base that the API above grows from.

**Schema as code.** The message types are Rust types with serde. A JSON Schema bundle is exported
from them with `schemars`, as rocko's control API does, so the Python client and the frontend do
not copy types by hand. TypeScript types for the frontend come from the bundle or from `ts-rs`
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
  user id, and its folder is private to the server. It is never published outside the container.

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
- Server: version, uptime, and memory and CPU use of each process, the workers included.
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

1. **Rust, with a process per camera connection.** A process supervisor starts one sandboxed
   worker process per camera connection; detection modules are separate processes as well.
   Reason: one language for the engine, and a crash, a hang or a hostile stream costs one camera
   connection, never the others. The code that reads a camera's stream has no access to files.
   The price is memory per worker, about 15 MiB in rocko's load test.
2. **Each camera connection in its own worker, with a watchdog for stalled streams and for silent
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
2. **[server] Process supervisor and watchdogs.** From rocko: a worker per camera connection, the
   sandbox, restart with backoff, the end of a silent worker, and the stop order. This step adds
   the same rules for helper processes, the watchdog thread outside the async runtime in the
   server's main process, and, where open question 6 gives the core services a process of their
   own, the start and the watch of the other top-level process. It measures memory and CPU per
   worker on a Home Assistant Green and a Raspberry Pi, with and without pre-roll. Tests with
   workers that fail, crash and hang, with a blocked runtime in the main process, and with a
   crash and a hang of each top-level process.
3. **[server] Data folder, config store and secrets.** `config.json` with schema version and
   migrations, `secrets.json` with mode 0600, atomic writes, refusal of a newer config.
4. **[server] Camera registry.** The camera record, validation, credentials split from the
   address, the owner rule, change events, and starting and stopping camera workers on change.
5. **[server] API framework.** WebSocket with server info, commands, results, errors and
   events; HTTP router on the same port; the commands of this plan for server, cameras and
   logs; schema export checked in CI. It builds on the framework of rocko's control API (typed
   commands, one result per command, a bounded queue per client, the schema bundle), in the way
   that open question 6 settles.
6. **[server] Authentication.** Users, password hashing, API tokens, ingress trust, signed media
   links, and the first-start flow.
7. **[server] Health reporting.** The health model and service, `health/get`,
   `health_changed`, process numbers, and `/health` for the app watchdog.
8. **[server] Logging.** Structured logs and redaction of secrets come with rocko's code. This
   step adds levels at run time and `logs/get`.
9. **[documentation] API reference.** A page generated from the schema export, with an example
   session (connect, authenticate, list cameras, subscribe).

## Order

Step 1 needs the workspace of the project setup plan. Steps 1 and 2 come first. Step 3 follows step 1. Step 4 needs steps 2 and 3. Step 5 needs
step 1 and can run next to steps 3 and 4; the camera commands land once step 4 is in. Step 6
needs step 5. Steps 7 and 8 need only step 1 and can start at any time. Step 9 needs step 5.

The other plans can start their own work as soon as steps 1 and 2 are in: ingest and the
ring need the process supervisor; the recorder and the storage manager need the config store and
the API framework to expose their commands. Open question 6 has to be settled before step 5 and
before the recorder's file writer.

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
6. **Where do the core services run?** The registry, the recorder's files and index, the storage
   manager, the event logic, the API and the web interface run outside the workers. Options:
   (a) in the process supervisor. This gives the fewest processes and no hop between them, but
   the process that starts every worker then also opens the storage locations, runs SQLite and
   answers browsers, and a crash in that code ends every camera connection and its ring.
   (b) in a process of their own, as the client of rocko's control API. The media processes stay
   as they are, a crash in the core services leaves the camera connections and their rings
   standing, and the recorder can catch up from the ring after a restart. The price is one more
   process and an API between the two. One of the two is then the server's main process, and it
   starts and watches the other. Proposal: (b), with the process supervisor as the main process,
   because starting and watching processes is its job. What decides it: the memory of one more
   process on a Home Assistant Green, and whether the recorder can read its pipes across that
   boundary without a copy through the process supervisor. The answer also settles whether the
   API of this plan reuses the message shape of rocko's control API (`id` and `type`, as in Home
   Assistant's own WebSocket API) or keeps the shape shown above.
7. **Which of rocko's extras stay?** Its control API can also listen on TCP with mutual TLS and a
   pairing code, and it serves metrics for Prometheus. Proposal: keep the metrics; decide on the
   TCP listener together with open question 6, because it only matters when the core services
   run on another machine.

## Later, and what this must not block

- **Setup from Home Assistant (MVP).** Cameras handed over by their integration with trigger
  entities. The `owner` and `external_ids` fields are there for this.
- **Detection modules.** Helper processes, started and watched with the same rules.
- **Users and roles, per-camera access.** The auth model must allow roles without a change of
  the token format.
- **Other hosts.** The data folder and the API do not assume Home Assistant OS.
- **A full product without Home Assistant.** The registry and the API already work without it.
