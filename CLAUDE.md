# Maxwell's Equations Slideshow

## Project Overview
An animated HTML slideshow explaining Maxwell's four equations of electromagnetism, built with Reveal.js.

## Tech Stack
- **Reveal.js 4.6.1** — Presentation framework (loaded via CDN)
- **KaTeX 0.16.9** — LaTeX math rendering (loaded via CDN)
- **Vanilla JS Canvas API** — All animations are hand-written canvas drawings
- No build tools, no dependencies to install — single HTML file

## File Structure
- `maxwell-equations.html` — The entire slideshow (HTML + CSS + JS in one file)

## Architecture
- 16 slides covering: Maxwell bio, vector calculus prerequisites, all 4 equations (differential + integral forms), displacement current, EM waves, spectrum, applications, summary
- Each canvas animation runs its own `requestAnimationFrame` loop
- KaTeX renders all `$$...$$` and `$...$` delimiters via `auto-render`
- Reveal.js handles navigation, fragments, transitions, and scaling

## Conventions
- Canvas IDs match their slide topic (e.g., `gaussECanvas`, `faradayCanvas`, `waveCanvas`)
- Color scheme: `--accent` (blue) for E fields, `--accent2` (pink) for B fields, `--accent3` (green) for misc, `--gold` for highlights
- Use `.eq-box` class for equation containers, with `.pink`, `.green`, `.gold` variants
- Use `.cols` for two-column layouts, `.eq-grid` for equation card grids
- Keep base font at 18px to fit content on screen without overflow

## Running
Open `maxwell-equations.html` in any modern browser. No server required.
