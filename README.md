# CYBER//VEX — Mobile Tactical HUD

A lightweight, touch-friendly Roblox HUD built for mobile devices with a draggable floating logo, debounced panel open/close controls, auto-refreshing teammate detection, and a three-tab layout (`COMBAT`, `VISUALS`, `SYSTEM`).

---

## Features

* **COMBAT**
  * **Aimbot Snap & Smooth Aim:** Toggle target snapping and adjustable camera smoothing toward targets inside the active FOV radius.
  * **Target Part Selector:** Switch between `HEAD` and `TORSO` priority.
  * **FOV Circle & Radius Presets:** Toggle an on-screen FOV circle and cycle through radius presets (`120`, `240`, `360`).
  * **Team Choose (`AUTO` / `MANUAL` / `CLR`):** Automatically captures nearby/same-team players within a configurable stud window and refreshes on character spawn/respawn, or lets you pick/clear teammates manually.
* **VISUALS**
  * **Skeleton ESP & Info ESP:** Toggle bone line overlays and player info tags (name, health, and distance in studs).
  * **Hacker Detection & Auto-Report:** Flags abnormal movement speed/displacement and optionally submits reports, with a button to clear flags.
  * **Crosshair Styles & Color Cycle:** Cycle through `OFF`, `DOT`, `CROSS`, `RING`, and `T-SHAPE` crosshairs, and toggle smooth palette color cycling.
* **SYSTEM**
  * **Optimise Lag:** Adjusts FPS cap and reduces visual/lighting/effect overhead, restoring saved settings when toggled off.
  * **Panel Size Presets:** Cycle between `COMPACT`, `MED`, and `LARGE` panel sizes.
  * **YT Mode:** Hides HUD overlays/crosshairs/FOV for clean recording; swipe with 3+ fingers to restore.
  * **Reset Defaults & Unload HUD:** Restore default configuration values or cleanly disconnect signals and destroy the GUI.

---

## Loader (`loadstring`)

```lua
loadstring(game:HttpGet("[https://raw.githubusercontent.com/Adhil11cheq/cybervex/refs/heads/main/main.lua.txt](https://raw.githubusercontent.com/Adhil11cheq/cybervex/refs/heads/main/main.lua.txt)"))()
