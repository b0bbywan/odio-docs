---
title: Systemd service control in the odio API
description: The systemd backend starts, stops, restarts, enables, and disables whitelisted user services over D-Bus, while system services remain read-only for status.
---

The systemd backend lets you monitor and control systemd services. User services can be started, stopped, restarted, enabled, and disabled. System services (e.g. `bluetooth.service`) are strictly read-only, for status monitoring only.

## Endpoints

### List services

```
GET /services
```

Returns the state of all whitelisted services:

```json
[
  {
    "name": "bluetooth.service",
    "scope": "system",
    "active_state": "active",
    "running": true,
    "enabled": true,
    "exists": true,
    "description": "Bluetooth service"
  },
  {
    "name": "mpd.service",
    "scope": "user",
    "active_state": "active",
    "running": true,
    "enabled": true,
    "exists": true,
    "description": "Music Player Daemon",
    "url": ":8080",
    "open": "self"
  },
  {
    "name": "spotifyd.service",
    "scope": "user",
    "active_state": "active",
    "running": true,
    "enabled": true,
    "exists": true,
    "description": "A spotify playing daemon",
    "url": "https://open.spotify.com",
    "open": "tab"
  }
]
```

`exists` is `false` when a whitelisted unit isn't installed on the node. `url` is the optional link set in the [configuration](#configuration), and `open` (since odio-api v0.17.4) tells clients where to open it: `tab` (the default), `panel`, or `self`. Both are omitted for a service without a URL.

### Control a service

```
POST /services/user/{unit}/start
POST /services/user/{unit}/stop
POST /services/user/{unit}/restart
POST /services/user/{unit}/enable
POST /services/user/{unit}/disable
```

Only `user`-scope services can be controlled. System services are read-only — control attempts return `403 Forbidden`.

## Web apps

```
/apps/{name}/
```

The web app of a service configured with [`proxy`](#proxy), since odio-api v0.19.5.

## Events

| Event | Trigger |
|---|---|
| `service.updated` | Unit state change |

## Configuration

Disabled by default in [go-odio-api](https://github.com/b0bbywan/go-odio-api). Only whitelisted services are exposed, configure the list in `~/.config/odio-api/config.yaml`.


```yaml
systemd:
  enabled: true
  system:            # read-only monitoring
    - name: bluetooth.service
  user:              # full control
    - name: mpd.service
      url: ":8080"   # optional, surfaced on /services for clients to link
      open: self     # optional: tab (default), panel or self
    - name: mpd-discplayer.service
      url: /apps/discplayer/
      proxy: /run/user/1000/mpd-discplayer.sock   # optional, serves the app at url
      open: panel
    - name: shairport-sync.service
    - name: snapclient.service
      url: "http://<snapserver>:1780"
    - name: spotifyd.service
    - name: upmpdcli.service
```

Since odio-api v0.12.0, each entry is a map with a `name` and an optional `url`, and since v0.17.4 an optional `open`. Since v0.19.5, `proxy` and `internal` are available too, and [`customServices`](/api/configuration/#add-or-replace-single-services) changes single entries from a drop-in.

### `proxy`

odio-api serves the web app of the service itself, at `url`. The app needs no port open on the network, and its address follows the one of odio-api.

- `url` must look like `/apps/<name>/`, and only one service can use it.
- `proxy` is the path of a Unix socket, or `http://localhost:<port>` for an app without one. Other hosts and `https` are refused.

An invalid `proxy` is ignored with a warning in the logs. While the app is down, its URL answers `502 Bad Gateway`.

The app receives the requests without the `/apps/<name>` prefix, and the prefix in the `X-Forwarded-Prefix` header. It has to use relative URLs or to add that prefix to its own. Its redirects are kept under the prefix. Its CORS headers are dropped: [`api.cors.origins`](/api/configuration/#cors) applies instead.

### `internal`

`internal: true` hides a service from the API, its events and the UI, which can no longer control it: the control routes answer `404 Not Found`.

### `open: panel`

The app opens in an iframe over the dashboard, so it has to accept being framed from another origin, unless it is served through [`proxy`](#proxy), which puts it on the origin of the dashboard. Check its response headers first:

```bash
curl -sI http://<host>:<port>/ | grep -iE 'x-frame-options|content-security-policy'
```

- nothing, or a CSP with `frame-ancestors *`: fine
- `X-Frame-Options: DENY|SAMEORIGIN`, or a restrictive `frame-ancestors`: the browser refuses it, keep `open: tab`

Other things that break in a frame:

- **login and sessions**: cookies are partitioned in a third-party iframe, so apps you sign in to (streaming services) usually fail there
- **mixed content**: desktop Firefox and Safari block an `http` app framed in an `https` page. Inside the [PWA](/control/pwa/) this changes nothing: those browsers already refuse the PWA's own connection to odio-api for the same reason

Known to work: snapweb, myMPD. Refuses to be framed: open.spotify.com.

### `open: self`

The app replaces the dashboard in the tab, so it needs a link back to odio, otherwise the browser's back button is the only way out. In the PWA the app loads in the same frame, so both stay inside it. myMPD does this with a home icon pointing at odio (`openExternalLink`, `newWindow` `false`).

## How it works

The backend communicates with systemd via D-Bus (both user and system bus). State updates come from D-Bus signals, with a filesystem monitoring fallback via fsnotify on `/run/user/{uid}/systemd/units`.
