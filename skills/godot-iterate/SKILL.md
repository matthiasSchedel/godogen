---
name: godot-iterate
description: |
  Use this skill to **iterate** on an existing Godot game — add a feature, fix a bug, polish a shot, regenerate specific assets, or tune gameplay. Structured flow mirrors /auto-gen: goal → context → execute → score → learn. NOT for generating a new game from scratch — that's `godogen`.
---

# Godot Iterate

## Pipeline

Create tasks for all phases upfront (prevents compaction displacement).

| Phase | Action |
|-------|--------|
| 0. Goal | `Skill(skill="goal-calibrate")` — 5-8 criteria scoped to this change |
| 1. Context | Read relevant project files + route to sibling skills (below) |
| 2. Execute | Read only the sub-docs you actually need (below) |
| 3. Score | `Skill(skill="retro-score")` against Phase 0 criteria + visual consistency vs `reference.png` + regression on shipped tasks + asset-quality vs art direction + cost vs plan |
| 4. Learn | `Skill(skill="self-improve")` |

## Phase 1 — Context

| File | What it tells you |
|------|-------------------|
| `PLAN.md` | Task status, verification criteria, shipped vs pending |
| `STRUCTURE.md` | Scenes, scripts, signals, autoloads |
| `ASSETS.md` | Art direction, paths, sizes, per-asset cost |
| `MEMORY.md` | Project-specific discoveries and workarounds |
| `GOALS.md` | Original success criteria |
| `reference.png` | Visual target — authoritative for style |
| `STYLE.json` | Palette injected into every asset-gen prompt |

Sibling skills: `game-dev` (tile worlds, build animations), `godot-api` (GDScript syntax), `visual-qa` (frame verification).

## Phase 2 — Execute

| File | When to read |
|------|--------------|
| `${CLAUDE_SKILL_DIR}/asset-gen.md` | Regenerating or adding assets |
| `${CLAUDE_SKILL_DIR}/asset-planner.md` | Planning new assets within a budget |
| `${CLAUDE_SKILL_DIR}/rembg.md` | Asset needs transparency removed |
| `${CLAUDE_SKILL_DIR}/scene-generation.md` | Building or modifying a `.tscn` |
| `${CLAUDE_SKILL_DIR}/scaffold.md` | Adding scenes/scripts or reimplementing a subsystem |
| `${CLAUDE_SKILL_DIR}/quirks.md` | Before writing any GDScript |
| `${CLAUDE_SKILL_DIR}/task-execution.md` | Implement→validate→capture→VQA loop |
| `${CLAUDE_SKILL_DIR}/test-harness.md` | Writing per-change verification scripts |
| `${CLAUDE_SKILL_DIR}/capture.md` | Capturing screenshots or video |
| `${CLAUDE_SKILL_DIR}/visual-qa.md` | Running visual QA on captured frames |
| `${CLAUDE_SKILL_DIR}/android-build.md` | Exporting APK |

## Hard rules

- **Never one-shot.** Full new-game asks → hand off to `godogen`.
- **Read the output PNG via the Read tool before claiming visual validation.** Dominant failure mode across prior iterations.
- **Bail out if architecture can't support the change.** Propose scoped rework or full `godogen` rebuild. Don't duct-tape across fundamental limitations.
