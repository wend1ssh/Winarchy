$readme = @'
# Winarchy

Just a little personal project — one of my first! This is an **Omarchy-inspired** top bar for Windows built with [Zebar](https://github.com) using the **Harbordark** color scheme (`#1B1B1B`, `#EC6625`, `#B4A582`).

I wanted something clean, lightweight, and **100% offline** with zero external CDN dependencies.

## Features
* **WINARCHY Launcher:** Click `WINARCHY` to open a searchable dropdown of your installed Windows Start Menu apps plus quick system commands (`Terminal`, `Task Manager`, `File Explorer`, `Settings`, `Lock`, `Sleep`, `Restart`, `Shutdown`).
* **Windows-Style Volume Flyout:** Click `vol` to open a volume slider with mute/restore memory (remembers your exact previous volume), or scroll anywhere on `vol` / the popup to adjust volume in `±4%` steps.
* **Virtual Desktop Switcher (`1` `2` `3`):** Click to jump between Windows virtual desktops.
* **Quick Toggles & Live Stats:**
  * `idle` — Toggle Windows sleep prevention (`on` / `off`).
  * `media` — Displays currently playing track (or system uptime when idle) with click-to-play/pause.
  * `bt` — Live Bluetooth radio status; click to open Bluetooth settings.
  * `power` — Displays your active Windows power plan; click to cycle (`bal` / `perf` / `save`).
  * `net`, `mem`, `cpu` — Real-time network status, RAM usage, and CPU load.

## Installation
1. Install [Zebar v3](https://github.com/glzr-io/zebar).
2. Download this repository (or clone it) into your Zebar folder:
   ```powershell
   git clone https://github.com "\$env:USERPROFILE\.glzr\zebar\winarchy"
   ```
3. Restart Zebar (or right-click the Zebar tray icon -> **winarchy** -> **top-bar** -> **default**).

## Credits & License
* Built for [Zebar](https://github.com/glzr-io/zebar) (GPL-3.0).
* Inspired by Omarchy & the Harbordark palette.
'@
[System.IO.File]::WriteAllText("$env:USERPROFILE\.glzr\zebar\winarchy\README.md", $readme, (New-Object System.Text.UTF8Encoding($false)))
