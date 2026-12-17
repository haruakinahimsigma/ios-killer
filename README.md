# WEB CRASHER 3000 — Cosmic Engine

A browser-based procedural cosmic playground built with Three.js.

## Features
- Procedural starfield and nebula environment
- Stylized black hole with animated accretion disk
- Procedural torus knots, Klein-bottle surfaces, hypercube projections, and monumental rings
- Adjustable object count, world scale, star density, black-hole parameters, palette, and render quality
- Orbit camera with drag, zoom, and pan
- Live FPS, frame-time, draw-call, triangle, and object counters
- Pause and reset-view controls

## Run locally
Serve this folder over HTTP (ES modules require a local web server), then open the local URL. The Three.js modules are loaded from jsDelivr.

## GitHub Pages
The `Deploy to GitHub Pages` workflow publishes the repository root whenever changes are pushed to `main`.

## Notes
- GPU timing is intentionally reported as unavailable because browsers do not expose a consistent cross-browser GPU timer.
- FPS is sampled four times per second; frame timing is measured every rendered frame.
- Rendering quality is capped to preserve browser responsiveness. Performance varies by device and browser.
