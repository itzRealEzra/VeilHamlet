# Veil Hamlet: design and scope

## Overview

The first playable area is a traditional training hamlet. Follow the main road to a practice courtyard, move around the Straw Sentinel, and aim a short-range cast. This slice is for judging movement, character readability and contact timing before adding larger RPG systems.

## Character direction: 2.5D chibi

The current character brief is a newly illustrated Violet Crescent disciple: dark plum hair tied in a bun, a small crescent hairpin, short split plum-and-gold jacket, trousers and visible boots. The new original sheet was generated from scratch for this iteration, independently of the earlier crowned cultivator. Five underlying front, front-quarter, side, rear-quarter and rear paintings supply all eight facings with three corresponding mirrors. A mirrored view is not a different costume or character. Do not return to the gray 3D-looking mannequin, add a sword, or expose private art on the public site.

Animate the limbs rather than cycling unrelated full-body paintings. Build a single connected sprite per cel from overlapping painted parts with consistent joints and filled underpainting. Preserve leg and arm continuity, hair/face registration and front/rear occlusion, including when the silhouette becomes compact at mid-stride. Keep motion distinct from idle and dash rather than making an entire torso bob or slide. Draw only one active character silhouette; transitions must not double the body or create ghost limbs.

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
2. At normal zoom, inspect all five actions across eight facings. Check the bun, crescent hairpin, face, jacket, both boots and casting palm; look for matte fringes, exposed cut edges, detached pixels or limbs, wrong-facing afterimages and drifting soles.
3. Check a blink against its authored duration and a cast against the release cel. Valid damage occurs once at 228 ms during a 485 ms cast. A rear-facing or out-of-range cast must miss.
4. Defeat the sentinel, wait for automatic recovery, and repeat without reloading. Check dash, roofs, boundaries and camera zoom in the finished build.
5. Confirm the same character and crescent appear with hardware Three.js and forced Canvas. The compatibility mode may simplify dust and impact flecks.
6. Inspect every source cel at native resolution: check transparent gutters on four sides, no outside matte or clipped anatomy, and no unintended disconnected components or sudden pose swap. Watch gait, wrap, start, stop, walk/sprint and turn transitions in actual gameplay, including at 70%, 100% and 170% zoom where feasible. Test support/passing/lift and verify visible boot soles against declared stance markers.
7. A paused or blocked player must not continue skating through the walk cycle. The first movement input must respond immediately; releasing it must stop root translation. Check the settle pose and its ability to be interrupted by movement, cast or dash. Verify controls and camera/terrain behavior in isolation.
8. Record final exact artifact hash, unit test counts, independently observed routes and actual visuals in [QA](QA.md); acceptance criteria are not pass claims. Keep the previous working launcher and source privately recoverable.

## Backlog (not implemented)

Qi gathering, meridians, realms and breakthroughs; sect techniques; inventory, quests, vendors and dialogue; roads and wilderness encounters; outfit and creature variants, audio, persistence, and physical-device accessibility testing.

## Earlier prototypes

**Prototype 01** established the hamlet, camera and dummy benchmark using an unpainted faceless sword mannequin. It is a historical reference, not the current art brief.

**Prototype 02** integrated Ezra's supplied update: 288 revised grayscale frames retained eight directions and the 144 × 144 tile/ground anchor. Sword silhouette, sprint arm swing, dash pitch and M1 timing were refined. A 180 ms attack/dash input buffer, stamina recovery threshold, and mouse HUD focus return improved responsiveness. These control improvements carry forward; the sword and mannequin do not.

## Prototype 03.1 - gait continuity

The old movement animation switched between independently painted standing, walking and flying keys halfway through some cycles, causing visible pose flashes. Use one corresponding facing and gait illustration per loop, with separate foot, knee, wrist, pelvis, hair and hem motion around a registered crown. Sixteen frames per walk/sprint direction retain their original 680/512 ms cycle duration. Idle, dash and cast remain the same. Keep animation phase during walk/sprint transitions and heading changes, and use adaptive filtering for the shrinking character. Do not introduce whole-pose flashes, double silhouettes or abrupt resets in future character assets.


## Prototype 04 - original articulated chibi

- Source design: independent original artwork with a fresh, compact silhouette; five distinct underlying viewpoints and three consistent mirrors, not the old crown-and-robe painting.
- Art pipeline: hand-register shoulder, elbow, wrist, palm, hip, knee, ankle, heel, toe and sole in the source. Extract overlapping textured parts and reconstruct covered limbs where necessary. Rig motion on those joints and bake an antialiased sprite atlas. The 160 x 160 cels retain a fixed ground-origin register at (80, 126); artwork must have clear margins and a consistent apparent scale.
- Gait: 24 walk and 24 sprint cels per direction. Alternating planted and swinging feet are encoded in per-cel support markers. Use measured support travel to calibrate world stride, advance gait by *actual* root travel, and account for the shorter projected stride toward/away from the camera. Keep phase across walk/sprint switches. An obstructed root must not endlessly march in place.
- Transitions: author coherent intermediate entry/settle poses from the same rig. Prefer a visually matching phase, never a crossfade of competing whole-body paintings. The 80 ms (40 + 40 ms) entry plays while root movement starts immediately, then transfers to a calibrated cyclic gait phase. Stop keeps the root immediately stationary and uses one or two reverse intermediate poses chosen for visual similarity to the last phase. Hard direction or speed changes may still produce discrete silhouette changes; no double-body crossfades are used.
- Palm cast: the art shows the connected hand and hand seal; the shared Violet Crescent effect starts from the palm at the contact cel. Attack range, damage and timing, collision, existing dash, locality, and renderer fallbacks remain in the established training scope.
