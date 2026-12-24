---
title: How to install the MPD disc player on Debian
description: Install go-mpd-discplayer on Debian or Raspberry Pi OS via the apt.odio.love repository, prebuilt deb packages, a standalone binary, or build it from source.
howto: true
---

go-mpd-discplayer requires runtime libraries for disc ID reading and device monitoring (`libdiscid`, `libudev`, `libcdio-paranoia`). These are installed automatically by the deb package.

## Platform support

| Architecture | Package | Tested on |
|---|---|---|
| amd64 | deb | Fedora 43, Debian 13 |
| arm64 | deb | Raspberry Pi 3/4/5 (64-bit) |
| armhf (ARMv6) | deb | Raspberry Pi B / B+ / Zero, Raspberry Pi 2/3 (32-bit) |

## APT repository (Debian / Raspberry Pi OS)

Add the [apt.odio.love repository](/operations/apt-repository/), then:

```bash
sudo apt install mpd-discplayer
```

## Packages (deb)

Pre-built deb packages for all architectures are available on the [releases page](https://github.com/b0bbywan/go-mpd-discplayer/releases).

```bash
sudo dpkg -i mpd-discplayer_<version>_<arch>.deb
```

## Arch Linux

Add the [pacman.odio.love repository](/operations/pacman-repository/), then:

```bash
sudo pacman -Syu mpd-discplayer
```

The x86_64 and aarch64 packages are also on the [releases page](https://github.com/b0bbywan/go-mpd-discplayer/releases).

## Binary

Download the standalone binary from the [releases page](https://github.com/b0bbywan/go-mpd-discplayer/releases) and install the required runtime libraries:

```bash
# Debian / Raspberry Pi OS (mpd brings libcdio-paranoia for CD playback)
sudo apt install libdiscid0 libudev1
```

## From source

Install the dev libraries first:

```bash
# Debian
sudo apt install gcc libdiscid-dev libudev-dev libasound2-dev pkg-config

# Fedora
sudo dnf install gcc libdiscid-devel systemd-devel alsa-lib-devel pkgconf
```

Then build:

```bash
git clone https://github.com/b0bbywan/go-mpd-discplayer.git
cd go-mpd-discplayer
go build -o mpd-discplayer .
```

## systemd user service

The packages install the service automatically. If you installed from source:

```bash
sudo cp packaging/mpd-discplayer.service /usr/lib/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now mpd-discplayer
```

**Headless systems:** enable lingering so the user session survives without an active login:

```bash
sudo loginctl enable-linger <username>
```
