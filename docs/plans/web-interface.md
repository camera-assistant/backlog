# A web interface to add cameras, watch events and set up recording

Status: draft plan for the Preview phase. Epic: 08. This is the technical companion of the epic on the project board. It is written so a developer or a coding agent can start on a step without asking what was meant.

Terms used here:

- **The interface**: the web interface in `camera-assistant/frontend`.
- **The server**: the Camera Assistant server, which serves the interface's files and its API (WebSocket and HTTP, with a versioned schema).
- **Components**: the reusable web components of the interface, first of all the player.

## Problem

In the preview, Camera Assistant is set up in its own interface, not in Home Assistant. Without that interface a household cannot:

- add an RTSP camera by its address, or pick a Matter camera;
- choose what to record, how long to keep it and where;
- see what was recorded and play it back;
- see whether every camera is recording and how full the disks are.

The interface also has a longer life. From the MVP it is shown as a panel in Home Assistant, and later Home Assistant's dashboard cards reuse its player and timeline. The choices made now decide whether that works without a rewrite.

## What exists

**In Home Assistant.** Home Assistant's frontend ([home-assistant/frontend](https://github.com/home-assistant/frontend)) is written in TypeScript with Lit web components. Themes are CSS custom properties (`--primary-color`, `--card-background-color` and others), and a custom panel or card is a web component that receives the `hass` object. Apps show their interface through Supervisor ingress, under a path prefix on Home Assistant's own address; ingress streams every response through Core, video included.

**In Music Assistant.** Music Assistant's interface ([music-assistant/frontend](https://github.com/music-assistant/frontend)) is its own web app, served by the Music Assistant server and shown in Home Assistant as a panel. It is the pattern this project follows: one interface, built once, usable on its own and inside Home Assistant.

**Prior art for camera views.** The Advanced Camera Card ([dermotduffy/advanced-camera-card](https://github.com/dermotduffy/advanced-camera-card)) is a Home Assistant card with live view, an event gallery and a timeline over Frigate and other systems. Frigate's interface ([blakeblackshear/frigate](https://github.com/blakeblackshear/frigate)) has review items, a timeline and exports. Both are references for what a household expects later, not for the preview's scope.

**In Cairn.** [Cairn](https://github.com/bbangert/cairn-nvr) has a server-rendered interface with live view and event clips. It is not reused here, because this interface must be built from web components that Home Assistant can reuse.

## Concept

### Layout of the repository

```
camera-assistant/frontend
  packages/
    api/          typed client for the server's API (TypeScript)
    components/   reusable web components: the player now, the timeline later
  app/            the interface: pages, navigation, settings
```

- `api` and `components` have no dependency on `app`. `components` depends on nothing but `api` types and its media libraries. That is what makes them reusable by Home Assistant later.
- The server serves the built `app` as static files. All URLs in the build are relative, so the interface also works under an ingress path prefix.

### Technology

- TypeScript and Lit, the same as Home Assistant's frontend, so its developers can work on both and its cards can host the components.
- Web Awesome for the basic components (buttons, inputs, dialogs), through the package that Home Assistant publishes of it, `@home-assistant/webawesome`. Home Assistant's own components build on the same library, so the look and the behaviour match.
- A build tool, a test runner and a linter, picked in step 1. Vite is worth evaluating.
- HLS playback with the browser's own player where it has one (Safari), and with `hls.js` elsewhere. `hls.js` is worth evaluating against the CMAF segments the server serves.
- All text in one translation file, English first. Dates and times in the browser's locale and time zone.

### The API client (`packages/api`)

- Connects to the server's WebSocket, sends commands, receives events, reconnects.
- Types follow the server's versioned schema. How they stay in sync (generated from a schema file, or checked by a test) is decided with the Python client library, so both work the same way.
- Gives the app and the components the same objects: camera, event, recording span, playback URL, storage location, health.

### Pages

**Cameras.**

- A list of cameras with name, kind (RTSP or Matter), recording mode and state (recording, idle, error).
- *A camera's page.* Opened from the list. It shows the live picture when the server offers live view, whether the camera is recording, the recorded hours of a day and the camera's last events. The recording row opens the camera's recording settings. Picking an hour plays it in the place of the live picture and puts the time in the address; a link with `?t=<time>` opens the hour that holds that moment and starts there. The timeline later takes the place of the hours, without a change to the page or its links.
- *Add an RTSP stream by address.* Fields: name, main stream URL, optional substream URL, user name and password. A "test connection" button asks the server to open the stream and shows codec, resolution and audio, or the error. The password is never shown again after saving.
- *Pick a Matter camera.* The interface lists the camera endpoints the server sees through the Matter Server, with whether each can upload recordings (Push AV). Picking one asks the server to set it up, and shows the progress and any error. When no Matter Server is connected, the page says how to connect one (its address is a setting).
- Edit the name and stream addresses; remove a camera, with a question whether to keep its recordings.

**Events.**

- A list of events, newest first, for all cameras or one. Filters: camera, day, type (motion, doorbell, clip on request).
- A row shows camera, type, zone, start, length, and a still when the server has one.
- Opening an event plays it in the player, with a download button for the MP4.
- Continuous footage is not in this list; it is on the camera's page. An event links to that page at its own moment, when the camera recorded around it.

**Settings.**

- Per camera: recording mode (off, on events, continuous) and pre-roll.
- Storage locations: one local and one network location in the preview, chosen from the locations the server reports (the data folder, and the mounts it is given). The interface shows free space and whether the server can write there. Mounts themselves are created outside the app: in Docker, or in Home Assistant's storage settings.
- Retention, per storage location: keep for N days and at most N GB. Emergency cleanup when a disk fills up is automatic and not a setting.
- The address of the Matter Server, when the server cannot find it by itself.

**Health.**

- Per camera: connected or not, recording or not, the last segment written, the last error.
- Per storage location: used and free space, write errors.
- The Matter Server connection, the server's version and uptime.

### Navigation and links

- One route per page and per object: `/cameras`, `/cameras/<id>`, `/events`, `/events/<id>`, `/settings`, `/status`. The Health page is at `/status`, because the server answers `/health` itself, for the watchdog. No route of the interface uses one of the server's own paths: `/ws`, `/health`, `/setup`, `/media/` and `/v0/`.
- A link to an event, or to a camera at a moment (`/cameras/<id>?t=<time>`), must keep working. Home Assistant will link to them from the camera view and from notifications later.
- Routes are normal paths, not addresses behind a `#`. The server answers every route with the interface's entry page and writes a relative base address in it: the way from the requested route back to the root of the interface (`./` for `/cameras`, `../` for `/cameras/<id>`). Every address in the interface is relative to that base, so a link works on the server's own address and under a path prefix such as ingress, with no setting and no header to trust. The browser fixes the base when it reads the page, so it holds while the interface moves between routes without a reload.

### Sign-in and first start

- The interface signs in over the WebSocket, with the first command after the server's greeting.
- Inside Home Assistant, ingress signs the user in. The interface asks nothing and stores nothing.
- The interface cannot see where it runs. Without a stored token it first signs in without credentials, which the server accepts only through ingress, and it shows the sign-in page when the server refuses that.
- On the server's own address the interface shows a sign-in page that asks for the user name and the password. After a sign-in with a password it creates an API token named after the browser, keeps the token in the browser's storage and signs in with it from then on. The password is never stored.
- Signing out revokes that token and removes it from the browser. A token that the server refuses is removed too, and the sign-in page is shown.
- The interface loads no script from another address than the server's, and the server says so in a content security policy. That keeps the token in the browser's storage out of reach of foreign scripts.
- The server has a page of its own that creates the first user, `/setup`. It answers every address, and only while there is no user. A server inside Home Assistant is the exception: there the page answers only through ingress, because Home Assistant signs the user in and cameras can exist before the server has a user of its own. The interface asks for that page before it shows the sign-in form, and offers it in place of the form when it answers (open question 1).

### The player (`packages/components`)

- A web component, for example `<ca-player>`; the prefix is open.
- Input: a playback answer from the server (HLS or MP4, signed URL) or a camera and a time. Output: events for play, pause, time, end and error.
- Controls: play and pause, seek within the item, full screen, download.
- When the browser cannot play the codec (H.265 in some browsers), the player says so instead of showing a black picture.
- No dependency on the app's pages or on Home Assistant. A demo page and tests run it on its own.
- Live view is added to the same component in the MVP, so going from live into recorded video stays in one player.

### Look and feel

- In the preview the interface is opened on its own address or through Home Assistant's "Open web UI" for the app.
- It follows Home Assistant's design language: the same colour roles, light and dark mode, the same density and spacing. Colours are CSS custom properties with the names Home Assistant uses, so the panel in the MVP can take over the user's theme.
- Pages work on a phone and on a desktop.

## Decisions

1. **TypeScript web components with Lit.** Home Assistant's frontend uses the same, so the panel feels native and the cards can reuse the player and the timeline.
2. **Reusable parts live in their own packages** (`api`, `components`) with no dependency on the app. Reuse by Home Assistant is then a matter of publishing, not of untangling.
3. **The server serves the interface.** The interface works without Home Assistant, and inside it through ingress, from the same build.
4. **Settings in the preview are the minimum:** recording mode, pre-roll, retention, storage locations, the Matter Server address. Technical tuning per camera is not offered.
5. **Design-heavy work starts from a design.** Pages labelled `Needs UX Design` get a mock-up that is agreed before they are built.
6. **Stable links from the start,** so later links from Home Assistant need no change.
7. **A camera has a page of its own, and continuous footage is found there.** The page shows the camera live, its recorded hours and its last events, so looking back starts where the camera is watched. Continuous footage is not an event: in the events list its hours would bury the events.
8. **Routes are normal paths, with a relative base address from the server.** A link to a page is an ordinary web address, as Home Assistant's own are. The relative base works under every path prefix without a setting, and the server trusts no header for it.
9. **The browser stays signed in with an API token, not with a cookie.** The server has tokens already, with a list and a way to revoke each one, and the Home Assistant integration signs in the same way. A cookie would be a second way to sign in, with its own protection against requests from other sites.
10. **Web Awesome for the basic components, through Home Assistant's package.** It is the library under Home Assistant's own components, so the interface looks and behaves like Home Assistant without copying its code.
11. **The first user is created on a page that every address can open, until that user exists.** A server without a user has no cameras and no recordings yet, so there is nothing to protect, and a container has no browser on the server itself. Home Assistant and Music Assistant start this way too. Inside Home Assistant the page stays behind ingress: there cameras are added without a user of the server's own.

## Steps

1. **[frontend] Project setup.** On the frontend baseline of the project setup plan (its four scripts, CI and release archive): repository layout with `packages/api`, `packages/components` and `app`; Lit, and the build tool, test runner and linter behind the four scripts; relative URLs; the translation file; how the server picks up the build, documented.
2. **[frontend] API client.** WebSocket connection, commands, events, reconnect, types that follow the server's schema.
3. **[frontend] App shell, navigation and theme (Needs UX Design).** Navigation between pages, the routes and deep links, light and dark mode with Home Assistant's colour roles, layout for phone and desktop, a sign-in page when the server asks for one, and the page that creates the first user on first start.
4. **[frontend] Cameras: list and RTSP streams (Needs UX Design).** The list, adding an RTSP stream with a connection test, editing and removing.
5. **[frontend] Cameras: pick a Matter camera (Needs UX Design).** The list from the Matter Server, setup progress and errors, the state when no Matter Server is connected.
6. **[frontend] The player component.** HLS and MP4 playback, the controls, codec check, a demo page, tests.
7. **[frontend] Events and playback (Needs UX Design).** The events list with filters, playing an event, download; a camera's page with its recorded hours and last events.
8. **[frontend] Settings (Needs UX Design).** Recording mode and pre-roll per camera, storage locations with their retention, the Matter Server address.
9. **[frontend] Health.** Cameras, storage and the Matter Server connection.
10. **[documentation] Docs.** A short guide to the interface in the project docs, with screenshots of made-up cameras.
11. **[server] Serve the interface.** The public listener serves the files of one frontend release from a folder, without sign-in (server foundation plan, "The API"). The server's own paths come first; then a file when the path names one, the entry page with the relative base address for every other path whose last part has no file extension, and "not found" for the rest. The content security policy. The limits of the public listener (the requests on one connection, the time a connection may take, the number of connections at once) are set for a page that loads all its files at once, also over a slow connection. Tests for a route at each depth, for a path prefix, for a request through ingress, and for a file that does not exist.
12. **[server] First start from every address.** `/setup` answers every address while the server has no user, and no address once the first user is saved (decision 11). A server that trusts ingress answers it only through ingress. Tests for a request from another machine before and after the first user, with and without ingress.

## Order

- Steps 1 and 2 come first. Step 1 needs the frontend baseline of the project setup plan. Step 2 needs the first version of the server's API schema.
- Step 3 needs step 1. Its design can start at once.
- Steps 4, 5, 7, 8 and 9 need steps 2 and 3. Step 5 needs the server's Matter Server client. Step 7 needs step 6.
- Step 6 needs step 1 and the server's playback URLs. It can be built against a static HLS test stream before the server serves recordings.
- Step 10 comes last.
- Step 11 needs the release archive of step 1 and the server's public listener. Until it lands, steps 3 to 9 are built against the build tool's own development server, which writes the same base address.
- Step 12 needs the authentication step of the server foundation plan, which brings the users, the trust in ingress and the first-start page. It needs no other step of this plan.

## Open questions

1. **First start.** The server creates the first user on its own page, `/setup` (decision 11). Open: whether that page closes a set time after the server starts, with a restart to open it again, for a server that others can reach before its owner sets it up; and whether the interface gets a first-start flow of its own in its place, with a command before sign-in or an HTTP request. Proposal for the second: a short guided setup, the first user and then the first camera, agreed as a mock-up first. Home Assistant can later lead through the same steps.
2. **Video through ingress.** Ingress streams every response through Home Assistant Core. Should the player load video straight from the app's own address when the browser can reach it, and fall back to ingress otherwise? This is the same question as remote playback in the Home Assistant integration plan.
3. **Home Assistant's own components.** The interface uses Web Awesome, the library under them. Home Assistant publishes its own components as `@home-assistant/components`, a beta with a few of them. Open: whether to build on that package once it is stable and holds what the interface needs, such as pickers and dialogs; to check with the Frontend maintainers.
4. **Theme inside Home Assistant.** How does the panel get the user's theme: through ingress from the page around it, or from the integration that registers the panel? Decided with the panel in the MVP, but the CSS custom properties are named for it now.
5. **The component prefix and package names**, for example `ca-` and `@camera-assistant/components`. They follow the project's final name.
6. **Translations.** Which platform the community uses to translate, and when to start.
7. **Tokens that are left behind.** Every sign-in with a password makes a token. It stays on the server when the browser's storage is cleared or the device is gone, the server keeps a limited number of tokens, and a token has no date and never expires. Open: where a user removes old tokens, how they tell which ones are old, and what the interface does when the server has no room for another. Proposal: Settings lists the tokens with the date each was made and last used, and removes one; a token of the interface expires when it is not used for a long time; without room for a token the interface says so, and the user stays signed in until the page closes. The dates and the expiry change the server's schema.

## Later, and what this must not block

**In the MVP:**

- **The interface as a panel in Home Assistant**, with Home Assistant's sign-in and theme, registered by the integration.
- **Live view in the player** for RTSP cameras served by the app, on the camera's page. Matter cameras keep their own WebRTC session in the same player.
- **Detection status** per camera (the detection plan offers no detection settings) and event labels (person, pet, vehicle, package) in the events list.

**After the MVP:**

- **The timeline with scrubbing**, as a reusable component next to the player.
- **Several cameras side by side.**
- **Export** of a time range as a file.
- **Zones drawn in the interface.**
- **Full storage rules**: several locations, what goes where and for how long.
- **Dashboard cards in Home Assistant** that reuse the player and the timeline.

The package layout, the stable routes and the player's input (a playback answer or a camera and a time) are chosen so none of these needs a rewrite.
