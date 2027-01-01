---
title: How to control odio from your web browser
description: Control your odio node from any browser at http://<ip>:8018/ui, no install or account. Playback, volume, Bluetooth, services, and power, served from the binary.
---

go-odio-api ships with an embedded web UI. No separate deployment, no build step — the API and the interface are the same process.

## Access

Open your browser and navigate to:

```
http://<ip>:8018/ui
```

Or via Zeroconf (mDNS):

```
http://<hostname>.local:8018/ui
```

No installation, no account. If you can reach your node on the network, you can control it.

The same UI can also be shown on a display wired to the node itself, with no desktop environment installed — see [local screen](/control/local-screen/).

## Features

The embedded UI provides the same controls as the application: playback, volume, Bluetooth, services, and power management. For a multi-node setup or an installable app experience, see the [odio application](/control/pwa/).

![Embedded web UI showing the Audio Server with volume sliders, Media Players with Spotify playback and cover art, Bluetooth pairing controls, and Services management](../../../assets/embedded-ui.webp)

Since [odio-api v0.17.0](https://github.com/b0bbywan/go-odio-api/releases/tag/v0.17.0), a gear icon in the header opens the node's [settings page](/operations/settings/): upgrades, components, and the audio HAT. Since [v0.17.4](https://github.com/b0bbywan/go-odio-api/releases/tag/v0.17.4) and odios [2026.10.0b1](https://github.com/b0bbywan/odios/releases/tag/2026.10.0b1), the API serves it itself at `/ui/admin/`, in the same tab, from the Unix socket named by [`api.ui.adminSocket`](/api/configuration/#api-server), which odios sets on a full install. Before, the link led to port 8021.

![Embedded web UI header showing the Audio, MPRIS and Systemd backend badges, then the settings gear, power and refresh icons](../../../assets/embedded-ui-settings-gear.png)

Since [odio-api v0.16.0](https://github.com/b0bbywan/go-odio-api/releases/tag/v0.16.0), a toggle on the player card swaps the cover for the [tracklist](/api/mpris/#tracklist) when the player exposes one and it holds at least two tracks: the current track is highlighted, tapping a row jumps to it, and each row gets a remove button when the player allows queue edits. The chosen view and the scroll position survive live refreshes. Tapping a cover opens it fullscreen, tap again or press Escape to close.

![Embedded web UI with the Media Players card showing the MPD queue instead of the cover: four rows with a remove cross each, the playing one highlighted in green, transport controls below, next to the Bluetooth, Audio Server, and Services panels](../../../assets/embedded-ui-tracklist.webp)

### Default Sink

The **Default Sink** dropdown of the Audio Server card picks the output every source plays through. A USB DAC shows up there once plugged in, no setup needed. So do a paired [Bluetooth speaker](/guides/bluetooth-output/#selecting-the-sink), the [Mono sink](/operations/how-it-works/#mono-output) and, on a desktop node, the [network sink](/guides/use-case-desktop/) of another odio node.

![Embedded web UI of a node named rpi3 with a Panasonic USB Audio 2 Analog Stereo output as the Default Sink in the Audio Server card, volume at 100%, no active media players, and the PulseAudio, MPD, Spotifyd and upmpdcli services running](../../../assets/embedded-ui-usb-dac.webp)

Since odios [2026.11.0rc2](https://github.com/b0bbywan/odios/releases/tag/2026.11.0rc2), two toggles sit under the default output: [**Mono downmix**](/operations/how-it-works/#mono-output) and [**Network audio sink**](/guides/network-audio/).

### Pending reboot

Since odios [2026.11.0rc1](https://github.com/b0bbywan/odios/releases/tag/2026.11.0rc1), the reboot icon of the header turns into a green "!" when an update needs a reboot. Hover it to see which packages asked for it.

## How it works

The UI is built with HTMX and Tailwind CSS, compiled into the Go binary via `go embed`. No build step, no CDN, no external requests — everything is served from the binary itself, 100% local.
