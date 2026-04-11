---
name: game-dev
description: |
  Router for Godot game-dev tasks. Use when the user asks for help with any part of 2D/3D game building — tile worlds, sprite pipelines, build animations, Godot API lookups, visual QA — and you need to pick the right sub-skill or recipe. NOT a game generator (that's godogen); this routes when you're already in a game project and need a targeted technique.
---

# Game-Dev Router

| Ask | Go to |
|-----|-------|
| End-to-end game from a description | `Skill(skill="godogen")` |
| Godot class / method / signal lookup | `Skill(skill="godot-api") "<question>"` |
| Verify screenshots against reference | `Skill(skill="visual-qa")` |
| Tile-based 2D world, seamless variants, build animations | `tile-world.md` (this skill) |
| Asset planning / generation / rembg | `godogen` sub-docs `asset-planner.md`, `asset-gen.md`, `rembg.md` |

**Prototype before recommending.** Build and eyeball a minimal working version before writing any visual technique into a skill or plan.
