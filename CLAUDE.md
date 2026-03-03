# Maxwell's Equations — 3D Slideshow

## Project Overview
Animated 3D HTML slideshow explaining Maxwell's four equations, built with Reveal.js + Three.js.

## Tech Stack
- **Reveal.js 4.6.1** (CDN) — slide framework
- **KaTeX 0.16.9** (CDN) — LaTeX math rendering
- **Three.js r160** (CDN) — WebGL 3D rendering
- No build tools — single HTML file

## File Structure
- `index.html` — entire slideshow (HTML + CSS + Three.js scenes)

## Architecture
- 20 slides with split layout: text (left 55%) + Three.js canvas (right 45%)
- Title and summary slides use full-width 3D background
- One shared Three.js renderer as a fixed overlay (`#three-container`)
- Scene manager: each slide maps to a `data-scene` attribute → `scenes[name]` object
- Each scene has `{ scene, camera, animate(t) }` — animate is called every frame
- On Reveal.js `slidechanged` event, the active scene swaps
- KaTeX renders `$$...$$` and `$...$` delimiters via auto-render

## Color Scheme
- `--accent` (#00bfff) — E fields, primary highlights
- `--accent2` (#ff6ec7) — B fields
- `--accent3` (#7cff7c) — auxiliary (Gauss B, displacement current)
- `--gold` (#ffd700) — important results (c = 1/√μ₀ε₀)

## Conventions
- Scene names match slide topics: `title`, `divergence`, `gaussE`, `faraday`, `emWave`, etc.
- Use `.eq-box` for equation containers with `.pink`, `.green`, `.gold` variants
- Use `.pill.diff` / `.pill.intg` labels for differential/integral forms
- Keep base font at 17px to fit content without overflow

## Running
Open `index.html` in any modern browser (Chrome/Safari recommended for WebGL). No server required.
