# Veil Hamlet

A Murim cultivation action RPG built around a small training town. In the local test world, guide a moon-hairpin chibi cultivator through the hamlet and practice **Violet Crescent**, a short-range hand cast, against the Straw Sentinel.

**Current direction: 2.5D chibi.** The original moon-hairpin cultivator wears a split plum jacket, trousers and boots, with a violet palm cast. Her directional sprite atlas is generated from a layered, articulated two-dimensional puppet, not a 3D character mesh. Three.js renders the orthographic town, ground contact, and overlaps with buildings. Cultivation progression is planned, not part of the training build.

## Play locally

Open **Veil Hamlet - Local Test.html** in the project directory. The HTML contains the game; no server, installation, or network is needed. Three.js is the normal renderer. If WebGL is unavailable or reports software rasterization, Canvas 2D uses the same character, controls and spell. To select a renderer for testing, append `?three=1` or `?canvas=1` to the file URL.

| Input | Action |
|---|---|
| WASD / arrows | Walk in eight directions |
| Shift + move | Sprint |
| Space | Dash in the movement or facing direction |
| Left click (M1) / J | Cast toward the pointer / cast in the current facing direction |
| Mouse wheel or + / -; 0 | Zoom; restore default zoom |
| R | Reset the training dummy |

## Project and releases

- [Design and scope](docs/OVERVIEW.md) · [Engine and VFX research](docs/RESEARCH.md) · [QA record](docs/QA.md)
- [Repository](https://github.com/itzRealEzra/VeilHamlet) · [Documentation site](https://itzrealezra.github.io/VeilHamlet/)
- The test world is **local HTML5 only**. GitHub and Pages publish documentation on `main`, not the game, source artwork, or private working files.
- Read available project skills and supplied references; divide independent work, build, test and review; update Markdown before publishing verified documentation.

## Version history

- **Prototype 01:** Local training town, movement, camera zoom and repeatable dummy combat using a development sword mannequin.
- **Prototype 02:** Revised gray mannequin poses, sword timing, 180 ms input buffer, sprint recovery and mouse HUD focus fixes.
- **Prototype 03:** The crowned chibi cultivator replaces the mannequin as the character direction. Idle, walk, sprint, dash and cast are separate actions. Violet Crescent replaces the sword attack; the town and repeatable training loop are retained.

- **Prototype 03.1:** Movement flicker fixed. Walk and sprint have 16 phase-continuous paper-sprite cels per direction (416 total atlas cels); idle, dash and Violet Crescent are unchanged. Directional hysteresis and stable footfall phase reduce abrupt transitions. Verified in native Three.js and Canvas on Windows.


- **Prototype 04:** Fresh original Violet Crescent cultivator, with five painted facings and three mirrored counterparts. Separately articulated limbs, visible boot support and distance-driven gait replace full-painting swaps. Walk and sprint each have 24 cels per facing; two additional intermediate poses per gait and heading bring the atlas to 592 cels. Entry and settle use single connected silhouettes. The local-only release gate is recorded in [QA](docs/QA.md).

## Character animation principles

Preserve the same outfit and anatomical registration throughout a clip. Calibrate the visible planted soles against actual travel, re-test stop/start and direction changes, and ensure the casting palm stays attached at the hit frame. A change of facing is intentional; spontaneous changes of source face, hair or silhouette within a facing are not.
