# Grue Island

**Where does blue end?** A tiny 3D island whose sea shades from green shallows to blue deep water, with six numbered buoys running from the shore out to the open sea.

▶ **Play it:** https://bakeyeon.github.io/grue-island/

![Grue Island: a small sandy island with palms and a white cottage, the water turning from green to blue past six buoys](preview.jpg)

## What's on the island

- **The grue sea.** The water colour comes from the depth of the seabed: green over the sand, cyan in between, blue where it gets deep. Six swells, drifting ripples, shore foam, caustics and a Fresnel sky reflection.
- **Day, golden hour and night**, a miniature (tilt-shift) camera, and four viewpoints.
- **⛳ Water hazard, on purpose.** Hit golf balls into the sea. Each buoy zone has its own fish to catch: the seven Color Fish from [The Grue Divide](https://bakeyeon.github.io/colorfish/), with a rare one past buoy 6. After every splash, say whether the water there is green or blue, and the game tells you where your blue starts.
- **🏠 Peek inside.** Click the cottage to find a researcher in one of six moments: buried in papers, fighting LaTeX errors, on the seventh coffee, staring at p = 0.051, asleep on the desk, or at home and wanting to go home.

## Controls

- Drag to orbit, scroll to zoom.
- Golf: <kbd>←</kbd> <kbd>→</kbd> to aim, hold <kbd>Space</kbd> (or the button) and let go to swing.

## How it's made

One HTML file with [Three.js](https://threejs.org/) 0.160 from a CDN: shader water, post-processing (bloom, tilt-shift, vignette) and everything else built from code, with no 3D model files. The fish sprites load from the colorfish project page. Built with Claude Code.

A fun side project by [Kai Park](https://bakeyeon.github.io/).
