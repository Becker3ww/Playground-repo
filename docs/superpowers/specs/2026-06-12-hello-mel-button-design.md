# Hello Mel Button App — Design Spec
**Date:** 2026-06-12

## Overview

A single-file web app with one big fun button. When pressed, it shows a Kermit-the-Frog flailing GIF and the message "hello Mel 👋". No build step, no dependencies, no server required.

## Architecture

**Single file:** `index.html` at the repo root. All styles live in a `<style>` block, all behavior in a `<script>` block. Open directly in any browser.

**No external dependencies** — no npm, no framework, no API keys. The only network request is loading the GIF from the Giphy CDN.

## Layout & Visual Design

- Full-viewport dark background (`#1a1a2e`)
- All content centered horizontally and vertically
- Initial state: button only
- Post-click state: button + message + GIF stacked vertically, center-aligned

**Button style (Big & Fun):**
- Shape: pill (high border-radius)
- Colors: hot pink-to-red gradient (`#ff6ec7` → `#ff4757`)
- Label: `🎉 PRESS ME` — bold, uppercase, large font
- Effect: glow box-shadow matching the gradient

## Behavior

1. Page loads showing only the button
2. User clicks the button
3. `hello Mel 👋` text fades in below the button (CSS fade-in transition)
4. Kermit flailing arms GIF bounces in below the message (CSS bounce keyframe)
5. Clicking the button again hides the message + GIF and replays the sequence from step 3

## GIF

**Source:** Giphy CDN — `https://media.giphy.com/media/MaEENvEIReQjO8x9RT/giphy.gif`
Loaded via `<img>` tag. Displayed at a fixed width (e.g. 320px), centered.

## Error Handling

None needed — there are no user inputs, no API calls, and no state to corrupt. If the GIF fails to load (no internet), the page still works; the image simply doesn't display.

## Testing

Manual only — open `index.html` in a browser and verify:
- Button is visible on load
- Click shows message + GIF with animations
- Second click resets and replays correctly
