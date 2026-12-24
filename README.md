**English** | [Русский](README.ru.md)

# E-DRUM FORGE — Custom DLC Studio

![Single-file HTML](https://img.shields.io/badge/single--file-HTML-e34f26?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-2fe07a?style=flat-square)
![Runs locally](https://img.shields.io/badge/privacy-local%20only-8b5cf6?style=flat-square)

**E-DRUM FORGE** is a single-file, browser-based drum DLC studio. Import a chart or MIDI file, add your audio track, sync the chart to the music in real time, edit notes on a five-lane drum highway, and export a ready-to-play custom DLC folder — all locally in your browser, with no server and no build step.

> **Disclaimer:** E-DRUM FORGE is an unofficial fan-made tool. It is not affiliated with, sponsored by, or endorsed by the Clone Hero project or its authors. Clone Hero is mentioned only to describe the DLC format this studio targets. No game assets are included.

## Screenshots

![Main workspace: drum highway, note editor and mixer](docs/screenshots/main.png)

*Main workspace: five-lane drum highway, parts for all four difficulties, live sync strip and MIDI kit panel.*

![Sync panel: live chart offset controls and audio helpers](docs/screenshots/sync.png)

*Sync panel: live offset in milliseconds or ticks, loop and tap helpers.*

## Features

- **One HTML file, zero dependencies** — the whole product (UI, styles and logic) lives in `E-DRUM FORGE.html`. No build tools, no framework, no backend.
- **Import and create** — drag and drop `.chart` files (e.g. Moonscraper exports), `.mid` files (Guitar Pro MIDI export, drum channel 10 / GM drum map) and audio tracks; a `.txt` file containing `.chart` content can be dropped onto the window as well. You can also create an empty project with a synthesized guide track. No songs are bundled — everything comes from your files.
- **Live sync offset** — move the entire chart against the audio without stopping playback:
  - coarse (±3000 ms) and fine (±120 ms) sliders, jog control and `±1 ms` / `±10 ms` nudges;
  - offset by time (milliseconds) or by grid (ticks), with a tap-to-align helper for the first hit;
  - loop around the first hit, A/B loop, metronome count-in and a ghost view of the original note positions;
  - **Apply** bakes the offset into all four difficulties, sections and Overdrive, so exported files are already aligned.
- **Drum highway and note editor** — five lanes (Kick, Red, Yellow, Blue, Green) with cymbal markers (MIDI 66/67/68), four difficulty parts (Expert, Hard, Medium, Easy), multi-level grid (bars, beats, current snap step and fine subdivisions), note selection, clipboard, sections, Overdrive phrases, tempo map and time signatures. Built-in difficulty reduction and note-checking tools help catch problems before export.
- **Electronic drum kit and MIDI input** — Web MIDI support for USB drum modules, plus keyboard pads (`A S D F G`, `Shift` for cymbals) and recording.
- **Audio and guide track** — play your audio file against a synthesized drum kit driven by the chart; generate a guide track from the project tempo; waveform/peaks display, tap-tempo and first-onset alignment helpers.
- **Writing to disk** — with the File System Access API you can connect a folder next to the HTML file and write the whole project tree there:
  - **Write current project**, **Write all projects**, **Write to ready project** and ZIP export;
  - the project folder name is derived automatically from `Artist - Title` on every save and is renamed non-destructively;
  - autosave to disk, an in-app disk reader, and a structure ZIP that mirrors the same tree.
- **Undo/redo** — 60 snapshots of project state, with buttons in the top bar and in the side rail.
- **Built-in guide** — a Russian-language manual right inside the app, covering sync, MIDI import, disk storage, the `.chart` format, electronic kits and hotkeys.
- **Privacy by design** — your projects, audio and files never leave your computer.

## Quick start

1. Get the file (clone the repository or download `E-DRUM FORGE.html`):

   ```bash
   git clone https://github.com/Revanero/E-DRUM-FORGE.git
   ```

2. Open `E-DRUM FORGE.html` in **Chrome** or **Edge** (desktop).

   For the most reliable experience (disk access, Web MIDI, IndexedDB), serve the folder locally:

   ```bash
   python -m http.server 8765 --bind 127.0.0.1
   ```

   and open `http://127.0.0.1:8765/E-DRUM%20FORGE.html`.

3. Create a new project or drop your `.mid`, `.chart` and audio files onto the window.
4. Sync the chart to the track, edit the notes, check the result in the **Check** tab.
5. Export with **Build DLC** (`.zip`), or connect a folder next to the HTML and write the project to disk.

## Typical workflow

```
Import .mid / .chart + audio
        ↓
Live sync (ms or ticks) → Apply
        ↓
Edit notes / drums / sections / Overdrive
        ↓
Check and compare difficulties
        ↓
Build DLC (.zip) or write to disk folder
        ↓
Copy the "ready project" folder to your game's Songs directory
```

When written to disk, the studio produces a folder tree like this:

```text
E-DRUM FORGE.html
└─ Artist - Title/
   ├─ изначальные материалы/   # original sources and notes
   ├─ готовый проект/          # ready-to-play DLC files
   │  ├─ notes.chart
   │  ├─ song.ini
   │  ├─ song.mp3
   │  └─ album.png
   └─ project.json             # project metadata for the studio
```

The folder name is always derived from the current artist and title at write time, so editing the artist or title renames the folder on the next save. Extra files you put inside the folder are preserved.

## Requirements

- **Desktop Chromium browser** — Chrome or Edge is recommended.
- **File System Access API** (`showDirectoryPicker`) is required for direct writing to a disk folder. If your browser does not provide it, use ZIP export or serve the page over `localhost`.
- **Web MIDI** works in Chrome/Edge over `https` or `localhost`; keyboard pads work everywhere.
- No runtime server, accounts, or external services are required.

## Hotkeys

| Keys | Action | Keys | Action |
| --- | --- | --- | --- |
| `Space` | Play / Pause | `L` | Loop around the first hit |
| `,` `.` | Nudge offset ±1 ms | `Shift+,` / `Shift+.` | Nudge offset ±10 ms |
| `T` | Tap: place the first hit at the playhead | `Ctrl+Enter` | Apply offset |
| `\` | Reset offset | `R` | Record with pads / MIDI |
| `A S D F G` | Drum pads | `Shift` + pad | Cymbal |
| `1 2 3 4` | Select difficulty | `[` `]` | Change grid step |
| `Ctrl+Z` | Undo | `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Del` | Delete selected notes | `Ctrl+S` | Build DLC (.zip) |
| `Ctrl+D` | Write projects to disk | `Home` | Go to start |

Shortcuts are resolved from physical key codes, so they work on both Latin and non-Latin keyboard layouts (for example, Russian).

## Data and privacy

Everything is processed locally in the browser:

- **localStorage** keeps project metadata, notes and sync offsets (key `edrumforge.v4`);
- **IndexedDB** stores audio blobs, covers and original files;
- a connected **disk folder** receives `project.json`, the original materials and the ready DLC tree — files are only ever written to the folder you choose.

There are no analytics, telemetry, uploads or external APIs. **Clear all storage** in the storage panel wipes the studio's local browser data.

## Project structure and development

```text
E-DRUM FORGE.html      # the entire application (HTML + CSS + JS, no build step)
README.md              # English README
README.ru.md           # Russian README
ROADMAP.md             # project status and planned improvements
docs/screenshots/      # screenshots used in the README files
```

- The application is intentionally kept as a single HTML file: edit `E-DRUM FORGE.html`, reload the page, and you are done.
- The UI and in-app guide are in Russian.
- See [ROADMAP.md](ROADMAP.md) for the current project status and planned improvements.
- Browser checks were done with Playwright in Chromium (manual import/export flows, disk writing via OPFS, undo/redo, keyboard layouts, guide navigation).

## Contributing

Issues and pull requests are welcome. Please include:

- your browser and OS;
- steps to reproduce (and a minimal `.mid` / `.chart` sample if relevant);
- expected and actual behaviour.

When contributing code, keep the single-file, no-build architecture and respect the existing UI language (Russian).

## Disclaimer

E-DRUM FORGE is an independent, unofficial project. It is not associated with, sponsored by, or endorsed by Clone Hero or its developers. All game names and trademarks belong to their respective owners. Clone Hero is referenced only to describe the DLC format this tool produces.

---

This application was created with the help of artificial intelligence.
