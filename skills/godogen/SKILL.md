---
name: godogen
description: |
  This skill should be used when the user asks to "make a game", "build a game", "generate a game", or wants to generate or update a complete Godot game from a natural language description.
---

# Game Generator — Orchestrator

Generate and update Godot games from natural language.

## Capabilities

Read each sub-file from `${CLAUDE_SKILL_DIR}/` when you reach its pipeline stage.

| File | Purpose | When to read |
|------|---------|--------------|
| *(goal-calibrate skill)* | Define success criteria | Before visual target |
| `visual-target.md` | Generate reference image | Pipeline start |
| `decomposer.md` | Decompose into task DAG | After visual target |
| `scaffold.md` | Architecture + skeleton | After decomposition |
| `asset-planner.md` | Budget and plan assets | If budget provided |
| `asset-gen.md` | Asset generation CLI ref | When generating assets |
| `rembg.md` | Background removal | Only when an asset needs transparency removed |
| `task-execution.md` | Task workflow + commands | Before first task |
| `quirks.md` | Godot gotchas | Before writing code |
| *(godot-api skill)* | GDScript syntax ref | When unsure about GDScript syntax |
| `scene-generation.md` | Scene builders | Targets include .tscn |
| `test-harness.md` | Verification scripts | Before test harness |
| `capture.md` | Screenshot/video | Before capture |
| `visual-qa.md` | Visual QA (forked skill) | After capture |
| `android-build.md` | APK export | User requests Android |

## Pipeline

```
User request
    |
    +- Check if PLAN.md exists (resume check)
    |   +- If yes: read PLAN.md, STRUCTURE.md, GOALS.md, MEMORY.md -> skip to task execution
    |   +- If no: continue with fresh pipeline below
    |
    +- Goal calibrate: Skill(skill="goal-calibrate") -> GOALS.md
    +- Bootstrap: read asset-gen.md Setup section, create venv, install deps, export .env
    +- Generate visual target -> reference.png + ASSETS.md (art direction only)
    +- Analyze risks + define verification criteria -> PLAN.md (reads GOALS.md)
    +- Design architecture -> STRUCTURE.md + project.godot + stubs
    |
    +- If budget provided (and no asset tables in ASSETS.md):
    |   +- Plan and generate assets -> ASSETS.md + updated PLAN.md with asset assignments
    |
    +- Show user a concise plan summary (risk tasks if any, main build scope)
    |
    +- Execute (see Execution below)
    |
    +- If user requested Android app:
    |   +- Read android-build.md, export APK
    |
    +- Retro: Skill(skill="retro-score") against GOALS.md
    +- Learn: Skill(skill="self-improve") -> route lessons to godogen sub-skills
```

## Execution

Read `task-execution.md` before starting. Three phases:

1. **Risk tasks** (if any) — implement each in isolation, verify, commit
2. **Main build** — implement everything else, verify, present results (video for new games), commit

## Godot API Lookup

`Skill(skill="godot-api")` — runs in a separate context. Be specific to get concise answers:
- `Skill(skill="godot-api") "CharacterBody3D: method that applies velocity and slides along collisions"`
- `Skill(skill="godot-api") "full API for AnimationPlayer"`

## Context Hygiene

Persist state so the pipeline resumes after compaction:

- **PLAN.md** — task statuses, update before moving on
- **STRUCTURE.md** — architecture reference
- **GOALS.md** — success criteria from goal-calibrate
- **MEMORY.md** — discoveries, workarounds
- **ASSETS.md** — asset manifest with paths and costs

After each task: update PLAN.md, write discoveries to MEMORY.md, git commit.

## Visual QA

Verify with `Skill(skill="visual-qa")` after capturing screenshots. Save output to `visual-qa/{N}.md`.

- **Static:** `Skill(skill="visual-qa") "Check reference.png against screenshots/{task}/frame0003.png — Goal: ..., Verify: ..."`
- **Dynamic:** `Skill(skill="visual-qa") "Check reference.png against frame1.png frame2.png ... — Goal: ..., Verify: ..."`
- **Question:** `Skill(skill="visual-qa") "Are surfaces showing magenta? screenshots/{task}/frame*.png"`

**Don't trust code — verify on screenshots.** Never ignore a fail verdict.

- **pass/warning** — move on.
- **fail** — fix. After 3 attempts: replan (upstream root cause) or escalate to user.

## Learning Loop

Runs after execution. Never skip unless the user explicitly says "skip retro."

**Retro:** `Skill(skill="retro-score")` — score against GOALS.md. Cite VQA verdicts (`visual-qa/*.md`) and presentation video as evidence. Include these godogen-specific dimensions:
- **Asset quality** — do generated assets match reference.png in style, scale, and clarity?
- **Cost efficiency** — actual spend vs. budget, wasted retries, backend choice accuracy

Runs even on failed builds — failure lessons are the most valuable.

**Learn:** `Skill(skill="self-improve")` — route lessons to godogen sub-skills (quirks.md, decomposer risk taxonomy, asset-planner heuristics), not just memory.
