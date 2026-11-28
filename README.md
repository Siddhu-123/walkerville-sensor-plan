<a id="readme-top"></a>

<div align="center">

<h1>Walkerville Sensor Plan</h1>

<p><b>A guided, 15-scene walk-through of where to place sensors on Walkerville's sewer network.</b><br/>
Built for Capstone PG-S2-22 with SA Water and Adelaide University. Every figure is checked against saved Simulation 4 exports.</p>

<p>
  <a href="https://siddhu-123.github.io/walkerville-sensor-plan/demo.html"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![MapLibre GL JS](https://img.shields.io/badge/MapLibre-73A8E8?logo=openstreetmap&logoColor=white) ![Web](https://img.shields.io/badge/platform-web-blue) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

</div>

<p align="center"><img src="docs/screenshots/demo-start.jpg" alt="Opening screen of the Walkerville guided sensor-placement deck" width="900" /></p>

## Highlights

- **One map, no reloads.** A single canvas stage and camera move between 15 scenes, from top view to tilted 3D.
- **Numbers tied to source.** `demo/tools/check_facts.py` requires every numeric value in the fact tables to appear in the saved Simulation 4 exports.
- **Generated, checked data.** `demo/tools/build_sim4_regions.py` rebuilds the region file, and the check compares it byte for byte.
- **No build step.** Vanilla JavaScript and a vendored MapLibre GL JS run from any static server.
- **Keyboard, wheel and touch.** The same deck is driven by arrow keys, mouse wheel, swipe, progress bar and full screen.

## Features

### The guided deck

- **Welcome plus 14 scenes.** One Walkerville map, with camera moves between scenes.
- **The full argument.** Region triage, a staged sensor ladder, sensor-type comparison and held-out case charts.
- **Explore the network.** Clickable manholes, citation tags and detail cards over a bundled basemap.
- **Controls for every input.** Keyboard, mouse wheel, swipe, progress bar and full-screen controls.

### Data and checks

- **Source-checked numbers.** Python checks cover numeric facts, scene structure and writing rules.
- **Separate client presentation.** `cloud-run/presentation/` holds a story page and a detailed deck.

## How it works

```mermaid
flowchart LR
  A["Saved Simulation 4 exports"] --> B["build_sim4_regions.py"]
  B --> C["sim4-regions.js"]
  D["sim4-facts.js"] --> E["scenes.js templates"]
  C --> F["engine.js"]
  E --> F
  G["MapLibre basemap"] --> F
  F --> H["Canvas render and camera"]
  H --> I["Guided 15-scene deck"]
```

The deck uses Simulation 4 from `gravity-sewer-osp main @ 10e6852`, saved under `demo/notes/sim4_source/`. Scene numbers are `{{tokens}}` resolved from `demo/sim4-facts.js`. Region membership, triage and baseline surcharge locations come from the generated `demo/sim4-regions.js`, built by `demo/tools/build_sim4_regions.py` from the saved exports. The "Open the simulation tool" link opens the [Simulation 4 workbench](https://abrahampaulj.github.io/gravity-sewer-osp/simulation4/index.html).

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Guided deck: welcome plus 14 scenes | ✅ Done | Scene order is pinned by the check script |
| Region generator and numeric fact checks | ✅ Done | Generated file is compared byte for byte |
| Client story page and detailed deck | ✅ Done | `cloud-run/presentation/` |
| Wet-weather level records and model calibration | ⏳ Planned | Needed to choose one or five sensors and to test the assumed rules |

## Quick start

Prerequisites: Python 3. Node.js and zsh are needed only for the checks.

### Run the deck

1. Start a static server from the repository root:

   ```sh
   python3 -m http.server 8766
   ```

2. Open http://localhost:8766/demo.html.
3. Click **Start** or press the right arrow key to walk through the scenes.

The GitHub Pages link serves `main`. Local changes appear there after they reach `main` and Pages publishes them.

### Run the checks

The full gate needs Python 3, Node.js and zsh. From the repository root:

```sh
zsh demo/notes/check_deck.sh
```

This runs JavaScript syntax checks and `python3 demo/tools/check_facts.py`, requires exactly 15 scene objects (welcome plus 14), and checks writing rules, team names and limitations copy. It does not test browser layout or interactions.

To check the data alone:

```sh
python3 demo/tools/check_facts.py
```

The facts check requires every numeric value in `facts`, `curves`, `budget_compare` and `holdout_k5`, including numbers inside strings, to appear in the saved source exports. It allows percent/fraction conversion rounded to whole percent and equivalent money formats. Derived exceptions must be listed with a reason in the script's `ALLOW` mapping. This checks that numbers appear in the source; it does not verify their meaning in each claim.

The check also runs the region generator in a temporary directory and compares its output byte for byte with `demo/sim4-regions.js`, leaving the tracked file untouched. To regenerate that file intentionally:

```sh
python3 demo/tools/build_sim4_regions.py
```

## Project structure

<details>
<summary><b>Project structure</b></summary>

```text
.
├── demo.html                 # Page shell, map and sidebar
├── demo/
│   ├── scenes.js             # Welcome page and 14 scenes
│   ├── engine.js             # Map rendering, charts and controls
│   ├── sim4-facts.js         # Numeric facts and chart series
│   ├── sim4-regions.js       # Generated regions and triage
│   ├── sources.js            # Citations and detail cards
│   ├── tools/                # Region generator and fact checker
│   └── notes/                # Saved Sim 4 exports and specs
├── cloud-run/presentation/   # Story page and detailed client deck
└── vendor/                   # Bundled MapLibre GL JS
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Browser | Vanilla JavaScript; no build step or package install |
| Map | MapLibre GL JS, vendored in `vendor/`, over an OpenStreetMap/CARTO basemap |
| Server and checks | Python 3 for the static server, data checks and region generation |
| Check runner | Node.js for syntax and scene checks, driven by a zsh script |
| Hosting | GitHub Pages for the live demo |

## Scenes

The welcome page is followed by 14 scenes in four acts.

| Scene (`#id`) | Topic |
|---|---|
| `brief` | What the project brief asks |
| `problem` | Wet weather fills pipes before new homes |
| `built` | The four pieces of work behind the recommendation |
| `method` | Equal-home regions and staged sensor placement |
| `regions` | Which regions to monitor, watch or leave |
| `sensors` | One level sensor for design wet, five for wetter weather |
| `type` | Level sensors against float switches |
| `holdup` | Performance on unseen weather and regions |
| `answer` | The three questions in the brief, answered |
| `close` | Start with Sensor 1 in R3, then grow to five |
| `cost` | What each budget buys |
| `deliver` | Project deliverables and where they sit |
| `handover` | Files and tools the next team receives |
| `assumed` | Assumptions, limitations and next work |

## Results

- Seven manholes surcharge today on a design wet day. 2041 growth newly surcharges no manhole. The model's 11 region-weather overload pairs all occur in wetter cases.
- Eight equal-home regions hold 233 to 418 homes each; R9 is the overlapping Walkerville Terrace corridor. The method is adapted from Kim et al. (2022). Triage says monitor R3 and R7, watch R1, R4 and R9, and leave R2, R5, R6 and R8. Only R5 keeps room in all seven wet cases.
- At the assumed 10 mm rise rule, one level sensor sees all 16 design wet growth runs. The five-sensor plan sees 94% on average and 81% in the worst wet case. At 25 mm, those figures fall to 45% and 36%.
- With five sensors, coverage is 77% on unseen weather and 76% on an unseen region. R9 overlaps other regions, so the unseen-region result is a little generous.
- Floats alone reach 35% average and 0% worst coverage. At a $75k budget, a mix of 2 level sensors and 6 floats costs $56k and reaches 62% worst coverage, against 44% for 3 level sensors.

These are uncalibrated model results. Rise rules, the pipe limit, float height and prices are assumed. Wet-weather level records are needed to decide between one sensor and five. The model does not include long-term sensor failures. The 485-home planning anchor comes from the Simulation 4 export; the underlying projection source is still needed.

## Controls

| Action | How |
|---|---|
| Next or previous scene | Arrow keys, Page Up/Down, Space, mouse wheel, swipe, or sidebar arrows |
| First or last scene | Home or End |
| Jump to a section | Click a progress bar segment |
| Open a scene directly | Add its ID to the address, for example `demo.html#sensors` |
| Full screen | `F` |
| Light or dark theme | `T`, or the theme button |
| Manhole details | Click a manhole on the map |
| Sources and detail | Citation tags and `i` buttons |

## Credits

Adelaide University, Capstone PG-S2-22, with SA Water (Vineeth Maruvada and Adel) and academic supervisor Karamjit Kaur. Student team: Abraham Paul Jaison, Ashis Jose Kalathil, Rijoy John, B S Siddhartha and Wimukthi Rajapaksha.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
