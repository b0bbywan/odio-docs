---
title: Automated CD and USB playback for MPD
description: Automated audio CD and USB flash drive playback for MPD. Insert a disc or plug a stick, playback starts with metadata and cover art from GnuDB and MusicBrainz.
---

[go-mpd-discplayer](https://github.com/b0bbywan/go-mpd-discplayer) is a daemon that automates audio disc and USB flash drive playback with MPD. Insert a CD or plug in a USB stick — playback starts automatically with full metadata and cover art.

go-mpd-discplayer is part of the [odio project](https://odio.love) but is a standalone project — it works with any MPD setup. Installed and configured automatically by the [odio installer](/operations/installation/). For standalone use, see [Installation](/disc-player/installation/).

## Features

- **Audio CD playback** — detects disc insertion, fetches metadata from [GnuDB](https://gnudb.org/) and [MusicBrainz](https://musicbrainz.org/) via [go-disc-cuer](https://github.com/b0bbywan/go-disc-cuer), generates a CUE sheet, and feeds it to MPD. Individual tracks appear in the queue with proper names and cover art.
- **USB flash drive playback** — monitors udev for USB block device events, mounts via udisks2, triggers an MPD database update, and starts playback. Video files are ignored automatically.
- **Automatic cleanup** — eject a disc or remove a USB stick, its tracks are removed from the queue.
- **Web UI**: shows what is playing and controls discs, USB drives and streams [from a browser](/disc-player/web-ui/).
- **Webradios**: [searched in Radio Browser](/disc-player/web-ui/#search), and saved in an MPD playlist, so other MPD clients can play them too.
- **Commands and web API**: the same actions [from a terminal or over HTTP](/disc-player/cli-api/).
- **Scheduled playback** — cron-based scheduling for webradios, CDs, USB devices, or any MPD URI.
- **Audio notifications** — configurable sound notifications for device events (insertion, removal) and errors.
- **Reconnection** — automatic reconnection to the MPD server if the connection is lost. The daemon can also start before MPD since v0.11.1: discs and USB drives plugged in meanwhile are handled once MPD answers.

## Resource usage

Measured with v0.10.0 on a Raspberry Pi 1 B+ (ARMv6, 512 MB), shortly after a restart of the daemon:

| Situation | RAM (RSS) |
|---|---|
| Idle, web UI closed | 13 MB |
| Web UI open, after playing a USB drive and a CD | 17 MB |

Over the 75 seconds of the second measure, it used about 3% of the CPU.

## How it works

### Audio CDs

go-mpd-discplayer detects disc insertion, reads the disc ID, and delegates CUE file generation to [go-disc-cuer](https://github.com/b0bbywan/go-disc-cuer). disc-cuer queries GnuDB and MusicBrainz for artist, album, and track information, caches the result, and returns a CUE sheet. go-mpd-discplayer feeds it to MPD. The drive speed is managed automatically: full speed during disc initialization, then reduced for quiet playback.

Restarting the daemon does not interrupt the disc playing. A disc already in the drive at startup is recognized, but does not start on its own.

### USB flash drives

go-mpd-discplayer monitors udev for USB block device events. When a stick is inserted, it mounts the filesystem via udisks2, triggers an MPD database update, and starts playback. The previous queue is replaced with the stick's content once the update is done: what was playing goes on until then. If you plug in a second stick, it replaces the first in the queue.

A stick already plugged in at startup is mounted and added to the MPD database, without touching the queue.
