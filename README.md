# Creatures of Myth & Magic — 3D A5 Booklet Preview

Interactive 3D HTML flipbook preview of the **64-page A5 saddle-stitched booklet** (`148 × 210 mm`, 16 folded A4 sheets: alphabetical order of `print/` with blank `p9` after `Dragon5.png`, custom `p28–p31` Griffin order with `p30–p31` facing Mix-Up Monster spread, and 3 trailing blanks `p62–p64`) built with [Three.js](https://threejs.org/) (bundled locally in `vendor/`, zero CDN dependencies).

## Features
- Realistic curved double-sided page flips with subtle paper stack thickness, gutter shading, and wire saddle-stitch staples at the centerfold (`p32–p33`: `Kraken1.png | Kraken2.png`).
- Click the left/right page to flip, drag outside the book to orbit in 3D, scroll to zoom, or use `←` / `→` / `Space` / `Home` / `End` keys.
- Camera presets: **Read**, **Top**, **Spine**, and **3D** (`1`–`4` keys), plus **Auto** flip tour and **Desk / Studio** lighting toggle.
- Built-in **Print Sheet Inspector** showing the exact physical A4 imposed sheet (`01_front.png`–`16_back.png`) for every visible page.

## Files
- `index.html` — self-contained 3D viewer app
- `pages/p01.webp`–`p64.webp` — web-optimized grayscale A5 page textures (`1119 × 1588 px`)
- `vendor/` — bundled `three@0.170.0` (`three.module.min.js`, `OrbitControls.js`, `THREE_LICENSE`)
