# Adding Future Skills / 后续扩展指南

This repository is actively expanding with more After Effects tutorial Skills.

## Folder Convention / 目录规范

```text
skills/
└── ae-<effect-slug>/
    ├── SKILL.md                  # Required: YAML frontmatter + full step-by-step guide
    ├── images/                   # Tutorial evidence and optional test frames
    ├── assets/                   # Optional original model.glb and parts/*.glb (each < 10 MB)
    ├── scripts/build.jsx         # Optional self-contained example; keep differences explicit
    └── references/               # Optional: extended parameter sheets, expression snippets
```

## Directory / 目录维护

- Keep one continuous table in each README. Use the same order and links in both languages. Put release history in `CHANGELOG.md`.
- Add each tutorial to one lookup table in `skills/ae-skills-index/references/`. Check its source, illustrations and dependencies before publishing. Keep working drafts outside `skills/`.
- The index and production guides are standalone skills. The video attribution and figure requirements below apply to tutorials.

## Quality Checklist / 收录前检查

- [ ] `SKILL.md` starts with valid YAML frontmatter (`name` matches folder name, `description` includes both Chinese and English trigger keywords).
- [ ] Original tutorial attribution included (creator name, homepage URL, BV/AV ID, publish date, duration).
- [ ] Parameters are **pixel-verified** against the original video frames (explicitly note narration slips or UI differences).
- [ ] All image links use relative paths (`images/...`) with zero broken or unused images.
- [ ] Check for private paths, user identifiers, access credentials and workspace-only integrations. Crop or redact screenshots before publishing; also inspect GLB metadata.
- [ ] For 3D routes, verify actual AE model-layer imports and renders. Keep emitters, sprite timing, trails and depth on separate editable Particular layers.
- [ ] Lead with inputs, layer order, timing, adjustable values and an observable acceptance test. Describe capabilities, not calls to a particular MCP server.
- [ ] For scripted examples, test in a scratch project, check expressions and compare three actual frames. Document differences from the source and any input-dependent behavior.
- [ ] Plugin private-panel steps document the fallback chain: vendor-neutral AE MCP / ExtendScript (no hardcoded MCP tool names, prefer `matchName`) vs `ok-use` / `computer use` GUI control vs template/manual fallback.
- [ ] Explicit plugin requirement badge at the top (`[纯 AE 原生]` / `[需插件: ...]`) and inline step tags where third-party plugins are used.
