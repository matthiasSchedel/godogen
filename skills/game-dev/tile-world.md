# Tile World Recipes

Failed approaches are flagged so you don't retry them.

## Minimal tileset

2 types: `water` + `land`. Express sand/grass/rock via props. Add a third base type only when gameplay needs distinct adjacency.

## World generation (heightmap + repair)

1. Multi-octave wrap-around value noise → float heightmap.
2. Percentile thresholds → type grid (2 types: P65 cut).
3. Seed search for target water ratio + minimum island count.
4. Adjacency repair: demote invalid neighbors (`R→G→S→W`). **Re-read cell value inside the inner loop** — stale reads after mid-iteration mutation try to demote W and crash.

`test-new-rules/wfc_archipelago.py`.

## Coastline — mask composite

1. Tile water + land across full canvas (two layers).
2. Coarse grid mask: 1 byte/cell, 0=water, 255=land.
3. Bicubic upsample → Gaussian blur (~0.55 × tile px) → add wrap-around value noise (amp ~50) → smoothstep remap through 100–155.
4. `Image.composite(land, water, mask)`.

`test-new-rules/render_blob_coast.py`.

**Failed:** per-tile directional gradient masks (`render_terrain_v2.py`, `compose_gameplay_v4.py`). Adjacent tiles don't cooperate → staircase.

## Seamless variants (multiple per type)

1. Generate 4 variants via Gemini 2K 4×4 atlas.
2. Average boundary pixels across all variants of a type → `h_master`, `v_master`.
3. Cosine-falloff blend each variant's outer ~18% toward master edges.
4. Wrap-around value noise (strength ~18) on interior.

`test-new-rules/tile_seamless_v2.py`.

## Props

- `rembg` transparent; centered; bbox ≤ tile size; validate on checker gray, not a tile.
- Size cap: `MAX = TILE_PX - 6`. Larger structures span multiple tiles via explicit multi-tile placement.

`test-new-rules/validate_single_prop_v2.py`.

## Build animations — opacity + dust

Phases: empty ground → final sprite at ~25% alpha + dust cloud + worker loop → full sprite. Duration is a runtime parameter; stretch the dust/worker loop.

**Failed:** synthesizing intermediate geometry from the final sprite (edge-detect wireframe, bottom-reveal). The final sprite has no intermediate-state information; mutilation reads as damage, not construction (`anim_build.py`, `anim_build_v2.py`). For real half-built geometry, use Gemini image-to-image at generation time.
