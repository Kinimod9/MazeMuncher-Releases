<p align="right">
  <a href="README.md"><img src="./assets/lang-en.svg" alt="English" width="88" height="26"></a>&nbsp;<a href="README.de.md"><img src="./assets/lang-de-active.svg" alt="Deutsch" width="92" height="26"></a>
</p>

<div align="center">

<img src="./assets/banner.svg" alt="Maze Muncher — Retro-Arcade-Labyrinthspiel in reinem Rust" width="100%">

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/Kinimod9/MazeMuncher-Releases?style=flat-square&label=release&labelColor=161b22&color=1f6feb" alt="Aktuelles Release" height="26"></a>&nbsp;&nbsp;<img src="./assets/badge-win.svg" alt="Windows 10 / 11" width="136" height="26">&nbsp;&nbsp;<img src="./assets/badge-audio.svg" alt="Synth Retro SFX" width="138" height="26">&nbsp;&nbsp;<a href="LICENSE"><img src="./assets/badge-license.svg" alt="MIT-Lizenz" width="107" height="26"></a>
</p>

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher.exe"><img src="./assets/btn-download.svg" alt="Download latest (.exe)" width="214" height="38"></a><br>
  <sub><a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Windows-x64.zip">Windows Portable (.zip)</a> · <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Android.apk"><strong>Android (.apk)</strong></a> · <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases">Alle Releases</a> · <a href="#steuerung-windows">Steuerung</a></sub>
</p>

</div>

<p align="center">
  <img src="./assets/screenshot-menu.png" alt="Maze Muncher Startmenü" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-gameplay.png" alt="Classic 1980 Neon-Labyrinth im Spiel" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-twin-tunnels.png" alt="Twin Tunnels im Frightened-Modus" width="270">
</p>

> Offizielle Binary-Releases für **Maze Muncher** (Windows x64 & Android – kein Quellcode in diesem Repository).

## Funktionen

- **Zwei Regelsätze (`ORIGINAL` vs. `ARCADE+`):** Klassische Arcade-Regeln oder **ARCADE+** mit Chomp-Flow-Kombos (`×1`–`×4`), zufällig spawnenden Power-Ups (**Frost**, **Turbo-Magnet**, **Schild**) und Level-Mutatoren alle 3 Level (*Dunkelheit*, *Tempo-Rausch*, *Dauerjagd*).
- **6 Labyrinth-Modi (`1`–`6`):** 4 handgefertigte symmetrische Labyrinthe (*Classic 1980*, *Twin Tunnels*, *Neon Fortress*, *Emerald Maze*), **Random Maze (`5`)** und **Daily Maze (`6`)** mit täglichem Datums-Seed (`YYYY-MM-DD`).
- **Solo, 2P-Koop & 2P-Duell (`MUNCH RACE`):** Lokaler 2-Spieler-Koop mit **High-Five-Revive** oder direktes **2P-Duell** an einer Tastatur.
- **4 Schwierigkeitsgrade + Top-5-Highscores:** *Leicht*, *Klassisch*, *Schwer* und *Unmöglich* mit 3-Buchstaben-Arcade-Initialen.
- **Retro-Arcade-Hybrid-Grafik & Synth-Audio:** Abgerundete Neon-Wände, umschaltbare CRT-Scanlines (`C`), Live-KI-Overlay (`T`), Power-Pellet-Zeitbalken und 100 % synthetisierte 2-Kanal-Chiptune-Sounds.

## Steuerung (Windows)

| Taste | Aktion |
| :--- | :--- |
| `Pfeiltasten` / `WASD` | Steuern (Solo: beides; 2P: P1 = Pfeile, P2 = WASD) |
| `Enter` / `Leertaste` | Spiel starten / bestätigen |
| `1` – `6` | Labyrinth im Menü wählen (`5` = Random, `6` = Daily Maze) |
| `P` / `Esc` | Pause / Zurück |
| `M` / `+` / `-` | Stummschalten oder Lautstärke regeln |
| `T` | Live-Geister-KI-Zielanzeige umschalten |
| `C` | CRT-Scanlines & Vignette umschalten |
| `R` | Schneller Neustart |
| `F11` | Vollbild umschalten |

## Schnellstart

1. Lade [`MazeMuncher.exe`](https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher.exe) herunter (keine Installation nötig).
2. Einfach per Doppelklick starten – Highscores werden automatisch neben der `.exe` in `highscores.json` gespeichert.
