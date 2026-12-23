# Engine and VFX research

## Engine recommendation

| Project | License | Fit for Veil Hamlet |
|---|---|---|
| [Three.js](https://github.com/mrdoob/three.js) ([license](https://github.com/mrdoob/three.js/blob/dev/LICENSE), [docs](https://threejs.org/docs/)) | MIT | Selected: orthographic rendering, texture atlases, sprite layers, procedural visual effects, future 2.5D rendering. Gameplay collision and animation state logic is authored separately. |
| [Phaser](https://github.com/phaserjs/phaser) ([license](https://github.com/phaserjs/phaser/blob/master/LICENSE.md), [Arcade physics](https://phaser.io/oss/docs/phaser/concepts/physics/arcade), [animation docs](https://phaser.io/oss/docs/phaser/concepts/animations)) | MIT | Excellent for a predominantly 2D game and conventional arcade collision. Not imported: Three.js is the project's chosen renderer. |

The initial test uses pinned Three.js r160 so older graphics hardware can use its legacy WebGL support, with a Canvas2D fallback if needed. Its license is embedded in the finished HTML and included with the editable sources. All raster assets and code are embedded, with no runtime Internet dependency. Consider newer Three.js releases only after graphics-device testing.

## VFX candidates

The VFX specialist inspected the official pages in the cloud browser and closed temporary tabs after research.

- [three.quarks](https://github.com/Alchemist0823/three.quarks) — MIT particle runtime for Three.js, with ribbon trails, billboard stretch, and lifecycle curves. Good reference for future larger combat effects. [License](https://github.com/Alchemist0823/three.quarks/blob/master/LICENSE).
- [Kenney Particle Pack](https://kenney.nl/assets/particle-pack) — CC0 particles suitable for dust, glints, and impact textures. Broad reusable reference, not a ready-made sword slash.
- **Implemented direction:** original procedurally rendered layered blade ribbon, finite impact sparks, grounded dash dust and motion echoes. Combat decides when hit effects fire; the visuals do not apply damage.

No third-party VFX art or particle-engine code was imported. Source links are research references; the current prototype has original effects and a single rendering dependency, Three.js.
