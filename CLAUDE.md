# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Flappy Dude — a single-file Flappy Bird clone rendered on an HTML5 canvas. The entire game (physics, rendering, audio, input, and state machine) lives in `index.html`. There is no build system, no package manager, no dependencies, and no test suite — it's plain vanilla JS in an inline `<script>` tag.

## Development workflow

There are no build/lint/test commands — none exist in this repo. To work on the game:

- Edit `index.html` directly.
- Preview by opening the file in a browser, or serving it locally, e.g. `python3 -m http.server` from the repo root and visiting `http://localhost:8000`.
- There is no bundler/transpiler step; whatever is in the `<script>` tag runs as-is, so keep code broadly browser-compatible (the file already includes a `roundRect` polyfill for older Safari).
- Verify changes by manually playing the game in-browser (tap/click to flap) rather than via automated tests.

## Architecture

Everything is wrapped in a single IIFE inside `index.html`'s `<script>` tag, organized into clearly delimited `// ── Section ──` comment blocks in this order:

1. **Canvas setup** — fixed logical resolution of 288×512 (`LW`/`LH`), scaled up via CSS to fit the actual screen size (`resize()`), with `image-rendering: pixelated` for a crisp pixel-art look. All game logic operates in this fixed logical coordinate space, not screen pixels.
2. **Pixel font** (`DIGITS`, `drawDigit`, `drawNumber`) — a hand-rolled 3×5 bitmap font for rendering the score, since no image/font assets are used anywhere in the game.
3. **Audio** — all sound effects (`sfxFlap`, `sfxScore`, `sfxHit`, `sfxDie`) are synthesized at runtime via the Web Audio API (oscillators + gain envelopes), not audio files. `unlockAudio()` plays a silent buffer on first tap to satisfy mobile autoplay restrictions.
4. **Constants** — tunable physics/layout values (`GRAVITY`, `FLAP_VEL`, `PIPE_SPEED`, `GAP`, `PIPE_DIST`, `GROUND_Y`, etc.) all live together near the top of the game logic. Change gameplay feel here.
5. **State** — a small set of module-level variables (`state`, `vy`, `birdY`, `score`, `best`, `pipes`, etc.) hold all game state; `reset()` reinitializes them. `best` is persisted to `localStorage` under the key `fb_bird_best`.
6. **Drawing functions** — `drawMonkey` (the player sprite, entirely procedural via canvas paths/fills — no sprite sheet), `drawPipe`, `drawBg` (parallax clouds + city silhouette), `drawGround`, `drawPanel`/`drawTitle`/`drawGetReady`/`drawGameOver` (UI overlays).
7. **Collision** — `collides(pipe)` does simple AABB-style checks between the bird and a pipe's top/bottom rects.
8. **Main loop** — `loop(ts)` runs via `requestAnimationFrame`, using a fixed-timestep accumulator (`tick()` called 1–3 times per frame based on elapsed time) so physics stays consistent regardless of actual frame rate, followed by a single `render()` call.

### Game state machine

The `state` variable drives everything and only takes these values, advanced by `onTap()` (triggered on `touchstart`/`mousedown`):

```
title → getready → playing → dying → dead → (tap) → getready → ...
```

- `title`: idle bird hover, waiting for first tap.
- `getready`: bird reset, waiting for tap to actually start (first tap also triggers the first flap).
- `playing`: physics/scrolling/collision all active; pipes spawn at a fixed distance (`PIPE_DIST`) rather than a fixed time interval.
- `dying`: post-collision falling animation with a hit flash, transitions to `dead` after `deadFrames` elapse.
- `dead`: game-over panel with score/best, tap resets back to `getready`.

When modifying gameplay, check both `tick()` (physics/logic per state) and `render()` (what's drawn per state) — behavior for each state is split across both functions.
