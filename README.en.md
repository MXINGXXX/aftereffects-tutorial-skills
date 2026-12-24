<div align="center">

# After Effects Tutorial Skills

**Pixel-verified Adobe After Effects workflow Skills for AI agents and motion designers**

[简体中文](README.md) · [English](README.en.md)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![Skills Count](https://img.shields.io/badge/Skills-7%20(Growing)-success.svg)](#included-skills)
[![Reference Images](https://img.shields.io/badge/Annotated%20Images-48-orange.svg)](#included-skills)
[![Source](https://img.shields.io/badge/Source-Bilibili%20AE%E8%83%A1%E8%80%81%E5%B8%88-fb7299.svg)](https://space.bilibili.com/360442264)

</div>

This repository turns high-signal Adobe After Effects tutorial videos into structured, **pixel-verified `SKILL.md` guides with annotated reference screenshots**. Both human motion designers and AI agents (Claude Code, Codex, ADE, Gemini, Cursor, etc.) can read any Skill to grasp the **core mechanism, exact UI values, layer hierarchy, verified pitfalls/corrections, native fallbacks, and scripting/GUI boundaries**.

> **Actively growing**: Batch 1 includes **7 core VFX/motion Skills (48 annotated images)**. More After Effects topics (transitions, typography, camera choreography, color grading, PV/MAD VFX, etc.) will be added over time.

---

## Table of Contents

- [Covered Domains](#covered-domains)
- [Included Skills](#included-skills)
- [How to Use](#how-to-use)
- [Source Attribution & Distillation Model](#source-attribution--distillation-model)
- [Automation Boundaries & FAQ](#automation-boundaries--faq)
- [Roadmap](#roadmap)
- [License & Copyright Notice](#license--copyright-notice)

---

## Covered Domains

The collection currently covers these After Effects domains (with more categories planned):

| Domain | Techniques Covered | Skills |
| :--- | :--- | :--- |
| **3D Materials & Crack Compositing** | Element 3D pre-shattered glass, reflective maps, dual-layer `Matte Shadow` extraction, radial rays | `ae-glass-crack-glow` |
| **Procedural 2D / Cel-Shaded VFX** | Native Fractal Noise + Threshold hard cutouts, reusable displacement maps, frame-offset layering, glow rims | `ae-anime-fire` |
| **Anime PV Transitions & Dissolves** | Synchronized scan matte, mosaic pixel erosion, Find Edges wireframes, 0/1 digit grids & Layer Emitter particles | `ae-pv-tech-transition` |
| **3D Text Rigging & Pixel Typography** | Plexus `Beams` cross-group rigging, 3D Null hierarchies, directional pixel-block text convergence | `ae-text-string-connect`, `ae-mc-text-converge` |
| **Time-Freeze & Motion Trails** | Trapcode Particular `Textured Polygon` + `Current Time - Freeze` zero-velocity trail, OBJ sequence import | `ae-time-freeze-trail` |
| **Abstract 3D Graphics & Sculptures** | Element 3D ultra-thin Torus + 50× replicator + Animation Engine `Shape Order` at 50% + dual-layer offset | `ae-concept-line-motion` |

---

## Included Skills

> Every Skill is **pixel-verified against original-resolution tutorial frames**, explicitly correcting narration slips, UI typos, and hidden default traps.

| # | Skill | Summary | Key Plugins / Tools | Original Video (Bilibili) | Length | Images |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: |
| 1 | [`ae-glass-crack-glow`](skills/ae-glass-crack-glow/SKILL.md) | Shattered glass with matte-shadow purple crack glow & radial rays | Element 3D · Deep Glow · Trapcode Shine · Curves | [【AE教程】玻璃破碎 裂缝光效](https://www.bilibili.com/video/BV1yk4y1U7no/) | `05:03` | 6 |
| 2 | [`ae-anime-fire`](skills/ae-anime-fire/SKILL.md) | Procedural cel-shaded anime fire (includes native dual-Glow fallback) | AE Native + Deep Glow (optional) | [【ae教程】动漫火焰制作](https://www.bilibili.com/video/BV1b2K5e8EFm/) | `06:39` | 8 |
| 3 | [`ae-pv-tech-transition`](skills/ae-pv-tech-transition/SKILL.md) | Anime PV sci-fi mosaic dissolve transition (+ [`parameter-sheet.md`](skills/ae-pv-tech-transition/references/parameter-sheet.md)) | Trapcode Form · Particular · Deep Glow · Native | [【AE教程】漫剪PV科技感转场](https://www.bilibili.com/video/BV1LhN7e5E4z/) | `19:38` | 10 |
| 4 | [`ae-text-string-connect`](skills/ae-text-string-connect/SKILL.md) | 3D puppet-string text rigging (includes native `createPath` fallback) | Rowbyte Plexus (3.x) | [【ae教程】文字牵线制作](https://www.bilibili.com/video/BV1oMZSBVEKE/) | `03:39` | 6 |
| 5 | [`ae-time-freeze-trail`](skills/ae-time-freeze-trail/SKILL.md) | Arknights-PV-style time-freeze ghost trail | Trapcode Particular · Element 3D (2D replaceable) | [【ae教程】ae时间静止拖尾效果](https://www.bilibili.com/video/BV1sijczvEKC/) | `04:45` | 6 |
| 6 | [`ae-concept-line-motion`](skills/ae-concept-line-motion/SKILL.md) | Abstract 3D ribbon sculpture (zero external assets) | Element 3D (2.2.3) | [【AE教程】AE制作概念线条运动](https://www.bilibili.com/video/BV1auyPzZEQJ/) | `03:22` | 6 |
| 7 | [`ae-mc-text-converge`](skills/ae-mc-text-converge/SKILL.md) | Minecraft-style glowing pixel-block text convergence | Trapcode Form · Deep Glow 2 (native fallback) | [【AE教程】AE制作MC文字汇聚](https://www.bilibili.com/video/BV1BhCxzFEPz/) | `04:18` | 6 |

*(Note: Individual `SKILL.md` files are currently written in Simplified Chinese with bilingual Chinese/English AE menu & parameter names.)*

### Structure of Each Skill

1. **Source & Spec** — Original Bilibili URL, BV ID, AE UI version, comp size, fps
2. **Dependencies & Native Fallbacks**
3. **Core Mechanism** — How data flows and *why* each trick works
4. **Comp Hierarchy & Layer Stack Table** — Blending modes, track mattes, frame offsets
5. **Step-by-Step Instructions** — Bilingual menu paths, pixel-verified values, `[Must]` / `[Tunable]` / `[Correction]` tags
6. **AI Agent Automation Boundaries** — Scriptable ExtendScript parts vs private-panel GUI steps
7. **Troubleshooting Table** — Symptom → Root cause → Fix
8. **Variations & Verification Checklist**

---

## Repository Layout

```text
aftereffects-tutorial-skills/
├── README.md                                  # 中文主页
├── README.en.md                               # English README (this file)
├── LICENSE                                    # CC BY-NC-SA 4.0 + attribution notice
├── CHANGELOG.md                               # Release notes
├── CONTRIBUTING.md                            # Guidelines for future Skills
└── skills/
    ├── ae-anime-fire/                         # SKILL.md + 8 images
    ├── ae-concept-line-motion/                # SKILL.md + 6 images
    ├── ae-glass-crack-glow/                   # SKILL.md + 6 images
    ├── ae-mc-text-converge/                   # SKILL.md + 6 images
    ├── ae-pv-tech-transition/                 # SKILL.md + 10 images + references/parameter-sheet.md
    ├── ae-text-string-connect/                # SKILL.md + 6 images
    └── ae-time-freeze-trail/                  # SKILL.md + 6 images
```

---

## How to Use

### For AI Agents (ADE, Claude Code, Codex, Cursor, etc.)

Clone the repository and copy any desired folder from `skills/` (keeping its `images/` and `references/` subdirectories intact) into your agent's skills directory:

```bash
git clone https://github.com/MXINGXXX/aftereffects-tutorial-skills.git
```

### For Humans

Browse any `skills/<name>/SKILL.md` directly on GitHub to view illustrated step-by-step guides with cropped parameter panels and correction callouts.

---

## Source Attribution & Distillation Model

### Tutorial Source

All 7 Skills in this initial release are distilled and verified from public After Effects tutorials by Bilibili creator **[AE胡老师](https://space.bilibili.com/360442264)** (`https://space.bilibili.com/360442264`).  
Please visit and support the original creator on Bilibili. This repository contains only structured notes and annotated educational frame excerpts — no original video files, commercial plugin installers, or paid assets are distributed.

### Model & Verification Pipeline

- **Primary Distillation & Visual Verification Model**: **Gemini Helium** (`gemini-helium`, via ADE Agent)
- **Audio Transcription & Timeline Analysis**: `describe_audio` / `describe_video` multimodal analysis
- **Frame-level Verification**: `FFmpeg` lossless audio extraction & interval frame sampling → `Python (OpenCV / Pillow)` 4×4 timestamped contact sheets → full-resolution frame crops of Effect Controls, dialogs, Track Mattes, blending modes, and color pickers → visual inspection of every single crop & final annotated figure.
- **Selected Corrections Caught During Verification**:
  - `ae-pv-tech-transition`: Blending mode narrated twice as "Overlay" is actually **`Add` (`相加`)**; digit `0` was mistyped as `2` in the recording; Form layer map is **`RGBA to RGBA`** (not A-only); Linear Wipe final angle is **`0°`**.
  - `ae-text-string-connect`: Narration "restore opacity" actually means **unchecking `Get Opacity from Vertices`** (releasing `Beam Opacity = 100.0%`).
  - `ae-glass-crack-glow`: Model used is **`broken_glass_03`**, upper layer mode is **`Add` (`相加`)**.
  - `ae-concept-line-motion`: Chinese E3D Animation Engine option is **`形状顺序` (`Shape Order`)**, and duplicating an E3D layer with a World Transform Null requires clicking **`Unlink`** first.

---

## Automation Boundaries & FAQ

1. **Why can't every step be automated with pure ExtendScript?**  
   Private plugin dialogs such as `Element 3D → Scene Setup` (loading models, torus radii, `Matte Shadow`) and `Plexus Object Panel` / `<All Layers>` name filter store internal binary state or custom popups not directly exposed to AE's scriptable property tree.
2. **What if an agent doesn't have `ok-use`?**  
   All Skills involving private plugin UIs specify a **three-tier fallback**:
   1. Preferred: **`ok-use`** MCP UI automation;
   2. Universal fallback: **`computer use`** desktop control (take window snapshot/screenshot → locate controls semantically without hardcoded coordinates → click/type → re-capture to verify);
   3. Safe fallback: pre-built `.e3d` / `.aep` templates driven by script + explicit manual steps for the remaining private-dialog clicks.
3. **What if I don't own third-party plugins?**  
   `ae-anime-fire` (glow only), `ae-mc-text-converge` (glow only), and `ae-text-string-connect` include native approximate fallbacks (dual native `Glow`, `toComp` + `createPath` expressions). Core Element 3D / Trapcode dependencies are clearly listed up front.
4. **Chinese vs. English AE compatibility?**  
   Source recordings use Chinese AE (CC 2017 and AE 2024+). Bilingual parameter names are provided throughout. In AE 2023+, Track Matte dropdowns can pick any layer directly.

---

## Roadmap

- [x] Batch 1: 7 core VFX/motion Skills (glass crack glow, anime fire, PV tech transition, text string connect, time-freeze trail, concept line motion, MC text converge)
- [ ] Upcoming batches:
  - [ ] Space tear / energy convergence / impact VFX
  - [ ] Typography, particle disintegration & title cards
  - [ ] PV/MAD camera choreography, transitions & color looks
  - [ ] Additional native-only alternatives & helper `.jsx` snippets
- [ ] English `SKILL.en.md` translations (if requested)

Issues for tutorial suggestions and parameter errata are welcome.

---

## License & Copyright Notice

- Original structured documentation and notes in this repository are licensed under **[CC BY-NC-SA 4.0](LICENSE)** (Attribution-NonCommercial-ShareAlike 4.0 International).
- Copyright of the original tutorial videos, narration, and demonstration projects belongs to **[AE胡老师](https://space.bilibili.com/360442264)** and respective owners. Cropped UI screenshots are included solely for educational annotation and parameter verification. If any rights holder requests changes or takedowns, please open an Issue and we will address it promptly.
