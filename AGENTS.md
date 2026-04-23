# AGENTS.md

## Project Overview

Single-page browser app that uses webcam hand tracking to overlay Naruto/Sasuke visual effects on detected hands. Built as a static HTML project with no build system, bundler, or package manager.

## Tech Stack

- **Vanilla HTML/CSS/JavaScript** — single `index.html` file, no frameworks
- **MediaPipe Hands** — hand landmark detection via CDN (`@mediapipe/hands`)
- **MediaPipe Camera Utils** — webcam capture via CDN (`@mediapipe/camera_utils`)
- **MediaPipe Drawing Utils** — skeleton rendering via CDN (`@mediapipe/drawing_utils`)

All dependencies are loaded from `cdn.jsdelivr.net` at runtime. There is no `package.json`, no npm, no build step.

## How to Run

Open `index.html` directly in a browser (or serve it via any static file server). A webcam is required. The page requests camera permission on load.

```
# Any static server works, e.g.:
python -m http.server 8000
npx serve .
```

## Project Structure

```
index.html          # Entire application (HTML + CSS + JS in one file)
assets/
  naruto.mp4        # VFX overlay video for left hand (Naruto Rasengan)
  sasuke.mp4        # VFX overlay video for right hand (Sasuke Chidori)
README.md           # User-facing usage instructions
AGENTS.md           # This file
```

## Code Organization (index.html)

Everything lives in a single file:

1. **`<head>`** — CDN script imports, inline `<style>` block
2. **`<body>`** — DOM elements: webcam `<video>`, overlay `<canvas>`, darkness filter `<div>`, two effect `<video>` elements
3. **`<script>`** — All application logic:
   - **`checkOpen(pts)`** — Determines if a hand is "open" by comparing fingertip-to-wrist distances vs PIP-to-wrist distances. Returns `true` if ≥3 fingers are extended.
   - **`onResults(res)`** — MediaPipe callback. Draws hand skeleton on canvas, manages power charge (`pwr[]` array), positions and shows/hides VFX videos over detected hands.
   - **Hands setup** — Configures MediaPipe with 2-hand tracking, model complexity 1, detection/tracking confidence 0.65.
   - **Camera setup** — 1280×720 resolution, continuously sends frames to MediaPipe.

## Key Patterns & Conventions

- **Mirrored display**: The webcam feed and canvas are CSS-flipped with `transform: scaleX(-1)`. Hand position calculations account for this by using `(1 - x)` for horizontal placement.
- **Hand labeling**: MediaPipe labels are from the camera's perspective (mirrored). `label === 'Right'` maps to the user's *left* hand visually. The code maps Right→Sasuke (index 1), Left→Naruto (index 0).
- **Power charge/decay**: `pwr[]` ramps up by `+0.05` per frame when hand is open, decays by `-0.15` when closed. Clamped to `[0, 1]`. Controls VFX opacity.
- **VFX blending**: Effect videos use `mix-blend-mode: screen` so dark pixels become transparent.
- **Darkness overlay**: A semi-transparent `<div>` with `mix-blend-mode: multiply` darkens the scene for better VFX contrast.
- **Short variable names**: `n` = Naruto video element, `s` = Sasuke video element, `h` = Hands instance, `ctx` = canvas 2D context, `pts` = hand landmark points.

## Gotchas

- **No build/lint/test system**: There are no commands to build, test, or lint. Changes are made directly to `index.html`.
- **All logic in one file**: Any refactoring must account for the fact that HTML, CSS, and JS are co-located in `index.html`.
- **CDN dependency**: If `cdn.jsdelivr.net` is down or blocked, the app won't load. There are no local fallback copies of MediaPipe.
- **Camera required**: The app will fail silently or show a black screen if no webcam is available or permission is denied.
- **Video assets are large**: The `.mp4` files in `assets/` are binary video files; don't attempt to read/edit them as text.
- **Coordinate mirroring**: When positioning elements based on hand landmarks, always remember the CSS `scaleX(-1)` flip. Horizontal positions must be inverted (`1 - x`).

## Making Changes

- **Adding new hand gestures**: Extend or duplicate `checkOpen()` with different finger-counting logic. The landmark indices follow the [MediaPipe hand model](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker): wrist=0, thumb tip=4, index tip=8, middle tip=12, ring tip=16, pinky tip=20.
- **Adding new VFX**: Add a new `<video>` element with `class="fx"`, a corresponding `.mp4` in `assets/`, and wire it into `onResults()` following the existing pattern for `n`/`s`.
- **Changing detection sensitivity**: Adjust `minDetectionConfidence` and `minTrackingConfidence` (currently 0.65) in `h.setOptions()`.
- **Changing charge/decay speed**: Modify the `0.05` (charge) and `-0.15` (decay) values in `onResults()`.
