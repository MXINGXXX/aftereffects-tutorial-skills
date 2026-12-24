<div align="center">

# After Effects Tutorial Skills

**Pixel-verified Adobe After Effects workflow Skills for AI agents and motion designers**

[简体中文](README.md) · [English](README.en.md)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![Skills Count](https://img.shields.io/badge/Skills-51%20(Growing)-success.svg)](#included-skills)
[![Reference Images](https://img.shields.io/badge/Annotated%20Images-364-orange.svg)](#included-skills)
[![Source](https://img.shields.io/badge/Source-Bilibili%20AE%E8%83%A1%E8%80%81%E5%B8%88-fb7299.svg)](https://space.bilibili.com/360442264)

</div>

This repository distills high-signal Adobe After Effects tutorial videos into structured, **pixel-verified `SKILL.md` guides with annotated full-resolution screenshots**. Both human motion designers and AI agents (Claude Code, Codex, ADE, Gemini, Cursor, etc.) can read any Skill to learn the **underlying mechanism, exact UI values, explicit plugin requirements, native fallbacks, layer/node topology, verified corrections, and vendor-neutral automation boundaries**.

> **Actively growing**: Now includes **51 pixel-verified Skills (364 annotated images + 5 extended `parameter-sheet.md` files)** covering pure AE native setups, Red Giant Trapcode suite, Element 3D, Superluminal Stardust, Plexus, Fluxion, BAO Boa, AutoFill, MazeFX, and script workflows.

---

## Highlights

- **v0.2.0 (2026-12-24)**: Added **44** new Skills (316 annotated images + 4 parameter sheets); added explicit **`[需插件 / Plugin]` / `[纯 AE 原生 / Native]`** badges across all **51** Skills; normalized **vendor-neutral AE MCP guidance** (no hardcoded MCP tool names; `ok-use → computer use → template/manual` three-tier GUI fallback).
- **v0.1.0 (2026-12-24)**: Initial release with **7** core VFX Skills (48 annotated images + 1 parameter sheet).

---

## Included Skills

*(Individual `SKILL.md` files are written in Simplified Chinese with bilingual Chinese/English AE menu & parameter names.)*

### Batch 1 · v0.1.0 (7 Core VFX Skills)

| # | Skill | Summary | Type | Plugins / Effects | Source | Length | Images |
| :-: | :--- | :--- | :-: | :--- | :-: | :-: | :-: |
| 1 | [`ae-glass-crack-glow`](skills/ae-glass-crack-glow/SKILL.md) | Broken glass with matte-shadow purple crack glow & radial rays | Plugin | Element 3D · Deep Glow · Trapcode Shine | [BV1yk4y1U7no](https://www.bilibili.com/video/BV1yk4y1U7no/) | `05:03` | 6 |
| 2 | [`ae-anime-fire`](skills/ae-anime-fire/SKILL.md) | Procedural cel-shaded anime fire (native dual-Glow fallback) | Core Native | 核心纯原生 · Deep Glow (可选) | [BV1b2K5e8EFm](https://www.bilibili.com/video/BV1b2K5e8EFm/) | `06:39` | 8 |
| 3 | [`ae-pv-tech-transition`](skills/ae-pv-tech-transition/SKILL.md) · [`params`](skills/ae-pv-tech-transition/references/parameter-sheet.md) | Anime PV sci-fi mosaic dissolve transition (+ parameter sheet) | Plugin | Trapcode Form · Particular · Deep Glow | [BV1LhN7e5E4z](https://www.bilibili.com/video/BV1LhN7e5E4z/) | `19:38` | 10 |
| 4 | [`ae-text-string-connect`](skills/ae-text-string-connect/SKILL.md) | 3D puppet-string text rigging (native createPath fallback) | Plugin | Rowbyte Plexus 3.x | [BV1oMZSBVEKE](https://www.bilibili.com/video/BV1oMZSBVEKE/) | `03:39` | 6 |
| 5 | [`ae-time-freeze-trail`](skills/ae-time-freeze-trail/SKILL.md) | Arknights-PV-style time-freeze ghost trail | Plugin | Trapcode Particular · Element 3D (可选) | [BV1sijczvEKC](https://www.bilibili.com/video/BV1sijczvEKC/) | `04:45` | 6 |
| 6 | [`ae-concept-line-motion`](skills/ae-concept-line-motion/SKILL.md) | Abstract 3D ribbon sculpture (zero external assets) | Plugin | Element 3D (2.2.3) | [BV1auyPzZEQJ](https://www.bilibili.com/video/BV1auyPzZEQJ/) | `03:22` | 6 |
| 7 | [`ae-mc-text-converge`](skills/ae-mc-text-converge/SKILL.md) | Minecraft-style glowing pixel-block text convergence | Plugin | Trapcode Form · Deep Glow 2 (可选原生 Glow) | [BV1BhCxzFEPz](https://www.bilibili.com/video/BV1BhCxzFEPz/) | `04:18` | 6 |

### Batch 2 · v0.2.0 (44 Extended Skills)

> Videos whose Bilibili BV IDs were not resolved via public API link to the creator's homepage rather than inventing IDs.

| # | Skill | Category | Summary | Plugins Required | Source | Length | Images |
| :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: |
| 8 | [`ae-2027-import-model-anim`](skills/ae-2027-import-model-anim/SKILL.md) | `Native / 3D` | Import baked FBX model animations into AE 2027 Advanced 3D | **Native** · AE 原生（需外部 FBX） | [BV1nKsE6EEzr](https://www.bilibili.com/video/BV1nKsE6EEzr/) | `03:56` | 6 |
| 9 | [`ae-cartoon-transition`](skills/ae-cartoon-transition/SKILL.md) | `Native / Transition` | Multi-bar cartoon wipe driven by radial gradient Card Wipe | **Native** · AE 原生 (Card Wipe) | [Creator](https://space.bilibili.com/360442264) | `03:58` | 6 |
| 10 | [`ae-glass-slice-effect`](skills/ae-glass-slice-effect/SKILL.md) | `Native / Glass` | Fluted glass slice refraction & jitter wall (CC Blobbylize) | **Native** · AE 原生 (CC Blobbylize) | [BV17pUaztEQY](https://www.bilibili.com/video/BV17pUaztEQY/) | `03:21` | 6 |
| 11 | [`ae-bw-impact-flash`](skills/ae-bw-impact-flash/SKILL.md) | `Native / Stylized` | B&W impact flash & horizontal dry-brush displacement | **Native** · AE 原生 (CC Threshold) | [Creator](https://space.bilibili.com/360442264) | `04:15` | 6 |
| 12 | [`ae-cartoon-card-character`](skills/ae-cartoon-card-character/SKILL.md) | `Native / Stylized` | Cartoon cutout character boiling white backing (`time` expr) | **Native** · AE 原生 (Simple Choker) | [Creator](https://space.bilibili.com/360442264) | `02:45` | 6 |
| 13 | [`ae-text-trail`](skills/ae-text-trail/SKILL.md) | `Native / Text` | 3D outlined text perspective echo trail | **Native** · AE 原生 (Echo) | [Creator](https://space.bilibili.com/360442264) | `02:20` | 6 |
| 14 | [`ae-spiral-film-shatter`](skills/ae-spiral-film-shatter/SKILL.md) | `Native / Shatter` | Spiral film cylinder & sticky local glass shatter | **Native** · AE 原生 (CC Cylinder/Shatter) | [Creator](https://space.bilibili.com/360442264) | `06:08` | 7 |
| 15 | [`ae-stylized-audio-spectrum`](skills/ae-stylized-audio-spectrum/SKILL.md) | `Native / Audio` | Stylized radial perspective audio spectrum | **Core Native** · 核心原生 · 3D Stroke (可选) | [Creator](https://space.bilibili.com/360442264) | `04:10` | 6 |
| 16 | [`ae-gift-box-fold`](skills/ae-gift-box-fold/SKILL.md) | `Native / 3D Comp` | 6-face hinged 3D gift box fold swapping to real box | **Native+Opt** · 原生折叠 + E3D (可选) | [Creator](https://space.bilibili.com/360442264) | `07:52` | 8 |
| 17 | [`ae-infinite-fireworks`](skills/ae-infinite-fireworks/SKILL.md) | `Particular` | Single-instance 4-system cascading fireworks (Particular V2027) | **Plugin** · Trapcode Particular V2027+ | [BV1cgnz6aEAo](https://www.bilibili.com/video/BV1cgnz6aEAo/) | `05:55` | 8 |
| 18 | [`ae-anime-color-ribbons`](skills/ae-anime-color-ribbons/SKILL.md) | `Particular` | 3D 5-color twisting anime ribbon trail | **Plugin** · Trapcode Particular | [BV1X2yozVEnQ](https://www.bilibili.com/video/BV1X2yozVEnQ/) | `04:27` | 6 |
| 19 | [`ae-cartoon-bouncy-bg`](skills/ae-cartoon-bouncy-bg/SKILL.md) | `Particular` | Bouncy cartoon grid background (bounce expr & Time Sampling) | **Plugin** · Trapcode Particular (附原生替代) | [BV1pvy6z2Epv](https://www.bilibili.com/video/BV1pvy6z2Epv/) | `04:16` | 6 |
| 20 | [`ae-character-space`](skills/ae-character-space/SKILL.md) | `Particular` | Multi-font rising 3D character space (26f trim fix) | **Plugin** · Trapcode Particular | [Creator](https://space.bilibili.com/360442264) | `05:14` | 6 |
| 21 | [`ae-heart-particle-burst`](skills/ae-heart-particle-burst/SKILL.md) | `Particular` | Heart particle disc burst with air drag & delayed turbulence | **Plugin** · Trapcode Particular · Deep Glow | [Creator](https://space.bilibili.com/360442264) | `06:03` | 7 |
| 22 | [`ae-particle-waterfall`](skills/ae-particle-waterfall/SKILL.md) | `Particular` | Dual-Particular montage waterfall (ring layer emitter) | **Plugin** · Trapcode Particular | [Creator](https://space.bilibili.com/360442264) | `08:23` | 8 |
| 23 | [`ae-silky-light-ribbon`](skills/ae-silky-light-ribbon/SKILL.md) | `Particular` | Silky glowing light ribbons passing up/down | **Plugin** · 3D Stroke · Particular · Starglow · Deep Glow | [Creator](https://space.bilibili.com/360442264) | `05:01` | 7 |
| 24 | [`ae-glowing-speed-lines`](skills/ae-glowing-speed-lines/SKILL.md) | `Particular` | Conical speed-line tunnel & shockwave rings | **Plugin** · Trapcode Particular · Deep Glow (可选) | [Creator](https://space.bilibili.com/360442264) | `06:19` | 7 |
| 25 | [`ae-black-sphere-effect`](skills/ae-black-sphere-effect/SKILL.md) | `Particular` | Black sphere accretion disc & vortex ring eye | **Plugin** · Trapcode Particular + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `09:00` | 8 |
| 26 | [`ae-anime-op-light-rays`](skills/ae-anime-op-light-rays/SKILL.md) · [`params`](skills/ae-anime-op-light-rays/references/parameter-sheet.md) | `OP Rays` | Anime OP light rays 3 shots (SAO style, + parameter sheet) | **Plugin** · Particular · Form · Starglow (可选) | [Creator](https://space.bilibili.com/360442264) | `19:21` | 10 |
| 27 | [`ae-anime-text-motion`](skills/ae-anime-text-motion/SKILL.md) | `Form` | Anime 7×6 grid text ripple & dual-mask ink bloom | **Plugin** · Trapcode Form + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `10:11` | 8 |
| 28 | [`ae-flower-sea-anim`](skills/ae-flower-sea-anim/SKILL.md) | `Form` | Swaying flower sea grid (seamless loop + Form Shading) | **Plugin** · Trapcode Form + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `06:33` | 7 |
| 29 | [`ae-cartoon-tears`](skills/ae-cartoon-tears/SKILL.md) | `Form` | Cartoon pixel-block tear mapped by layered matte | **Plugin** · Trapcode Form (附原生替代) | [Creator](https://space.bilibili.com/360442264) | `03:05` | 6 |
| 30 | [`ae-mc-cartoon-map`](skills/ae-mc-cartoon-map/SKILL.md) | `Mir 3D` | Minecraft-style blocky cartoon 3D map (heightmap) | **Plugin** · Trapcode Mir 3 + AE 原生 | [BV16sxx6GEBU](https://www.bilibili.com/video/BV16sxx6GEBU/) | `04:21` | 7 |
| 31 | [`ae-abstract-growth-transition`](skills/ae-abstract-growth-transition/SKILL.md) | `Mir 3D` | Abstract pixel growth transition via Mir & mosaic fade | **Plugin** · Trapcode Mir 3 + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `06:41` | 8 |
| 32 | [`ae-cartoon-lines`](skills/ae-cartoon-lines/SKILL.md) | `EchoSpace` | Strong-perspective dual-eye ring tunnel | **Plugin** · Trapcode EchoSpace (附原生替代) | [Creator](https://space.bilibili.com/360442264) | `02:47` | 6 |
| 33 | [`ae-card-dealing-anim`](skills/ae-card-dealing-anim/SKILL.md) | `Element 3D` | 3D card dealing animation (E3D Animation Engine) | **Plugin** · Element 3D (2.2.3) | [Creator](https://space.bilibili.com/360442264) | `04:15` | 7 |
| 34 | [`ae-text-space`](skills/ae-text-space/SKILL.md) | `Element 3D` | Anamorphic projection text/poster onto stepped 3D OBJ | **Plugin** · Element 3D (2.2.3) | [Creator](https://space.bilibili.com/360442264) | `05:18` | 7 |
| 35 | [`ae-stylized-scene-v1`](skills/ae-stylized-scene-v1/SKILL.md) | `Element 3D` | Stylized B&W 3D books bursting from character silhouette | **Plugin** · Element 3D · 3D Stroke | [Creator](https://space.bilibili.com/360442264) | `06:06` | 7 |
| 36 | [`ae-stylized-scene-v2`](skills/ae-stylized-scene-v2/SKILL.md) | `Element 3D` | Stylized B&W threshold + white-outlined 3D heart grid | **Plugin** · Element 3D + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `03:17` | 6 |
| 37 | [`ae-anime-mirror-character`](skills/ae-anime-mirror-character/SKILL.md) | `Element 3D` | Ornate 3D mirror frames with glass reflection & array | **Plugin** · Element 3D + AE 原生 | [Creator](https://space.bilibili.com/360442264) | `12:00` | 8 |
| 38 | [`ae-umbrella-page-flip`](skills/ae-umbrella-page-flip/SKILL.md) · [`params`](skills/ae-umbrella-page-flip/references/parameter-sheet.md) | `E3D + Particular` | Poetic umbrella page-flip (+ parameter sheet) | **Plugin** · Element 3D · Trapcode Particular | [Creator](https://space.bilibili.com/360442264) | `15:08` | 9 |
| 39 | [`ae-glowing-light-lines`](skills/ae-glowing-light-lines/SKILL.md) · [`params`](skills/ae-glowing-light-lines/references/parameter-sheet.md) | `E3D + Particular` | Golden light trails & pre-rendered E3D flipping pages (+ param sheet) | **Plugin** · Particular · Element 3D · Deep Glow(可选) | [BV1NSytzUEuA](https://www.bilibili.com/video/BV1NSytzUEuA/) | `15:24` | 10 |
| 40 | [`ae-anime-petal-rain`](skills/ae-anime-petal-rain/SKILL.md) | `E3D + Particular` | Anime petal rain (E3D pre-render + Fluid + DG2 CA) | **Plugin** · Element 3D · Particular · Deep Glow 2 | [Creator](https://space.bilibili.com/360442264) | `04:43` | 6 |
| 41 | [`ae-e3d-particle-interaction`](skills/ae-e3d-particle-interaction/SKILL.md) | `E3D + Particular` | True E3D × Particular occlusion via Z-Buffer depth | **Plugin** · Element 3D · Trapcode Particular | [Creator](https://space.bilibili.com/360442264) | `09:39` | 8 |
| 42 | [`ae-split-animation`](skills/ae-split-animation/SKILL.md) | `Stardust` | Wing split trail animation (13-node Stardust graph) | **Plugin** · Superluminal Stardust | [Creator](https://space.bilibili.com/360442264) | `09:16` | 8 |
| 43 | [`ae-energy-flow`](skills/ae-energy-flow/SKILL.md) | `Stardust` | Energy ribbon flow along light paths | **Plugin** · Stardust · Deep Glow | [Creator](https://space.bilibili.com/360442264) | `07:33` | 8 |
| 44 | [`ae-flying-film-strip`](skills/ae-flying-film-strip/SKILL.md) | `Stardust` | 3D flying film strips with Replica array & DOF | **Plugin** · Superluminal Stardust | [Creator](https://space.bilibili.com/360442264) | `11:28` | 8 |
| 45 | [`ae-sword-stream-converge`](skills/ae-sword-stream-converge/SKILL.md) | `Stardust` | Spiral bronze sword stream convergence (OBJ + HDR) | **Plugin** · Superluminal Stardust | [Creator](https://space.bilibili.com/360442264) | `10:31` | 8 |
| 46 | [`ae-watery-anime-eyes`](skills/ae-watery-anime-eyes/SKILL.md) | `Stardust` | 3D liquid anime tears (Volume IOR 1.333) + native Caustics | **Plugin** · Stardust + AE 原生焦散 | [Creator](https://space.bilibili.com/360442264) | `07:47` | 8 |
| 47 | [`ae-fingerprint-transition`](skills/ae-fingerprint-transition/SKILL.md) · [`params`](skills/ae-fingerprint-transition/references/parameter-sheet.md) | `Stardust` | Fingerprint → 3D archive boxes & floor (+ param sheet) | **Plugin** · Element 3D · Stardust + AE 原生 | [BV1VP3x6dEqL](https://www.bilibili.com/video/BV1VP3x6dEqL/) | `22:15` | 10 |
| 48 | [`ae-particle-flow`](skills/ae-particle-flow/SKILL.md) | `Fluxion` | Mask-driven vector field particle flow (Fluxion v1.1) | **Plugin** · Fluxion v1.1+ (GPU) | [Creator](https://space.bilibili.com/360442264) | `05:02` | 6 |
| 49 | [`ae-line-maze`](skills/ae-line-maze/SKILL.md) | `BAO Boa` | Isometric arrow line maze along orthogonal paths | **Plugin** · BAO Boa (附原生替代) | [Creator](https://space.bilibili.com/360442264) | `05:30` | 6 |
| 50 | [`ae-maze-growth-anim`](skills/ae-maze-growth-anim/SKILL.md) | `AutoFill/MazeFX` | Dual-layer circuit maze growth (mazeFX + AutoFill) | **Plugin/Script** · mazeFX · AutoFill v1.1.5 | [Creator](https://space.bilibili.com/360442264) | `07:12` | 8 |
| 51 | [`ae-lyric-morph-motion`](skills/ae-lyric-morph-motion/SKILL.md) | `Scripts` | Lyric typography morph & trails (TextExploder + Super Morphings) | **Script** · TextExploder · Super Morphings 1.0.2 | [Creator](https://space.bilibili.com/360442264) | `04:16` | 6 |

---

## How to Use

```bash
git clone https://github.com/MXINGXXX/aftereffects-tutorial-skills.git
```

Copy any desired `skills/<name>/` folder (keeping `images/` and `references/` intact) into your agent's skills directory, or browse `SKILL.md` directly on GitHub.

---

## Source Attribution & Distillation Model

- **Original tutorials**: Bilibili creator **[AE胡老师](https://space.bilibili.com/360442264)** (`https://space.bilibili.com/360442264`). No original videos, plugin installers, or paid assets are distributed.
- **Model & pipeline**: **Gemini Helium** (`gemini-helium`, sub-agents at `effort="high"`) with `describe_audio` / `describe_video`, `FFmpeg` frame/audio extraction, `Python (OpenCV / Pillow)` 4×4 timestamped contact sheets, and visual inspection of cropped original-resolution frames and final annotated figures.

---

## AE MCP Compatibility & Plugin Policy

1. **Vendor-neutral AE MCP guidance**: No Skill hardcodes a specific MCP tool name. Automation notes describe generic capabilities (`app.effects` read-only probing, ExtendScript/JSX execution using `matchName`, frame preview checks, and Undo group backups).
2. **Three-tier private-UI fallback**: Steps inside private plugin windows (`Element 3D Scene Setup`, `Stardust` node graph, `Plexus` panel, `Particular Designer`, ScriptUI dialogs) document **`ok-use` → `computer use` (semantic capture/click/re-verify, no hardcoded pixel coords) → `.e3d`/`.aep` templates or manual checklist**.
3. **Explicit plugin badges**: Every Skill states at the top whether it is pure AE native, optional-plugin, or requires specific third-party plugins/scripts, and batch 2+ Skills annotate plugins inline per step.

---

## License & Copyright Notice

- Original structured documentation and notes are licensed under **[CC BY-NC-SA 4.0](LICENSE)**.
- Copyright of original tutorials belongs to **[AE胡老师](https://space.bilibili.com/360442264)** and respective owners. Cropped UI screenshots are used solely for educational annotation and parameter verification.
