# Adding Future Skills / 后续扩展指南

This repository is actively expanding with more After Effects tutorial Skills.

## Folder Convention / 目录规范

```text
skills/
└── ae-<effect-slug>/
    ├── SKILL.md                  # Required: YAML frontmatter + full step-by-step guide
    ├── images/                   # Recommended: 5–10 annotated verification images (relative paths only)
    └── references/               # Optional: extended parameter sheets, expression snippets
```

## Quality Checklist / 收录前检查

- [ ] `SKILL.md` starts with valid YAML frontmatter (`name` matches folder name, `description` includes both Chinese and English trigger keywords).
- [ ] Original tutorial attribution included (creator name, homepage URL, BV/AV ID, publish date, duration).
- [ ] Parameters are **pixel-verified** against the original video frames (explicitly note narration slips or UI differences).
- [ ] All image links use relative paths (`images/...`) with zero broken or unused images.
- [ ] Zero personal local file paths (`C:\Users\...`, `D:\...`, `E:\...`) or secrets.
- [ ] Plugin private-panel steps document the fallback chain: vendor-neutral AE MCP / ExtendScript (no hardcoded MCP tool names, prefer `matchName`) vs `ok-use` / `computer use` GUI control vs template/manual fallback.
- [ ] Explicit plugin requirement badge at the top (`[纯 AE 原生]` / `[需插件: ...]`) and inline step tags where third-party plugins are used.
