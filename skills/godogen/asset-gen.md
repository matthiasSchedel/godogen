# Asset Generator

Generate PNG images (Gemini or xAI Grok) and GLB 3D models (Tripo3D) from text prompts.

## Setup

Before first generation, bootstrap the environment:

```bash
# Create venv (pip3 is blocked by PEP 668 on macOS):
python3 -m venv .venv && source .venv/bin/activate
uv pip install google-genai xai-sdk requests numpy pillow

# Load API keys (asset_gen.py reads os.environ, not .env):
export $(grep -v '^#' .env | xargs)
```

Every subsequent Bash call that runs `asset_gen.py` must activate the venv and export env vars:
`source .venv/bin/activate && export $(grep -v '^#' .env | xargs) && python3 ...`

## Style persistence — STYLE.json

After `reference.png` is approved, write `STYLE.json` at project root:

```json
{"palette": ["#1a4d6b", "#e8c55a", ...], "art_direction": "hand-painted 90s iso-strategy, warm Mediterranean, chunky painted textures"}
```

Every generation prompt MUST prepend `{art_direction}. Palette: {palette joined}. ` to the template. Update `STYLE.json` only when art direction deliberately changes.

## Models

| Model | Flag | Cost | Best for |
|-------|------|------|----------|
| `gemini-3.1-flash-image-preview` | `--model gemini` | 5-15¢ (by size: 512=5¢, 1K=7¢, 2K=10¢, 4K=15¢) | Precise prompt following — references, characters, backgrounds, 3D refs |
| `grok-imagine-image` | `--model grok` | 2¢ | Textures, simple objects, item kits — high quality but imprecise |

Default is `grok`. Switch to `gemini` when precision matters.

## CLI Reference

Tools live at `${CLAUDE_SKILL_DIR}/tools/`. Run from the project root.

### Generate image (2-15 cents)

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py image \
  --prompt "the full prompt" -o assets/img/car.png
```

`--model` (default `grok`): `grok` (2¢), `gemini` (5-15¢ by size)
`--size` (default `1K`): Grok: `1K`, `2K`. Gemini: `512`, `1K`, `2K`, `4K`.
`--aspect-ratio` (default `1:1`): varies by backend — both support `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`

### Remove background

Read `${CLAUDE_SKILL_DIR}/rembg.md` for full guide.

### Generate animated sprite (7¢ ref + 7¢/pose + 5¢/sec video)

Workflow: reference → pose frame → video → slice → loop trim → rembg.

**Step 1: Reference image (7¢ — Gemini)**

Gemini 1K, 1:1, neutral pose, solid BG — same color strategy as for rembg. Review carefully: this image anchors all subsequent poses and videos.

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py image \
  --model gemini --size 1K \
  --prompt "knight in armor, neutral standing pose, facing right, solid dark-green background" \
  --aspect-ratio 1:1 -o assets/img/knight_ref.png
```

**Step 2: Pose frame (7¢ — Gemini)**

Image-to-image edit: feed the reference, prompt only for the action/pose. Gemini is preferred here — the pose must match the prompt precisely since it anchors the video.

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py image \
  --model gemini \
  --prompt "walking to the right, mid-stride pose, side view, solid dark-green background" \
  --image assets/img/knight_ref.png \
  --aspect-ratio 1:1 -o assets/img/knight_walk_pose.png
```

**Step 3: Generate video**

Feed the pose frame (not the reference) as the starting image. Prompt focuses on the motion, not appearance. Choose duration to fit the action — 2s for walk/run cycles, longer for complex actions.

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py video \
  --prompt "walking to the right, smooth walk cycle, solid dark-green background" \
  --image assets/img/knight_walk_pose.png \
  --duration 2 -o assets/video/knight_walk.mp4
```

`--duration` (1-15 seconds), `--resolution` (default `720p`): `720p`, `480p`

Always use `720p`. Fall back to `480p` only if 720p fails.

**Step 4: Extract frames**

```bash
mkdir -p assets/video/knight_walk_frames
ffmpeg -i assets/video/knight_walk.mp4 -vsync 0 assets/video/knight_walk_frames/%04d.png
```

**Step 5: Loop trim (looping animations only)**

For walk/run/idle cycles, find the best loop point. Picks top similarity candidates, deduplicates nearby frames, then chooses the latest (longest clip). Uses 7-frame window to avoid half-cycle cuts, falls back to 1-frame, then whole clip. Skip for one-shot animations (attack, death, jump).

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/find_loop_frame.py assets/video/knight_walk_frames/
```

Output: `{"loop_frame": 54, "similarity": 0.9983, "window": 7, "total_frames": 73}`

`window: 0` means no good loop point — use the whole clip. Then delete frames after the loop point, or note the range for the next step.

**Step 6: Batch background removal** (see `rembg.md` for full guide)

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/rembg_matting.py \
  --batch assets/video/knight_walk_frames/ \
  -o assets/img/knight_walk/
```

**Step 7: Additional animations**

Repeat from step 2 using the same reference image. Each new animation costs 7¢ (Gemini pose) + video duration × 5¢.

### Convert image to GLB (40-50 cents)

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py glb \
  --image assets/img/car.png -o assets/glb/car.glb
```

`--quality`: `default` (P1, 50¢) or `high` (v3.1 + HD textures, 40¢)

### Set budget

```bash
python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py set_budget 500
```

Sets the generation budget to 500 cents. All subsequent generations check remaining budget and reject if insufficient. CRITICAL: only call once at the start, and only when the user explicitly provides a budget.

### Output format

JSON to stdout: `{"ok": true, "path": "assets/img/car.png", "cost_cents": 7}`

On failure: `{"ok": false, "error": "...", "cost_cents": 0}`

Progress and API client output goes to stderr. **Redirect stderr to a temp file** to keep context clean — read it only on failure:
```bash
_log=$(mktemp)
result=$(python3 ${CLAUDE_SKILL_DIR}/tools/asset_gen.py image --prompt "..." -o path.png 2>"$_log") || tail -20 "$_log"
```

## Small sprites problem

Minimum generation resolution is 1K. A 1024px image downscaled to 64px or even 128px loses all fine detail and looks muddy. Mitigations:

1. **Avoid tiny display sizes.** Design game elements at 128px+ where possible. If a sprite must be small in-game, question whether it needs to be a generated image at all (a colored rectangle or simple shape drawn in code may read better at that size).
2. **Generate a kit image** — put multiple objects on one 1K image (e.g. 4 items in a 2x2 layout, each occupying ~512px) and crop the regions you need. More pixels per object = cleaner downscale.
3. **Prompt for bold, simple forms.** When the target display size is small, explicitly ask for: thick outlines, flat colors, minimal fine detail, exaggerated proportions. These survive downscaling; intricate textures don't.

## Prompt Templates

For assets needing transparency, read `${CLAUDE_SKILL_DIR}/rembg.md` first.

**Loading/title background** (scenic PNG — loading/title/pause screens only, never under gameplay):
`{description in art style}. {composition}. Scenic painting, no HUD, no gameplay sprites.`
→ `--size 2K --aspect-ratio 16:9 --model gemini`

**Tile atlas (gameplay terrain):**
`4x4 tile atlas, 16 equal square cells, top-down orthographic game map tiles for {game}. {art direction}. Each tile is a SEAMLESS TILEABLE terrain chunk at world-map zoom — each cell ≈ {N}m of ground. Low macro detail, no dominant center feature, edges flow continuously so adjacent copies tile without visible seams. Row 1: 4 {type1} variants. Row 2: 4 {type2}. Row 3: 4 {type3}. Row 4: 4 {type4}. No text, labels, buildings, characters, sprites, or HUD.`
→ `--size 2K --aspect-ratio 1:1 --model gemini`

Slice with `grid_slice.py --grid 4x4`, trim 8px per side (removes atlas gridlines), then seam-check each base tile as a 3×3 PIL composite. If seams visible, regenerate. Transitions do NOT go in this atlas — generate separately or use Godot autotile from the bases.

**Isometric orientation set:**
`2x2 grid, {subject} from 4 camera angles — top-left NE, top-right NW, bottom-left SE, bottom-right SW. Same object, only camera angle varies. Solid {bg_color} background.`
→ `--size 2K --aspect-ratio 1:1 --model gemini`

Slice: `grid_slice.py --grid 2x2 --names "ne,nw,se,sw"`. For 8 directions, use 4×2 grid with n,ne,e,se,s,sw,w,nw.

**HUD overlay (authored PNG):**
`Game HUD overlay, 1280×720, transparent background, flat vector UI. {panels with positions: top-left resource bar with icons + empty count slots, top-right action button "{label}", bottom-center hint area}. Semi-opaque dark rounded rectangles behind panels. {palette}. Count slots are empty rectangles — no text.`
→ `--size 2K --aspect-ratio 16:9 --model gemini`

Render as `CanvasLayer > TextureRect` (`EXPAND_IGNORE_SIZE` + `STRETCH_KEEP_ASPECT_COVERED`). Dynamic values (counters, button state) as `Label`/`AtlasTexture` slots over the painted rectangles. **Use this for any HUD with ≥3 panels** — runtime Control trees drift.

**Texture:** `{name}, {description}. Top-down view, uniform lighting, no shadows, seamless tileable texture, clean edges.` No rembg needed — textures tile directly.

**Sprite/object:** `{name}, {description}. Centered on a solid {bg_color} background.` (Use `--model gemini` for characters/precise design)

**Variant from reference:** `{what to change}` + `--image path_ref.png`

**Item kit (2¢ for 4 items):** `{item1}, {item2}, {item3}, {item4}. 2x2 grid layout, each item centered in its cell, solid {bg_color} background.`
Slice: `python3 ${CLAUDE_SKILL_DIR}/tools/grid_slice.py path_grid.png -o assets/img/items/ --grid 2x2 --names "sword,shield,potion,helm"`

**3D model reference:** `3D model reference of {name}. {description}. 3/4 front elevated camera angle, solid white background, soft diffused studio lighting, matte material finish, single centered subject, no shadows on background.`
Then `glb --image ... -o ...` — do NOT rembg; Tripo3D needs the solid white bg.

**Animated sprite ref:** `{name}, {description}. Neutral standing pose, facing right, centered on a solid {bg_color} background.`
**Pose:** `{action pose}, side view, solid {bg_color} background.`
**Video:** `{action}, smooth animation. Solid {bg_color} background.`

## Visual Pitfalls

- **Direction/orientation** — for side-view sprites, generate one direction and flip with `sprite.flip_h`. For iso sprites, use the orientation-set template — flip_h breaks iso perspective.
- **Video size consistency** — image assets (1024px) vs video frames (~720px): resize to smallest before rembg. `magick input.png -resize 720x720 -filter Lanczos output.png`
- **Animation playback** — video-extracted frames are 24fps. Set frame duration to `1.0/24 = 0.042s`.
- **Image-to-image prompting** — don't re-describe the subject; focus on what's different. Re-describing competes with the visual reference.
- Review PNGs before GLB conversion — a bad image wastes 30+ cents on GLB.
- Generate images in parallel. Convert GLBs in parallel.
