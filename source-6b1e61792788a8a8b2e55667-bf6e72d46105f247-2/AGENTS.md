# AGENTS.md

## Architecture
- Static site, no build step. `netlify.toml` publishes `public/`.
- `public/index.html` holds all markup, CSS and the game script (an IIFE). Rendering: a low-res pixel buffer canvas is upscaled with nearest-neighbour onto `#gameCanvas`, then an edge blur + vignette pass.
- Sprites live in `public/img/`. `ASSET_BASE = 'img/'` prefixes every asset path.
  - Base sprites: listed in `CONFIG.assets`.
  - Outfit-matched couple poses: `img/poses/<pose>_b<0|1>_g<1-3><j|n>.png` (boy jacket, girl style, girl jacket). Built by `getPoseOutfitKey`.

## Loading
- `init()` loads every image (base + all 72 outfit poses) via `loadImage` (decode() + retries) before hiding the loading veil. The loading bar (`#loadingVeil`) tracks real progress, capped by a minimum duration so it is visible even when cached.
- `getPoseSprite` returns the outfit pose, else the generic pose, else `null`; `draw()` falls back to drawing the two idle characters when it gets `null`, so the couple never disappears.

## Conventions / gotchas
- Never cache a failed `Image` as the sprite: only `loadImage` writes to `gameState.images`, and only on success. (An earlier version cached broken `poses/...` requests, which made hug/kiss vanish on phones after changing outfits.)
- UI text is Russian; keep the pixel-art style (stepped animations, monospace UI font).
