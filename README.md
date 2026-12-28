# Egg Heist Helper

An Egg Heist companion overlay for **Aniimo**, written in C# (WPF, .NET 9).

![Version](https://img.shields.io/badge/version-1.0.0.3--Preview-blue)
![Platform](https://img.shields.io/badge/platform-Windows_10/11-lightgrey)
![Price](https://img.shields.io/badge/price-Free-brightgreen)

**[Thai](./README.th.md) | [English](./README.md)**

It shows the whole Lost Sanctum layout, including rooms still under fog, every egg-nest
spot, the key rooms and their doors, the Limited-Time Challenge room and loot, and tracks
where you are. Outside the Sanctum it shows the island, with its Sanctum entrances and the
possible Egg Boat spots.

> Unofficial fan tool, not affiliated with or endorsed by Pawprint Studio. Map art, icons
> and game terms come from the game's own files and belong to their owners.

## Requirements

- Windows 10 / 11 (x64)
- Aniimo in **Borderless** or **Windowed** mode, with HDR off

### Installation
1. Download the [latest release](https://github.com/natsuki-zuki/EggHeistHelper/releases/latest)
2. Extract to a folder of your choice
3. Run `EggHeistHelper.exe`

## Use

Egg Heist Helper runs in the system tray. Double-click the tray icon to open **Settings**.
The tray menu also has **Position mini map…**, **Difficulty**, **New run**, **Open log
folder** and **Exit**.

- **Difficulty:** open the Egg Heist party screen once. The difficulty is read from it
  automatically, or you can set it by hand.
- **Layout:** detected from the minimap colours and the game's own log as you go in. Opening
  the full map identifies it at once.
- **Full-map overlay:** with the in-game map open (M), hold the overlay key (default
  **Left Ctrl**, or a mouse side button, or a controller button) to line the whole layout
  up on the game's map.
- **On-screen map:** with the map closed, a live map follows you. Choose a corner map, a
  round minimap, a radar, a compass strip or a see-through (Diablo-style) view. In
  placement mode, drag the map to move it and pull a corner to resize it. Hold the overlay
  key with the map closed for a big zoom map.
- **Markers:** toggle doors, nests, keys, challenges, altars and chest tiers.
- **Notifications:** small notices in the top-right corner when the difficulty or the
  Sanctum is found.
- **Live map in a browser:** open `http://localhost:47615/` on the same PC (or another
  device on the same network when allowed) to see the whole map with zoom, pan, fit and
  follow.
- **Layout browser:** every Lost Sanctum layout in the Settings window.

## Languages

The app speaks the 13 languages the game ships: English, 简体中文, 繁體中文, 한국어, 日本語,
Tiếng Việt, Русский, Deutsch, Français, Español, Português, Bahasa Indonesia and ไทย. By
default it follows the game's own language setting and can be set separately from the
game.

## Fair play

- It only **looks at screen pixels**, like a screenshot tool. It never reads or writes the
  game's memory, never injects anything, and never changes the game's files.
- It can read the game's own text log (`Player.log`) to know when you enter or leave the
  Sanctum. That is read-only and can be turned off.
- The overlay is click-through and never takes focus from the game.

## Files

Settings and logs are in `%LocalAppData%\EggHeistHelper` (`settings.json`, `log.txt`).
Use **Open log folder** in the tray menu to find them.
