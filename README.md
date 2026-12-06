# PTZ Control Web

**Free browser-based PTZ camera controller.** Made by [Culto em Off](https://www.cultoemoff.com.br) for churches, live streams and live productions.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

**[⬇️ Download for Windows and macOS](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest)**

![PTZ Control Web in horizontal layout: cameras, PTZ controls and presets](https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/horizontal-en.webp)

## Where to use it

- **OBS Studio** — as a dock (*Docks → Custom Browser Docks*) with the address `http://127.0.0.1:8765/obs`.
- **Directly in your browser** — open the same address.
- **Other software** that supports a browser source.

## Features

- **Pan, Tilt, Zoom, Focus and Home**, with adjustable speed and autofocus on by default.
- **Named presets** — click to recall, right-click to save, keys 1–0 as shortcuts; the last recalled one stays highlighted until the camera moves.
- **Up to 8 cameras**, with an online indicator.
- **Protocols:** VISCA over IP (UDP/TCP), VISCA Serial, ONVIF and **USB (UVC)** — OBSBOT Tiny 2 and other PTZ webcams.
- **Camera search** on the network (ONVIF).
- **Auto tracking (beta):** the program finds the person in the OBS picture and moves the camera to keep them in the shot, with any camera. A click on the person chooses who to follow; the T key or L3 on the controller turns it on and off.
- **USB game controller** to move, zoom, focus, recall presets and switch cameras; an icon at the top shows when it is connected.
- **OBS Studio:** hotkeys named after each camera and each preset, automatic camera switching based on the scene (in Studio Mode, the Preview camera, even while it is on air) and a PGM/PVW tally.
- **Elgato Stream Deck and Ulanzi Deck (D200) plugins**, installed with one click in Settings: named presets, movement, zoom, focus, home and camera switching.
- **Phone control**, on the same network: scan the QR code under Settings → General → Phone access and use the joystick, zoom, presets and camera switching. Optional password; off by default.
- **Bitfocus Companion** over HTTP.
- **Backup** of cameras, presets and settings to a file saved wherever you choose, restored the same way.
- **In-app updates** (About → Check for updates).
- Portuguese, English, Spanish, French and German · light and dark theme · horizontal or vertical layout · automatic compact mode inside OBS.

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/gamepad-obsbot.webp" width="330" alt="USB game controller moving an OBSBOT Tiny 2">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/vertical-en.webp" width="290" alt="Vertical layout, light theme">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/cameras-en.webp" width="640" alt="Camera setup with network search">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/tracking-panel-en.webp" width="420" alt="Tracking panel: the green frame shows the person the camera is following">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/remote-phone-frame-en.webp" width="210" alt="Phone control: joystick, zoom, presets and camera switching">
</p>

## Compatibility

| | |
|---|---|
| **Windows** | 10 and 11 (64-bit) |
| **macOS** | 13.5 or later, Apple silicon and Intel |
| **OBS Studio** | 33 or later (dock and hotkeys plugin) |
| **Elgato Stream Deck** | app 6.5 or later; every model with keys (Mini, MK.2, XL, Neo, +) |
| **Ulanzi Deck** | D200, with Ulanzi Studio 3.0.11 or later |
| **Cameras** | VISCA over IP (UDP/TCP), VISCA Serial (RS-232/RS-422 or USB adapter, up to 7 daisy-chained cameras), ONVIF and USB (UVC) |

The Stream Deck and Ulanzi plugins are installed from **Settings → Stream Deck and Ulanzi** and use the cameras set up in PTZ Control Web.

## Installing on Windows

1. Download and run `PTZ-Control-Web-Setup.exe` from the [downloads page](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest). Windows asks for administrator permission.
2. Confirm the OBS plugins folder (the suggested one works for most installations).
3. Done: PTZ Control Web starts with Windows and the desktop shortcut opens the panel.

The program lives in `C:\Program Files\Culto em Off\PTZ Control Web`. Each Windows user has their own cameras, presets and settings: one never changes another's.

## Installing on macOS

1. Download `PTZ-Control-Web-macOS.pkg` from the [downloads page](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest) (the same file works on Apple silicon and Intel Macs).
2. Open it. The first time, macOS says it could not verify the developer: open **System Settings → Privacy & Security**, click **Open Anyway** and open the file again.
3. Follow the installer (it asks for an administrator password). PTZ Control Web then starts with the Mac, and the **PTZ Control Web** app in the Applications folder opens the panel. Restart OBS to load the hotkeys.

To remove it: `sudo "/Applications/PTZ Control Web.app/Contents/Resources/uninstall.sh"` in Terminal. Cameras and presets stay in `~/Library/Application Support/PTZ Control Web`.

Everything runs on your own computer: no internet is needed to control cameras on the local network.

## Bitfocus Companion (HTTP)

```text
POST http://127.0.0.1:8765/api/companion/camera/1/preset/1/recall
POST http://127.0.0.1:8765/api/companion/camera/1/move/up?speed=8
POST http://127.0.0.1:8765/api/companion/camera/1/move/stop
```

The camera can be referenced by number, name, ID or `active` (the selected camera).

## Development

Requires Node.js 22 or newer.

```bash
npm install
npm run dev     # http://127.0.0.1:8765/obs
npm test
npm run build:integrations   # Stream Deck and Ulanzi plugins
```

## License

PTZ Control Web is free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License](LICENSE), version 2 or (at your option) any later version. Copyright © 2026 Jonas Silva and Daniel Frizzatti. Third-party components keep their own licenses (see `models/NOTICE.txt`).

PTZ Control Web is an independent project and is not affiliated with the OBS Project.

## About

A **Culto em Off** project, created by **Jonas Silva** (creator of Culto em Off) and **Daniel Frizzatti** (design and development) to share audio, video and streaming tools for churches.

[cultoemoff.com.br](https://www.cultoemoff.com.br) · [OBS Studio course](https://cultoemoff.com.br/formacoes/culto-ao-vivo-com-excelencia) · [YouTube](https://www.youtube.com/@CultoemOff) · [Instagram](https://www.instagram.com/cultoemoff/)
