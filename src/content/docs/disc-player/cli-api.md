---
title: MPD disc player commands and web API
description: Play, stop and eject audio CDs and USB drives, play webradios and read the player status with the go-mpd-discplayer command line or its HTTP API.
howto: true
---

Without a command, `mpd-discplayer` runs as a daemon. The commands and the web API below are available since [v0.10.0](https://github.com/b0bbywan/go-mpd-discplayer/releases/tag/v0.10.0).

## Commands

A command runs a single action and exits, with the same configuration and MPD connection as the daemon.

| Command | Description |
|---|---|
| `disc play` | Replace the queue with the disc and start playback |
| `disc stop` | Stop playback if the disc is playing, keep the queue |
| `disc clear` | Stop the disc and remove its tracks from the queue |
| `disc eject` | Same as `disc clear`, then eject the disc |
| `mount list` | List the USB drives mounted in MPD |
| `mount play <name>` | Replace the queue with the files of a USB drive and start playback |
| `mount stop <name>` | Stop playback if the USB drive is playing, keep the queue |
| `mount clear <name>` | Stop the USB drive and remove its files from the queue |
| `mount eject <name>` | Same as `mount clear`, then unmount it from MPD, so it can be unplugged safely |
| `stream play <url>` | Replace the queue with a URL and start playback |
| `play`, `pause`, `next`, `previous`, `stop` | Control the playback, whatever is playing |
| `status` | Print the playback state and the USB drives mounted in MPD |

```bash
mpd-discplayer disc eject
mpd-discplayer disc play --device /dev/sr1
mpd-discplayer mount eject MYUSB
mpd-discplayer stream play https://stream.example.com/radio.mp3
```

`disc play` and `disc eject` find the drive holding the disc. Use `--device` when several drives hold one.

The `mount` commands need `MountConfig: "mpd"`. With `symlink`, MPD mounts nothing: the list is empty and the other `mount` commands fail.

The options `--play`, `--stop` and `--eject` still work but are deprecated: use `disc play`, `disc clear` and `disc eject`.

## Web API

The web API is disabled by default and is enabled together with the [web UI](/disc-player/web-ui/#enable-the-web-ui). It has no authentication, and CORS allows any origin.

| Route | Action |
|---|---|
| `POST /player/disc/{play,stop,clear,eject}` | Same as the `disc` commands |
| `GET /player/mounts` | List the USB drives mounted in MPD |
| `POST /player/mounts/{name}/{play,stop,clear,eject}` | Same as the `mount` commands |
| `POST /player/stream/play` | Play an `http` or `https` URL, given as `{"url": "<url>"}` |
| `POST /player/{play,pause,next,previous,stop}` | Control the playback, whatever is playing |
| `GET /player/webradios` | List the webradios |
| `POST /player/webradios` | Save a webradio |
| `PUT`, `PATCH`, `DELETE /player/webradios/{id}` | Replace, change or remove a webradio |
| `POST /player/webradios/{id}/play` | Play a webradio |
| `GET /player/status` | Playback state, disc in the drive and USB drives, as JSON |
| `GET /player/cover`, `GET /discs/{id}/cover` | Covers, at the URLs given in the status |

```bash
curl http://127.0.0.1:8019/player/status
curl -X POST http://127.0.0.1:8019/player/disc/eject
curl -X POST -H 'Content-Type: application/json' \
  -d '{"url": "https://stream.example.com/radio.mp3"}' \
  http://127.0.0.1:8019/player/stream/play
```

The JSON fields and the status codes are described in the [project README](https://github.com/b0bbywan/go-mpd-discplayer/blob/v0.10.0/README.md#web-api).
