# VSBM Fractal Lab

A browser-based WebGL fractal shader playground.

## Features
- Original-style BM fractal kernel as the default
- Additional Mandelbulb, trigonometric, folded-cube, and Julia-style modes
- Adjustable fractal power, iterations, color palette, lighting, ray samples, and resolution
- Low, Balanced, High, and Ultra rendering-load presets
- Mouse and touch orbit controls with zoom
- Live FPS and frame-time counters
- Pause, reset view, and a short performance sample

## Run locally
Serve this folder over HTTP and open it in a WebGL-capable browser.

## GitHub Pages
The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the repository root when changes are pushed to `main`.

## Performance
The FPS counter measures the browser animation loop. Performance varies with device, browser, and selected rendering settings. Ultra mode can be demanding; lower the resolution or ray samples if rendering becomes slow.
