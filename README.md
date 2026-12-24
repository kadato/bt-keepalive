# ![BT KeepAlive icon](btkeepalive-app/icons/32x32.png) BT KeepAlive

[![CI](https://github.com/kadato/bt-keepalive/actions/workflows/ci.yml/badge.svg)](https://github.com/kadato/bt-keepalive/actions/workflows/ci.yml)
[![GitHub Release](https://img.shields.io/github/v/release/kadato/bt-keepalive)](https://github.com/kadato/bt-keepalive/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Bluetooth headphones on Windows sleep after a few seconds of silence, and the next sound loses its first second. BT KeepAlive plays sound you barely hear so the connection stays open.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/settings-dark.png">
  <img alt="Settings window with brown noise at 2 percent" src="docs/screenshots/settings.png" width="420">
</picture>

## Install

You need Windows 10 or 11. Download the latest build from the [releases page](https://github.com/kadato/bt-keepalive/releases/latest) or use a link below.

| Package | Notes |
|---------|-------|
| [![Installer](https://img.shields.io/badge/Installer-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/kadato/bt-keepalive/releases/latest/download/BTKeepAlive-setup.exe) | Adds a Start menu entry. Recommended. |
| [![Portable ZIP](https://img.shields.io/badge/Portable_ZIP-1F6FEB?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/kadato/bt-keepalive/releases/latest/download/BTKeepAlive-portable.zip) | No install. Unzip and run. |

### Run the installer

1. Download `BTKeepAlive-setup.exe` and run it. It installs to `%LOCALAPPDATA%\Programs\BTKeepAlive\`.
2. Start BT KeepAlive from the Start menu. A tray icon appears.
3. To start the app when Windows starts, open Settings and turn on **Launch at startup**.

### Use the portable ZIP

1. Download `BTKeepAlive-portable.zip`.
2. Unzip `BTKeepAlive.exe` and `WebView2Loader.dll` into the same folder.
3. Run `BTKeepAlive.exe`.

> [!WARNING]
> Keep `WebView2Loader.dll` next to `BTKeepAlive.exe`. The app cannot start without it.

### Install from PowerShell

Run this command to download and run the installer:

```powershell
irm https://raw.githubusercontent.com/kadato/bt-keepalive/main/install.ps1 | iex
```

> [!NOTE]
> SmartScreen may warn that the build is unsigned. Click **More info**, then **Run anyway**.

## Use the app

Left-click the tray icon to open Settings. Right-click it for the menu: **Play or Pause**, **Settings**, **Check for updates**, **Open logs folder**, and **Quit**.

![Blue playing tray icon](docs/screenshots/tray-playing.png) Playing. ![Gray paused tray icon](docs/screenshots/tray-paused.png) Paused.

The Settings window has four cards:

- **Status.** Shows the current sound, output device, and volume. Includes the **Play** or **Pause** button and an update banner when a new version is out.
- **Sound.** Lets you pick one of eight presets: white, pink, brown, blue, violet, or 40, 10, and 6 Hz binaural. The **Pulse** tile switches to pulse mode. Picking a preset switches back to continuous mode.
- **Volume.** Adjusts the volume with a slider, a number box, or quick buttons from 0.1 to 10 percent. The carrier row shows only for binaural presets.
- **System.** Turns launch at startup, play on startup, and update checks on or off. Also holds the version number, update check button, logs button, and reset button.

### Choose continuous or pulse mode

**Continuous** is the default. It plays brown noise at 2 percent, which you usually cannot hear at normal distance.

**Pulse** plays a 1-second sound every 55 seconds and closes the audio stream in between. Pick it when you want almost no sound.

> [!TIP]
> If your headphones still sleep in pulse mode, lower `pulse_interval_sec` in `config.json`.

## Change config and read logs

The app stores its files in `%APPDATA%\BTKeepAlive\`:

- `config.json` stores your settings.
- `app.log` stores app and audio errors.

Before you edit `config.json`, pause the app. The app saves settings on every change, so it can overwrite your edits.

| Key | Default | Where to change it |
|-----|---------|--------------------|
| `preset` | `brown` | **Sound** card |
| `volume` | `0.02` | **Volume** card |
| `carrier_hz` | `200` | Carrier row, binaural presets only |
| `keepalive_mode` | `continuous` | **Sound** card **Pulse** tile |
| `pulse_interval_sec` | `55` | `config.json` only |
| `pulse_duration_sec` | `1` | `config.json` only |
| `pulse_amplitude` | `0.0001` | `config.json` only |
| `autoplay` | `true` | **System** card **Play on startup** toggle |
| `launch_at_startup` | `false` | **System** card |
| `playing` | `true` | **Status** card **Play** or **Pause** button |
| `check_for_updates` | `true` | **System** card |

## Fix common problems

- **No sound or the app closes on start.** Check your default playback device in Windows sound settings, then read `app.log`.
- **Two icons or an "already running" message.** Right-click the tray icon and click **Quit**.
- **The startup toggle fails.** Run the app as a normal user, not as admin. Then read `app.log`.
- **Antivirus blocks the app.** Add the install folder to your antivirus allowlist.

See past changes in [CHANGELOG.md](CHANGELOG.md). Report bugs on the [issue tracker](https://github.com/kadato/bt-keepalive/issues).
