# Task Execution

Implementation workflow and debugging reference.

## Phases

### Risk tasks (if PLAN.md has any)

Implement each risk feature in isolation before the main build:
1. Set up minimal environment — only the nodes needed to exercise the risk
2. Run the implementation loop until the risk task's **Verify** criteria pass
3. Commit

### Main build

Implement everything in PLAN.md's **Main Build**:
1. Generate scenes first, then scripts (scenes create nodes that scripts attach to)
2. Run the implementation loop until **After main build** verification criteria pass
3. Run **Final** verification including presentation video
4. Commit

## Implementation Loop

1. **Import assets** — `timeout 60 godot --headless --import` (generates `.import` files for textures/GLBs — without this, `load()` fails). Re-run after modifying assets.
2. **Generate scenes** — write scene builder scripts, compile to `.tscn`
3. **Generate scripts** — write `.gd` files
4. **Pre-validate** — `timeout 30 godot --headless --check-only -s <path>` for each new/modified `.gd`
5. **Validate project** — `timeout 60 godot --headless --quit 2>&1`
6. **Fix errors** — if validation fails, fix and re-validate
7. **Capture** — write test harness, run with `--write-movie`, produce screenshots
8. **Verify** — check captures against the current phase's verification criteria + reference.png consistency. Check stdout for `ASSERT FAIL`.
9. **Visual QA** — run automated VQA when applicable
10. If verification fails -> fix and repeat from step 2

After each phase: update PLAN.md, write discoveries to MEMORY.md, git commit. Check `.gitignore` before staging — don't `git add` ignored directories (e.g. `screenshots/`, `assets/`).

## Iteration Tracking

Steps 2-9 form an **implement -> screenshot -> verify -> VQA** loop.

There is no fixed iteration limit — use judgment:
- If there is progress — even in small, iterative steps — keep going. Screenshots and file updates are cheap.
- If you recognize a **fundamental limitation** (wrong architecture, missing engine feature, broken assumption), stop early — even after 2-5 iterations. More loops won't help.
- The signal to stop is **"I'm making the same kind of fix repeatedly without convergence"**.

## Commands

```bash
# Import new/modified assets (MUST run before scene builders):
timeout 60 godot --headless --import

# Compile a scene builder (produces .tscn):
timeout 60 godot --headless --script <path_to_gd_builder>

# Pre-validate a single script (exits 0 if valid, 1 with errors):
timeout 30 godot --headless --check-only -s <path_to_gd>

# Validate all project scripts (parse check):
timeout 60 godot --headless --quit 2>&1
```

**Common errors:**
- `Parser Error` — syntax error in GDScript, fix the line indicated
- `Invalid call` / `method not found` — wrong node type or API usage, look up the class via `Skill(skill="godot-api")`
- `Cannot infer type` — `:=` used with `instantiate()` or polymorphic math functions, see type inference rules
- Script hangs — missing `quit()` call in scene builder; kill the process and add `quit()`

## Project Memory

Read `MEMORY.md` before starting work — it contains discoveries from previous tasks. After completing your task, write back what worked, what failed, and technical specifics later tasks will need.

## Visual Debugging

When something looks wrong, isolate in a throwaway `test/debug_{issue}.gd` with minimal nodes. Capture and use `Skill(skill="visual-qa")` in question mode.

- **Animation failures** — #1 silent failure source. Always capture multi-frame (3-5s at 10 FPS) and ask about motion between frames. Check: frozen pose, wrong animation, blend jumps, AnimationPlayer/Tree conflicts.
- **3D object not visible** — checklist: (1) print position in `_ready()`, (2) add debug emissive sphere, (3) check camera direction with `look_at()`, (4) check occlusion, (5) check scale, (6) check material alpha.
- **Physics not working** — capture sequence, check collision shapes exist. RigidBodies silently fail without them.
- **UI broken** — capture and ask VQA about overlap, cutoff, or off-screen positioning.
- **Shader/material** — ask VQA "Are any surfaces showing magenta, checkerboard, or default grey?"
