<p align="center">
  <img src="assets/banner.svg" alt="BOIDS Canopy — flock together or scatter forever" width="100%">
</p>

<h1 align="center">BOIDS Canopy</h1>

<p align="center"><b>An interactive flocking simulation — hundreds of boids swarm, split, and dodge, on classic Boids rules.</b></p>

<p align="center">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-2ea44f">
  <img alt="p5.js" src="https://img.shields.io/badge/p5.js-ed225d">
  <img alt="Vanilla JS" src="https://img.shields.io/badge/vanilla-JS-f7df1e">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
</p>

Three simple rules — separation, alignment, cohesion — and suddenly you've got a living, breathing flock. **BOIDS Canopy** turns Craig Reynolds' classic algorithm into a lush, tweakable playground where creatures swarm by species, scatter from predators, and panic in a crowd. Equal parts toy, screensaver, and rabbit hole.

## A look inside

<p align="center">
  <img src="assets/screenshot.png" alt="Hundreds of boids flocking across the canopy canvas" width="100%">
</p>

<p align="center"><i>Hundreds of boids, flocking in real time.</i></p>

## What it does

- **340+ color-coded boids** flock by species affinity, with configurable predators that scatter the crowd
- **Drifting obstacles** rotate across the canvas, forcing real-time avoidance
- **Confusion mechanic** breaks cohesion when boids get too crowded — natural-looking panics
- **Screensaver mode** — when idle, a mouse-boid leads the flock around your cursor
- **5 built-in themes** (Canopy, Charcoal, Midnight Blue, Ember, Pearl) plus custom PNG backgrounds
- **Spatial-grid acceleration** keeps it smooth even at high boid counts

## Quick start

Static site — but it loads p5.js from a CDN, so it needs an internet connection.

```bash
git clone https://github.com/Climax53/boids-canopy-sim.git
cd boids-canopy-sim
# open index.html (needs internet for the p5.js CDN)
```

Want it fully offline? Download p5.js and point the `<script>` tag at your local copy.

## Built with

Vanilla JavaScript and [p5.js](https://p5js.org/) for the canvas rendering. No build step.

## License

[MIT](LICENSE)

---

<p align="center"><sub>Made with care as part of <b>Reuben's</b> little toolbox.</sub></p>
