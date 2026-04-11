# Asset Planner

Analyze a game, decide what assets it needs, and generate them within a budget.

## Input

The caller provides:
- `budget_cents` — total budget (or remaining budget for iterations)
- For iterations: a specific task description (e.g. "regenerate car model" or "add missing explosion sprite")

The game description is in `PLAN.md` under **Game Description**.

## Setup

Read `${CLAUDE_SKILL_DIR}/asset-gen.md` for CLI reference and prompt templates.

## Workflow

### 1. Analyze inputs → identify visual elements

Read `reference.png` — understand the visual composition: what objects are visible, their proportions, the environment, foreground vs background layers. Use this to inform what assets to generate and at what scale.

Read `STRUCTURE.md` (especially **Asset Hints**) and `PLAN.md` (especially **Assets needed** per task). Cross-reference both with the reference image to build the complete asset list:
- **3D models**: characters, vehicles, key props, buildings — anything that needs geometry
- **Textures**: ground surfaces, walls, UI backgrounds — flat materials that tile
- **Tile atlases**: terrain for any gameplay scene — minimal base-type set (default 2: water + land), sliced into a `TileMap`. See tile-first rule below.
- **Props**: buildings, trees, rocks, crates, deposits — separate reusable sprites placed on tiles. Never painted into a background or tile.
- **Entities**: gameplay sprites (units, fish, enemies), 96px floor. Player-movable entities need orientation sets — see below.
- **HUD overlays**: entire HUD as one authored 1280×720 PNG, dynamic values as slots on top. Prefer over runtime Control trees for ≥3 panels.
- **Loading/title backgrounds**: scenic 1920×1080 panoramas, used ONLY on start/loading/pause screens. Gameplay scenes have no background image.
- **Animated sprites**: characters or objects with multiple actions (walk, attack, idle) — plan the motion graph before generating

Reconcile both — they may overlap or one may mention assets the other missed.

**Tile-first is the default for gameplay scenes.** No scenic background under gameplay — the visible world is terrain layer + props + entities + HUD. Full recipe (mask-composite coastline, seamless variants, WFC): `Skill(skill="game-dev")` → `tile-world.md`.

1. **Minimal tileset, not a full atlas.** Default is 2 types: `water` + `land`. Do NOT pre-generate sand/grass/rock as separate base tiles — express those via props. Only add a third type if gameplay logic requires distinct adjacency rules.
2. **Variant seamlessness** (when multiple variants per type): each variant tiles against itself and against other variants of the same type. Post-process: average boundary pixels across variants → master edge → blend each variant toward it with cosine falloff. Overlay wrap-around noise for interior diversity.
3. **Coastline = mask composite, not per-tile transitions.** Two full-canvas layers (water tile tiled, land tile tiled) composited through one upsampled grid-resolution mask: bicubic resize grid → Gaussian blur (~0.55 × tile px) → add wrap-around value noise → smoothstep remap. Produces one continuous coastline with zero tile-grid staircase. **Do NOT** use per-tile directional gradient masks — adjacent tiles don't cooperate and the staircase comes back.
4. **Placement zones**: per terrain type, list valid props/entities (water → fish/boats/seaweed, land → trees/houses/rocks/shells/flowers).
5. **Props**: reusable sprites, never baked into terrain. Invariants: (a) transparent background via `rembg`; (b) centered on tile center; (c) **bounding box ≤ tile size** — larger structures span multiple tiles. Validate on neutral checker gray, not on a tile.
6. **Companion mask** (lightweight alternative): scenic background + paired 1-bit mask PNG for walkable/placeable zones. Use when the visible world is small and a generated scene works.

**Validation ladder** — each step is a pass/regen gate. **Read the output PNG back via the Read tool** before claiming pass; code review alone misses staircase edges, tile-grid patterns, prop overflow, and mutilated sprites.
1. 3×3 seam check per variant
2. Single prop on neutral gray — transparency, centering, fits within tile
3. Terrain-only world — coastline smooth, no grid staircase
4. Full composition

**Isometric orientation sets** — any player-movable sprite: 4 orientations (NE/NW/SE/SW) as a 2×2 kit, `--model gemini --size 2K`, then `grid_slice.py`. **Caveat:** Gemini can't reliably distinguish NE/NW/SE/SW from prompt alone — verify, and if cells look identical, generate ONE canonical angle and rotate 90°/180°/270° in-engine.

**Entity state graph** — plan once in ASSETS.md, reused across entity types. Priority order:
- **Build animation** = opacity + dust + workers. Phases: empty ground → silhouette at ~25% alpha + dust cloud → full sprite. Do NOT synthesize intermediate geometry (edge-detect outline, bottom-reveal) from the final sprite — mutilation reads as damage, not construction. Distinct half-built geometry must come from Gemini image-to-image at generation time.
- **Damage tiers**: `damaged_25/50/75`, `destroyed` as image-to-image variants of the base.
- **Active states**: `working`, `loading`, `firing` — one loop each.
- **Idle loop** (lowest priority): 1-2s bob/flutter.

### 2. Prioritize and budget

Each asset costs:
- Texture / simple sprite (Grok): 2 cents
- Character / reference / 3D ref (Gemini 1K): 7 cents
- Tile atlas / HUD overlay / loading bg (Gemini 2K): 10 cents
- 3D model: 37 cents (7 cent Gemini image + 30 cent GLB at medium quality)

Animated sprites cost more — budget carefully:
- Reference image (Gemini 1K): 7 cents (once per character — all animations share it)
- Root action (from ref): 7 cent Gemini pose + 5 cents × duration
- Chained action (from predecessor's last frame): 5 cents × duration only
- Example: knight with walk 3s, idle 2s (roots) + attack 2s (chained from walk)
  = 7 (ref) + 22 (walk) + 17 (idle) + 10 (attack) = 56 cents

Prioritize by visual impact — what makes the game recognizable. Cut low-impact assets first if budget is tight. Reserve ~10% of budget for retries.

### 3. Understand art direction

Read the **Art direction** from `ASSETS.md` (written by visual-target). Use it as context when crafting each asset prompt — but do NOT mechanically prepend it. Different asset types need different prompting:
- **Textures/tile atlases** often need no style language at all — describe the material and tiling properties
- **3D model references** need clean studio lighting and neutral presentation; style cues can hurt mesh quality
- **Loading/title backgrounds** benefit most from art direction language
- **Sprites** may need some style cues but adapted to the subject

#### Using image references for consistency

Feed a generated image as `--image` input when subsequent assets need to match it. Identify which assets are **anchors** (generated first, reviewed) and which are **derivatives** (use the anchor as input). Common patterns:

- **Style family** — generate one hero asset, use it as input for the rest of the set (one enemy → all enemies, one tree → all vegetation, one weapon → full arsenal)
- **Multiple views** — front view as input → side, back, 3/4 angle for 3D references or sprite variants
- **Variants** — base object as input → recolors, damaged versions, size variants (red potion → blue, green)
- **Scene coherence** — use the background as input when generating foreground props that should feel part of the same world

Generate anchors first, review, then fan out derivatives in parallel. Budget 1 retry per anchor since derivatives amplify any problems in it.

### 4. Generate images, review, convert to GLBs

Use the asset-gen instructions for prompt templates, CLI commands, and review guidance. Generate all images in parallel, review each PNG, regenerate bad ones (max 1 retry each), then convert approved 3D images to GLBs in parallel.

For animated sprites, generate in dependency order per the Start From column in ASSETS.md — root actions first (parallel), extract frames and trim loops, then chained actions from their predecessors' last frames (parallel).

To prevent cost overruns, a JSON log is automatically maintained that tracks the cost of each request.

#### Common Mistakes

- **Detailed image shrunk to a tile** — see asset-gen.md "Small sprites problem" for mitigations
- **Scenic background under gameplay** — always tile-first for gameplay; scenic bgs are loading/title only
- **Image where procedural drawing works** — pure geometric primitives (health bar rectangles, solid circles) → code. Anything with texture, detail, or style → generated assets

### 5. Write ASSETS.md

Every asset row **must** include a **Size** column — the intended in-game dimensions the coding agent should use when placing this asset.

- **3D models:** target size in meters, e.g. `4m long` (car), `1.8m tall` (character), `0.3m` (coin)
- **Textures:** tile size in meters, e.g. `2m tile` (floor repeats every 2m via UV scale)
- **Backgrounds (pro model):** pixel dimensions to display at, e.g. `1920x1080` (fullscreen), `2560x720` (parallax layer). Mention if it should fill the viewport or scroll.
- **Sprites:** display size in pixels, e.g. `128x128 px` (player), `96x96 px` (item). In-viewport size, not source resolution. **Floor: interactive gameplay entities ≥ 96px shortest side on 1280×720.** Decorative sprites (birds, distant sails) may be smaller.

```markdown
# Assets

**Art direction:** <the art direction string>

## 3D Models

| Name | Description | Size | Image | GLB |
|------|-------------|------|-------|-----|
| car | sedan with spoiler | 4m long | assets/img/car.png | assets/glb/car.glb |

## Textures

| Name | Description | Size | Image |
|------|-------------|------|-------|
| grass | green meadow | 2m tile | assets/img/grass.png |

## Backgrounds

| Name | Description | Size | Image |
|------|-------------|------|-------|
| forest_bg | dense forest panorama | 1920x1080, fullscreen | assets/img/forest_bg.png |

## Sprites

| Name | Description | Size | Image |
|------|-------------|------|-------|
| coin | spinning gold coin | 64x64 px | assets/img/coin.png |

## Animated Sprites

### knight

**Reference:** `assets/img/knight_ref.png`
**Transitions:** idle ↔ walk, walk → attack → idle, walk → jump → land → idle

| Action | Type | Size | Duration | Start From | Frames Dir |
|--------|------|------|----------|------------|------------|
| idle | loop | 128x128 px | 2s | ref | assets/img/knight_idle/ |
| walk | loop | 128x128 px | 3s | ref | assets/img/knight_walk/ |
| attack | one-shot | 128x128 px | 2s | walk | assets/img/knight_attack/ |
| jump | one-shot | 128x128 px | 1s | ref | assets/img/knight_jump/ |
| land | one-shot | 128x128 px | 1s | jump | assets/img/knight_land/ |
```

One reference per character anchors all animations. **Loops** (idle, walk) repeat seamlessly — trimmed to loop point. **One-shots** (attack, death) play once.

**Chaining:** last extracted frame of action A → starting image for action B's video. Maintains visual continuity across transitions and skips the pose step for chained actions. Keep chains short (max 1-2 deep) — each link drifts further from the reference. Prefer ref → pose → video for most actions; only chain when the transition genuinely needs positional continuity (e.g., walk → attack where the stride pose matters).

**Start From column:** `ref` = generate pose from reference, then video from pose. Action name = use that action's last extracted frame as video input directly.

**Background removal:** prompt solid bg color on reference, poses, and video. See rembg.md.

**Generation order:** roots first (parallel) → extract frames + loop trim → chains (parallel) → extract → batch rembg all.

### 6. Update PLAN.md with asset assignments

After generating assets, read PLAN.md and add concrete asset assignments to each task that needs them. For tasks with an **Assets needed** field, replace or augment it with an **Assets:** field listing the actual generated files:

```markdown
- **Assets:**
  - `car` GLB model (`assets/glb/car.glb`) — scale to 4m long
  - `grass` texture (`assets/img/grass.png`) — tile every 2m via UV scale
```

This ensures no asset is lost in the process — every generated file is assigned to the task that uses it. An asset may appear in multiple tasks.
