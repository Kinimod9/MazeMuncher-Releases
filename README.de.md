<p align="right">
  <a href="README.md"><img src="./assets/lang-en.svg" alt="English" width="88" height="26"></a>&nbsp;<a href="README.de.md"><img src="./assets/lang-de-active.svg" alt="Deutsch" width="92" height="26"></a>
</p>

<div align="center">

<img src="./assets/banner.svg" alt="Maze Muncher — Retro-Arcade-Labyrinthspiel für Windows &amp; Android" width="100%">

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/Kinimod9/MazeMuncher-Releases?style=flat-square&label=release&labelColor=161b22&color=1f6feb" alt="Aktuelles Release" height="26"></a>&nbsp;&nbsp;<img src="./assets/badge-win.svg" alt="Windows 10 / 11" width="136" height="26">&nbsp;&nbsp;<img src="./assets/badge-android.svg" alt="Android 5.0+" width="116" height="26">&nbsp;&nbsp;<img src="./assets/badge-audio.svg" alt="Synth Retro SFX" width="138" height="26">&nbsp;&nbsp;<a href="LICENSE"><img src="./assets/badge-license.svg" alt="MIT-Lizenz" width="107" height="26"></a>
</p>

<p>
  <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher.exe"><img src="./assets/btn-download-win.svg" alt="Download Windows (.exe)" width="226" height="40"></a>&nbsp;&nbsp;&nbsp;<a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Android.apk"><img src="./assets/btn-download-android.svg" alt="Download Android (.apk)" width="226" height="40"></a><br>
  <sub><a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Windows-x64.zip">Windows Portable (.zip)</a> · <a href="#installation">Installation</a> · <a href="#labyrinthe--schwierigkeitsgrade">Labyrinthe &amp; Modi</a> · <a href="#steuerung">Steuerung</a> · <a href="https://github.com/Kinimod9/MazeMuncher-Releases/releases">Alle Releases</a></sub>
</p>

</div>

<p align="center">
  <img src="./assets/screenshot-menu.png" alt="Maze Muncher Startmenü mit Live-Minimap" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-gameplay.png" alt="Classic 1980 Neon-Labyrinth im Spiel" width="270">&nbsp;&nbsp;<img src="./assets/screenshot-twin-tunnels.png" alt="Twin Tunnels im Frightened-Modus" width="270">
</p>

> Offizielle Binary-Releases für **Maze Muncher** (Windows x64 &amp; Android – kein Quellcode in diesem Repository).

## Funktionen

- **Zwei Regelsätze (`ORIGINAL` vs. `ARCADE+`):** Spiele **ORIGINAL** 100 % klassisch-puristisch – oder wechsle auf **ARCADE+** für Chomp-Flow-Kombos (`×1`–`×4` mit steigender Waka-Tonhöhe), zufällig spawnende Power-Ups (**Frost**, **Turbo-Magnet**, **Schild**) und Level-Mutatoren alle 3 Level (*Dunkelheit* mit Neon-Lichtkegel, *Tempo-Rausch*, *Dauerjagd*).
- **6 Labyrinth-Modi (`1`–`6`):** 4 handgefertigte symmetrische Labyrinthe (*Classic 1980*, *Twin Tunnels*, *Neon Fortress*, *Emerald Maze*), **Random Maze (`5`)** und **Daily Maze (`6`)** mit datumsbasiertem Tages-Seed (`YYYY-MM-DD`).
- **Solo, 2P-Koop & 2P-Duell (`MUNCH RACE`):** Spiele allein, im lokalen 2P-Koop mit **High-Five-Revive** (lauf über das Revive-Signal deines Partners für eine kostenlose Sofort-Rettung!) oder gegeneinander im **2P-Duell** unter Windows.
- **4 Schwierigkeitsgrade + Top-5-Highscores:** *Leicht*, *Klassisch*, *Schwer* und *Unmöglich* mit 3-Buchstaben-Arcade-Initialen und Level-Abschluss-Statistik.
- **Weiches 45°-Pre-Cornering & Input-Buffering:** Kurveneingaben an Kreuzungen lenken flüssig und reaktionsschnell ein, ohne an Wänden hängen zu bleiben.
- **Retro-Arcade-Hybrid-Grafik & Synth-Audio:** Abgerundete Doppel-Neon-Wände, umschaltbare CRT-Scanlines (`C`), Live-KI-Overlay (`T`), Power-Pellet-Zeitbalken und 100 % synthetisierte Chiptune-Sounds (ohne externe Audiodateien).
- **Native Android-App (`.apk`):** Volle 60-FPS-Mobilversion mit Wisch-Steuerung, On-Screen-D-Pad, synthetisiertem `AudioTrack`-Sound sowie allen 6 Labyrinthen &amp; Regelsätzen.

## Labyrinthe &amp; Schwierigkeitsgrade

### Handgefertigte &amp; Prozedurale Labyrinthe

| # | Labyrinth | Farbschema | Besonderheit |
| :--- | :--- | :--- | :--- |
| `1` | **Classic 1980** | Kobaltblau | Klassisches symmetrisches Arcade-Layout mit mittlerem Warp-Tunnel |
| `2` | **Twin Tunnels** | Neon-Pink | Doppelte Warp-Tunnel und offene obere/untere Rundwege |
| `3` | **Neon Fortress** | Electric Cyan | Schneller Außenring rund um eine innere Festung |
| `4` | **Emerald Maze** | Smaragdgrün | Verschachtelte Zickzack-Kreuzungen und doppelte äußere Warp-Gassen |
| `5` | **Random Maze** | Wechselnd | Prozedural generiert, garantiert symmetrisch &amp; sackgassenfrei |
| `6` | **Daily Maze** | Arcade-Gold | Weltweit dasselbe tägliche Zufalls-Labyrinth (`YYYY-MM-DD`) |

### Schwierigkeitsgrade

| Stufe | Leben | Extra-Leben (10k) | Geister-Tempo | Power-Dauer (L1) | Spielgefühl |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Leicht** | `5` | Ja | `0.78×` | `9.0 s` | Entspanntes Tempo, lange Power-Pellets, großzügige Scatter-Pausen |
| **Klassisch** | `3` | Ja | `0.98×` | `6.0 s` | Klassische 1980er Arcade-Balance |
| **Schwer** | `2` | Ja | `1.06×` | `3.6 s` | Schnelle Geister, kurze Verschnaufpausen, knappe Fluchtwege |
| **Unmöglich** | `1` | Nein | `1.14×` | `2.2 s` | 1-Leben-Herausforderung mit gnadenloser Jagd |

### Geister-Persönlichkeiten

| Geist | Farbe | Ziel-Verhalten |
| :--- | :--- | :--- |
| **Blaze** | Rot | Verfolgt direkt das aktuelle Spielerfeld; erhält zwei Temposchübe bei wenigen Restpunkten |
| **Roxy** | Pink | Legt einen Hinterhalt 4 Felder vor der aktuellen Blickrichtung |
| **Bolt** | Cyan | Flankiert über den verdoppelten Vektor von Blaze zu 2 Feldern vor dem Spieler |
| **Orbit** | Orange | Jagt aus der Distanz (&gt; 8 Felder) und weicht im Nahbereich in die untere linke Ecke zurück |

## Steuerung

### Windows (Tastatur)

| Taste | Aktion |
| :--- | :--- |
| `Pfeiltasten` / `WASD` | Steuern (Solo: beides; 2P: P1 = Pfeile, P2 = WASD) / Menü navigieren |
| `Enter` / `Leertaste` | Spiel starten / Auswahl bestätigen / Initialen speichern |
| `1` – `6` | Start-Labyrinth direkt im Menü wählen (`5` = Random, `6` = Daily Maze) |
| `P` / `Esc` | Pause / Zurück |
| `M` / `+` / `-` | Ton stummschalten oder Lautstärke regeln |
| `T` | Live-Geister-KI-Zielanzeige umschalten |
| `C` | CRT-Scanlines &amp; Vignette umschalten |
| `R` | Schneller Neustart |
| `F11` | Rahmenloses Vollbild umschalten |

### Android (Touch)
- **Wischen** überall auf dem Spielfeld **oder** das **On-Screen-D-Pad (`▲ ▼ ◄ ►`)** unter dem Labyrinth nutzen.
- Schnell-Buttons in den unteren Ecken für **Pause**, **Ton**, **KI-Overlay** und **CRT**.

## Installation

### Windows 10 / 11 (x64)
1. Oben auf **Download Windows (.exe)** klicken (oder [`MazeMuncher-Windows-x64.zip`](https://github.com/Kinimod9/MazeMuncher-Releases/releases/latest/download/MazeMuncher-Windows-x64.zip) herunterladen).
2. `MazeMuncher.exe` per Doppelklick starten – keine Installation und keine Admin-Rechte nötig. Highscores werden automatisch in `highscores.json` gespeichert.

### Android (ab 5.0)
1. Auf dem Handy oben auf **Download Android (.apk)** tippen.
2. `MazeMuncher-Android.apk` öffnen und bei Bedarf *Aus unbekannten Quellen installieren* bestätigen.

## Lizenz

MIT — siehe [LICENSE](LICENSE).
