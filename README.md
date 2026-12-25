<p align="right">
  <a href="README.md"><img src="./assets/lang-en-active.svg" alt="English" width="88" height="26"></a>&nbsp;<a href="README.de.md"><img src="./assets/lang-de.svg" alt="Deutsch" width="92" height="26"></a>
</p>

<div align="center">

<img src="./assets/banner.svg" alt="Maze Muncher — Retro arcade maze-chaser for Windows &amp; Android" width="100%">

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/Kinimod9/MazeMuncher-Releases?style=flat-square&label=release&labelColor=161b22&color=1f6feb" alt="Latest release" height="26"></a>&nbsp;&nbsp;<img src="./assets/badge-win.svg" alt="Windows 10 / 11" width="136" height="26">&nbsp;&nbsp;<img src="./assets/badge-android.svg" alt="Android 5.0+" width="116" height="26">&nbsp;&nbsp;<img src="./assets/badge-audio.svg" alt="Synth Retro SFX" width="138" height="26">&nbsp;&nbsp;<a href="LICENSE"><img src="./assets/badge-license.svg" alt="MIT License" width="107" height="26"></a>
</p>

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher.exe"><img src="./assets/btn-download-win.svg" alt="Download Windows (.exe)" width="226" height="40"></a>&nbsp;&nbsp;&nbsp;<a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Android.apk"><img src="./assets/btn-download-android.svg" alt="Download Android (.apk)" width="226" height="40"></a><br>
  <sub><a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Windows-x64.zip">Windows Portable (.zip)</a> · <a href="#installation">Installation</a> · <a href="#mazes--difficulties">Mazes &amp; Modes</a> · <a href="#controls">Controls</a> · <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases">All Releases</a></sub>
</p>

</div>

<p align="center">
  <img src="./assets/screenshot-menu.png" alt="Maze Muncher start menu with live minimap" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-gameplay.png" alt="Classic 1980 neon maze gameplay" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-twin-tunnels.png" alt="Twin Tunnels maze in frightened mode" width="270">
</p>

> Official binary releases for **Maze Muncher** (Windows x64 &amp; Android — no source code in this repository).

## Key Features

- **Two Rulesets (`ORIGINAL` vs `ARCADE+`):** keep **ORIGINAL** 100% pure classic arcade, or switch to **ARCADE+** for Chomp-Flow combos (`×1`–`×4` with rising Waka pitch), random-tile tactical power-ups (**Frost**, **Turbo-Magnet**, **Shield**), and level mutators every 3 levels (*Darkness* neon spotlight, *Speed Rush*, *Relentless Chase*).
- **6 Maze Modes (`1`–`6`):** 4 handcrafted symmetrical mazes (*Classic 1980*, *Twin Tunnels*, *Neon Fortress*, *Emerald Maze*), **Random Maze (`5`)**, and **Daily Maze (`6`)** with a deterministic date-derived seed (`YYYY-MM-DD`).
- **Solo, 2P Co-op & 2P Versus (`MUNCH RACE`):** play solo, team up in local 2P Co-op with **High-Five Revive** (run over your fallen partner's revive beacon for a free rescue!), or compete head-to-head in **2P Duell** on Windows.
- **4 Difficulties + Top-5 Highscores:** *Leicht*, *Klassisch*, *Schwer*, and *Unmöglich* with persistent 3-letter arcade initials and post-level stats.
- **Smooth 45° pre-cornering & input buffering:** turns pressed around intersections glide cleanly into corridors without wall snagging.
- **Retro-Arcade Hybrid Graphics & Synthesized Audio:** rounded double-line neon walls, toggleable CRT scanlines (`C`), live Ghost AI overlay (`T`), power-pellet countdown bar, and 100% synthesized chiptune SFX (no external audio files).
- **Native Android App (`.apk`):** full 60 FPS mobile edition with swipe gestures, tactile on-screen D-pad, synthesized `AudioTrack` SFX, and all 6 mazes &amp; rulesets.

## Mazes &amp; Difficulties

### Handcrafted &amp; Procedural Mazes

| # | Maze | Theme | Highlight |
| :--- | :--- | :--- | :--- |
| `1` | **Classic 1980** | Cobalt Blue | Classic symmetrical arcade layout with center warp tunnel |
| `2` | **Twin Tunnels** | Neon Pink | Dual warp tunnels and wide open upper/lower loops |
| `3` | **Neon Fortress** | Electric Cyan | High-speed outer ring surrounding a central fortress |
| `4` | **Emerald Maze** | Emerald Green | Interlocking zig-zag junctions and dual outer warp lanes |
| `5` | **Random Maze** | Rotating Neon | Procedurally generated, guaranteed symmetrical &amp; dead-end-free |
| `6` | **Daily Maze** | Arcade Gold | Same deterministic procedural maze worldwide each day (`YYYY-MM-DD`) |

### Difficulty Modes

| Mode | Lives | Extra Life (10k) | Ghost Speed | Frightened (L1) | Character |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Leicht** | `5` | Yes | `0.78×` | `9.0 s` | Relaxed pace, long power pellets, generous scatter waves |
| **Klassisch** | `3` | Yes | `0.98×` | `6.0 s` | Authentic 1980s arcade balance |
| **Schwer** | `2` | Yes | `1.06×` | `3.6 s` | Fast ghosts, short scatter phases, tight escapes |
| **Unmöglich** | `1` | No | `1.14×` | `2.2 s` | One-life gauntlet with relentless pursuit |

### Ghost AI Personalities

| Ghost | Color | Targeting Behavior |
| :--- | :--- | :--- |
| **Blaze** | Red | Chases the player's exact tile; gains two speed-boost stages when few dots remain |
| **Roxy** | Pink | Ambushes 4 tiles ahead of the player's current facing direction |
| **Bolt** | Cyan | Flanks using the doubled vector from Blaze through 2 tiles ahead of the player |
| **Orbit** | Orange | Pursues from afar (&gt; 8 tiles) and retreats to the bottom-left corner when close |

## Controls

### Windows (Keyboard)

| Key | Action |
| :--- | :--- |
| `Arrow Keys` / `WASD` | Move (Solo: both; 2P: P1 = Arrows, P2 = WASD) / navigate menus |
| `Enter` / `Space` | Start game / confirm selection / save initials |
| `1` – `6` | Select starting maze directly in the menu (`5` = Random, `6` = Daily Maze) |
| `P` / `Esc` | Pause / back |
| `M` / `+` / `-` | Mute or adjust synthesized audio volume |
| `T` | Toggle live Ghost AI target overlay |
| `C` | Toggle CRT scanlines &amp; vignette |
| `R` | Quick restart |
| `F11` | Toggle borderless fullscreen |

### Android (Touch)
- **Swipe** anywhere on the maze **or** use the **on-screen D-pad (`▲ ▼ ◄ ►`)** below the maze.
- Quick toggle buttons at the bottom corners for **Pause**, **Audio**, **AI Overlay**, and **CRT**.

## Installation

### Windows 10 / 11 (x64)
1. Click **Download Windows (.exe)** above (or grab [`MazeMuncher-Windows-x64.zip`](https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Windows-x64.zip)).
2. Double-click `MazeMuncher.exe` to play — standalone executable, no installation or admin rights required. Highscores are saved automatically in `highscores.json`.

### Android (5.0+)
1. Click **Download Android (.apk)** above on your Android device.
2. Open `MazeMuncher-Android.apk` and confirm *Install from unknown sources* if prompted.

## License

MIT — see [LICENSE](LICENSE).
