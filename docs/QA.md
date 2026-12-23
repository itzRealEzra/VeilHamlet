# Prototype 01 — quality assurance

Date: December 23, 2026. The tested local HTML is 3,714,237 bytes, SHA-256 `18f094a52df2da70ca6e58ac664b193166fbb756d6b89d4ab2f2a40ca309a5f1`.

## Verified

- Standalone launch from an empty directory using `file://`; the only file was the tested HTML. Zero HTTP requests or uncaught errors during the independent combat route.
- Eight directions and five animation clips (idle, walk, sprint, dash, M1). Pixel audit: all 288 embedded transparent atlas cells fit within their borders and are grayscale; authored sword grip and foot contact validated.
- Actual keyboard route to the training yard. Clicking away from the enemy failed to damage it; aimed M1 reduced HP from 100 → 66 → 32 → 0 twice in one session with automatic respawn.
- Five deterministic gameplay tests passed: directions and diagonal normalization, timed one-contact attacks, repeat clears, walk/sprint/dash, wall and river bounds, and manual/automatic target restore beneath the hero (outward exit, renewed collider for outside approaches).
- Actual browser reset and departure after the second defeat confirmed; trapped overlap deliberately tested in the same-code deterministic regression.
- Independent native Three.js r160 VFX test: 16 rendered proof frames, eight sword directions, hit effect expiry and sorting, bounded particles, no remote requests. Blade-contact socket matched to within 0.36 world pixels on 16 probes.
- Native Three.js prior build rendered actual scene and an M1 arc, plus measured W movement, faster Shift sprint and Space dash. The final renderer change adds off-camera culling and auto fallback on known software WebGL; the cloud's software graphics selected Canvas for the exact final full combat playtest.

## Limitations / next pass

- Collision and zoom exist in the final runtime; the broad browser route for every terrain/zoom case exceeded cloud harness timing, so those exhaustive visual checks are not claimed as passed. Wall/shoreline logic passed deterministic tests; the town's independent footprint and navigation checks passed.
- Physical Windows GPU performance and physical touchscreen testing are not measured here. Cloud software WebGL ran slowly; the local fallback prioritizes playability with simplified effects.
- This is a gameplay draft: no cultivation progression, quests, equipment, or sound yet.
- The public GitHub Pages site contains project documentation only. The playable test remains local.
