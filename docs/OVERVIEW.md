# Veil Hamlet: design and scope

## Overview

The first playable area is a traditional training hamlet. Follow the main road to a practice courtyard, move around the Straw Sentinel, and aim a short-range cast. This slice is for judging movement, character readability and contact timing before adding larger RPG systems.

## Character direction: 2.5D chibi

The supplied sheet establishes the character: gold crown, dark hair, purple layered robes, and a violet hand-cast crescent. Keep that silhouette and casting hand when completing missing views. A foreshortened or mirrored view is not a new character. Do not return to the gray 3D-looking mannequin, add a sword to the caster, or expose the original sheet on the public site.

The orthographic town uses painted layers. The hero is a flat animated sprite: her ground anchor and her position relative to each building decide what appears in front. The test is whether she can pass behind an eave while her feet stay planted, not simply whether the sprite looks smaller when moving up-screen.

| Element | Behavior |
|---|---|
| Idle and walk | Distinct breathing and eight-direction travel clips; timing in milliseconds |
| Sprint and dash | Shift while moving to sprint; Space launches a short burst along the input/facing direction |
| Violet Crescent | M1 casts toward the pointer; J casts toward current facing. The hand releases first, then the crescent and impact read separately |
| Straw Sentinel | 100 HP; 34 damage per valid cast, once per cast; resets after defeat or R |
| Camera and collision | Follow, zoom, ground-only footprints and depth sorting by feet |
| Delivery | One offline HTML5 file locally; only documentation goes to GitHub Pages |

## Acceptance checks

1. Open the installed HTML directly from disk with networking disabled.
2. At normal zoom, inspect all five actions across eight facings. Check the crown, face, flowing robes and casting hand; look for matte fringes, wrong-facing afterimages and drifting feet.
3. Check a blink against its authored duration and a cast against the release cel. Valid damage occurs once at 228 ms during a 485 ms cast. A rear-facing or out-of-range cast must miss.
4. Defeat the sentinel, wait for automatic recovery, and repeat without reloading. Check dash, roofs, boundaries and camera zoom in the finished build.
5. Confirm the same character and crescent appear with hardware Three.js and forced Canvas. The compatibility mode may simplify dust and impact flecks. Record observed results in [QA](QA.md); acceptance criteria are not pass claims.

## Backlog (not implemented)

Qi gathering, meridians, realms and breakthroughs; sect techniques; inventory, quests, vendors and dialogue; roads and wilderness encounters; outfit and creature variants, audio, persistence, and physical-device accessibility testing.

## Earlier prototypes

**Prototype 01** established the hamlet, camera and dummy benchmark using an unpainted faceless sword mannequin. It is a historical reference, not the current art brief.

**Prototype 02** integrated Ezra's supplied update: 288 revised grayscale frames retained eight directions and the 144 × 144 tile/ground anchor. Sword silhouette, sprint arm swing, dash pitch and M1 timing were refined. A 180 ms attack/dash input buffer, stamina recovery threshold, and mouse HUD focus return improved responsiveness. These control improvements carry forward; the sword and mannequin do not.

## Prototype 03.1 - gait continuity

The old movement animation switched between independently painted standing, walking and flying keys halfway through some cycles, causing visible pose flashes. Use one corresponding facing and gait illustration per loop, with separate foot, knee, wrist, pelvis, hair and hem motion around a registered crown. Sixteen frames per walk/sprint direction retain their original 680/512 ms cycle duration. Idle, dash and cast remain the same. Keep animation phase during walk/sprint transitions and heading changes, and use adaptive filtering for the shrinking character. Do not introduce whole-pose flashes, double silhouettes or abrupt resets in future character assets.
