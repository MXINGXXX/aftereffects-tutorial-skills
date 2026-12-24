# Changelog

All notable changes to this repository will be documented in this file.

## [v0.4.0] - 2026-12-24

Added **40** new pixel-verified After Effects tutorial Skills (281 annotated images, all with exact Bilibili BV links), bringing the collection to **111 Skills / 782 annotated images**.

### Added (Batch 4 — 40 Skills)
- **Pure AE Native (3)**: `ae-book-open-effect`, `ae-film-strip-orbit`, `ae-wine-pour-effect`
- **Red Giant Trapcode Particular / Form & Optical Flares (6)**: `ae-weapon-particle-glow`, `ae-particle-driven-audio`, `ae-glowing-xmas-tree-particles`, `ae-particle-xmas-tree`, `ae-pingpong-effect`, `ae-flying-tickets-anim`
- **Element 3D & E3D × Particle / Physics Hybrid (23)**: `ae-magic-card-effect`, `ae-palm-city-effect`, `ae-desk-xmas-tree-converge`, `ae-rhythm-cube-spiral`, `ae-mc-igloo-growth`, `ae-desktop-pc-perspective`, `ae-gold-burst-effect`, `ae-armor-assemble-anim`, `ae-mc-castle-growth`, `ae-ark-p3-classroom`, `ae-tracked-armor-comp`, `ae-soul-gem-effect`, `ae-staircase-growth-anim`, `ae-chromatic-heart-effect`, `ae-time-tunnel-effect`, `ae-crystal-apple-effect`, `ae-compass-underwater-bubbles`, `ae-hanging-film-effect`, `ae-oneclick-film-space`, `ae-face-morph-effect`, `ae-stylized-cup-op`, `ae-ground-growth-anim`, `ae-magic-sword-circle`
- **Superluminal Stardust (1)**: `ae-film-negative-motion`
- **Specialty Plugins / Fluid / Physics & Extensions (7)**: `ae-liquid-orbit-effect` (`RealFlow` + E3D), `ae-wine-glass-splash` (`RealFlow 10` + E3D), `ae-spiral-water-flow` (`RealFlow 10` + E3D), `ae-mc-shatter-effect` (`Physic3D`), `ae-flip-title-v3` (`Cut By Mask`), `ae-coin-drop-op` (`Physic3D`), `ae-ground-illusion-spiral` (`BR Projection 1.01` + E3D)

### Highlights
- Verified all 40 skills via automated QA (`0 errors / 0 warnings`, 281 annotated images).
- Added exact Bilibili source attribution across all 40 Skills and updated bilingual `README.md` / `README.en.md` to `111 Skills / 782 images`.

## [v0.3.0] - 2026-12-24

Added **20** new pixel-verified After Effects tutorial Skills (137 annotated images, all with exact Bilibili BV links), bringing the collection to **71 Skills / 501 annotated images**.

### Added (Batch 3 — 20 Skills)
- **Pure AE Native / Core Native (4)**: `ae-cartoon-fire-transition`, `ae-radio-wave-expand`, `ae-text-flip-anim`, `ae-watercolor-line-bg`
- **Red Giant Trapcode Particular (2)**: `ae-cartoon-star-transition`, `ae-watercolor-ink-flow`
- **Element 3D & E3D × Particular (7)**: `ae-rhythm-cube-wave`, `ae-candy-rubik-anim`, `ae-cartoon-glass-shatter`, `ae-cartoon-water-petals`, `ae-cartoon-pendulum-balls`, `ae-block-image-transition`, `ae-cartoon-windmill-spin`
- **Superluminal Stardust (1)**: `ae-coiled-text-flow`
- **Specialty Plugins / Physics & CEP Extensions (6)**: `ae-stylized-text-collision` (`Physic3D` + `Video Gogh`), `ae-cartoon-rope-text` (`PhysicDesk`), `ae-cartoon-letter-drop` (`PhysicDesk`), `ae-creative-text-anim` (`Newton 4`), `ae-creative-transition-99` (`Transformer` CEP), `ae-cartoon-film-strip` (`BAO Boa`)

### Highlights
- Corrected key transcription/comment pitfalls (`PhysicDesk` vs "Physical Disk", `Physic3D` vs "Physics 3D", `Transformer` CEP vs "effect plugin", `BAO Boa` vs "Stardust", native `Card Wipe` vs "E3D", `25 fps` AE comp vs `30 fps` recording).
- Updated bilingual `README.md` and `README.en.md` to `71 Skills / 501 images`.

## [v0.2.0] - 2026-12-24

Added **44** new pixel-verified After Effects tutorial Skills (316 annotated images + 4 extended `parameter-sheet.md` references), bringing the collection to **51 Skills / 364 annotated images**.

### Added (Batch 2 — 44 Skills)
- **Pure AE Native / Built-in CC (8)**: `ae-2027-import-model-anim`, `ae-cartoon-transition`, `ae-glass-slice-effect`, `ae-bw-impact-flash`, `ae-cartoon-card-character`, `ae-text-trail`, `ae-spiral-film-shatter`, `ae-stylized-audio-spectrum` (+ `ae-gift-box-fold` native 6-face fold with optional E3D)
- **Trapcode Particular / Form / Mir / EchoSpace (16)**: `ae-infinite-fireworks`, `ae-anime-color-ribbons`, `ae-cartoon-bouncy-bg`, `ae-character-space`, `ae-heart-particle-burst`, `ae-particle-waterfall`, `ae-silky-light-ribbon`, `ae-glowing-speed-lines`, `ae-black-sphere-effect`, `ae-anime-op-light-rays` (+ `parameter-sheet.md`), `ae-anime-text-motion`, `ae-flower-sea-anim`, `ae-cartoon-tears`, `ae-mc-cartoon-map`, `ae-abstract-growth-transition`, `ae-cartoon-lines`
- **Element 3D & E3D × Particular Hybrid (9)**: `ae-card-dealing-anim`, `ae-text-space`, `ae-stylized-scene-v1`, `ae-stylized-scene-v2`, `ae-anime-mirror-character`, `ae-umbrella-page-flip` (+ `parameter-sheet.md`), `ae-glowing-light-lines` (+ `parameter-sheet.md`), `ae-anime-petal-rain`, `ae-e3d-particle-interaction`
- **Superluminal Stardust (6)**: `ae-split-animation`, `ae-energy-flow`, `ae-flying-film-strip`, `ae-sword-stream-converge`, `ae-watery-anime-eyes`, `ae-fingerprint-transition` (+ `parameter-sheet.md`)
- **Specialty Plugins & Scripts (4)**: `ae-particle-flow` (`Fluxion v1.1`), `ae-line-maze` (`BAO Boa`), `ae-maze-growth-anim` (`mazeFX` + `AutoFill v1.1.5`), `ae-lyric-morph-motion` (`TextExploder` + `Super Morphings 1.0.2`)

### Changed
- Standardized explicit plugin requirement badges (`[需插件: ...]` / `[纯 AE 原生]` / `[核心纯 AE 原生]` / `[需脚本: ...]`) across all **51** Skills, with inline per-step tags on new complex tutorials.
- Normalized **vendor-neutral AE MCP** automation guidance across all **51** Skills (removed hardcoded tool names and internal-only skill references).
- Updated bilingual `README.md`, `README.en.md`, and `CONTRIBUTING.md`.

## [v0.1.0] - 2026-12-24

Initial release with **7** pixel-verified Adobe After Effects tutorial Skills distilled from Bilibili creator **AE胡老师** (`mid: 360442264`).

### Added
- `skills/ae-glass-crack-glow` — Glass shatter & matte shadow glowing crack (Element 3D + Deep Glow + Trapcode Shine + Curves) — 6 annotated images
- `skills/ae-anime-fire` — Procedural cel-shaded anime fire (Native + Deep Glow, with native Glow fallback) — 8 annotated images
- `skills/ae-pv-tech-transition` — Anime PV sci-fi mosaic dissolve transition (Trapcode Form + Particular + Deep Glow + Native) — 10 annotated images + `references/parameter-sheet.md`
- `skills/ae-text-string-connect` — 3D puppet string text rigging (Rowbyte Plexus Beams, with native `createPath` fallback) — 6 annotated images
- `skills/ae-time-freeze-trail` — Time-freeze ghost trail (Trapcode Particular `Current Time - Freeze` + Element 3D OBJ sequence) — 6 annotated images
- `skills/ae-concept-line-motion` — Abstract 3D ribbon/line sculpture (Element 3D ultra-thin Torus + Animation Engine `Shape Order` 50%) — 6 annotated images
- `skills/ae-mc-text-converge` — Minecraft-style pixel block text converge (Trapcode Form + directional linear wipe map + Deep Glow 2) — 6 annotated images
- Bilingual documentation: `README.md` (中文) & `README.en.md` (English)
- GUI automation fallback guidance (`ok-use` → `computer use` → template/manual) for plugin private panels (Element 3D / Plexus)
