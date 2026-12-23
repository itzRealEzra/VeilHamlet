# Veil Hamlet — Murim Cultivation RPG

## Overview

**Prototype 01: the training hamlet.** Veil Hamlet is a new Murim cultivation action RPG. Start by making traversal, directional animation and sword combat satisfying before introducing progression or a large world. This is a fresh project separate from earlier prototypes.

### Design pillars

- Explore a small traditional hamlet: clear paths, timber and tiled-roof structures, natural greenery, a practice courtyard.
- Independent sprite animation states, with stable ground anchors and transitions. The first character is a neutral, grayscale, **faceless** sword-wielding base; this is a reusable template, not a final hero costume.
- Directional sword combat that reads clearly: anticipation, a short blade arc, visible impact, recovery. Movement should not make the player slide through buildings.
- Offline-first local HTML5 test world. Everything required to launch the prototype is in a single HTML file. The public repository and Pages site contain documentation, not the playable local-only test.

## Prototype scope

| Feature | Intended behavior |
|---|---|
| Walk | WASD / arrows |
| Sprint | Hold Shift while moving |
| Dash | Space; short directional burst, cooldown |
| Basic sword attack | Left click (M1); aims toward pointer |
| Camera | Follow character; mouse wheel zoom |
| Training dummy | Receives valid attacks, visibly reacts, can reset for repeated testing |
| Town | Camera and occlusion use ground anchors; visible building bases prevent movement where they should |
| Asset pipeline | Directional image atlas plus frame timing; separate ground, props, and dummy graphics; original VFX |

## Future design backlog (not implemented)

- Cultivation: Qi gathering, meridians, realms, breakthrough trials.
- Martial arts: techniques/skills by sect, weapon and stance.
- RPG: inventory, equipment, dialogue, quests and vendors.
- World: roads, wilderness, hostile creatures, dungeons, factions and sect reputation.
- Content: final character designs, outfits, portraits, additional creatures, sound and music.
- Save/load and offline persistence after systems are stable.
- Mobile control and accessibility pass when desktop combat prototype passes.

## Release criteria

1. Single offline HTML file opens directly from disk, no server or external request.
2. Character remains faceless and grayscale, sword visible; direction and distinct animations read at normal zoom.
3. Sprint and dash are faster than walk; M1 only damages dummy in range and facing.
4. Repeated kills/reset, path collision, occlusion, and camera zoom pass input-driven tests.
5. Update this document and the README; commit documentation to main and verify Pages. Keep the local test and working assets out of the public release until specifically requested.

## Prototype 02 — animation and responsiveness

Integrated Ezra’s supplied update: 288 revised grayscale frames retain eight directions and the 144 × 144 tile/ground anchor. Sword silhouette, sprint arm swing, dash pitch and M1 timing were refined. A 180 ms attack/dash input buffer, stamina recovery threshold, and mouse HUD focus return improve responsiveness.
