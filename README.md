# Veil Hamlet

An original Murim cultivation action RPG in early development. The first stage is a local training hamlet for testing combat feel and directional movement before building the cultivation and world systems.

## Overview

- **Engine:** Three.js, packaged offline in HTML5.
- **Status:** Prototype 02: Claude animation and input update integrated (local only).
- **Repository:** [itzRealEzra/VeilHamlet](https://github.com/itzRealEzra/VeilHamlet)
- **Documentation:** [GitHub Pages](https://itzrealezra.github.io/VeilHamlet/)
- **Release branch:** `main` only.

See [Overview and design draft](docs/OVERVIEW.md), [Engine and VFX research](docs/RESEARCH.md), and [Prototype QA](docs/QA.md).

## Development workflow

1. Read available project skills and supplied references before implementation.
2. Swarm useful independent work in parallel.
3. Build, test, review, improve and verify the result.
4. Update relevant Markdown with completed work and known issues.
5. Commit tested changes, push to `main`, and verify GitHub Pages after each completed task.

The test world is **local HTML5 only**. The public repository and Pages site document the project; private test files, source art, dependency caches and secrets stay out of the public release. The game is not a public online demo.

## Local launch

Open the standalone **Veil Hamlet - Local Test.html** from the project directory. No build server or network is required. Three.js is the normal renderer; positively identified software graphics rendering selects a Canvas fallback. Advanced testing can append `?three=1` or `?canvas=1` to the local file URL.

## Prototype controls

| Input | Action |
|---|---|
| WASD / arrows | Walk |
| Hold Shift | Sprint |
| Space | Dash |
| Left click (M1) | Sword attack |
| Mouse wheel | Camera zoom |
| J | Sword attack in current direction |
| R | Reset training dummy |

## Progress

- Project directory, README and Pages release initialized.
- Offline local prototype with 8-direction sprite, 5 animation states, a repeatable training dummy, town collision, camera zoom and sword VFX.

- Prototype 02: revised gray mannequin poses and contact timing, input buffering, stamina recovery lockout, and mouse HUD focus fixes.
