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

## Prototype 02 — supplied Claude update

Date: December 23, 2026. Installed exact supplied HTML, 3,788,302 bytes; SHA-256 `f4e8370117cb8c203ffa468e112b8ed1cba750a5b56e9b3a4ee3aa89b7c02af5`. Four hero source files and the exact inline game runtime were synchronized. Previous release and original update inputs remain private and intact.

- 288 frames across eight directions pass alpha, grayscale, margin, socket, and anchor checks. Embedded and standalone PNGs differ in compression only; all decoded RGBA pixels match.
- Nine deterministic tests passed: previous five, input queue late/early attack, queue late/early dash, sprint recovery threshold, and timing alignment of M1 across all eight headings. Hit at 228 ms lies in the intended extended frame, 225–295 ms.
- Verified exact standalone file on the user's Windows PC in Chrome with native Three.js r160; no Internet requests or uncaught application errors. Actual WASD, Shift sprint, Space dash, keyboard zoom and pointer focus behavior passed; actual right-facing attack reduced target health 100→66, while rear-facing attack missed.
- Town, dummy, renderer vendor, HTML shell and detailed VFX unchanged. Full earlier browser repeat-clear results remain recorded above; the same deterministic repeat-clear and collision regressions were rerun.
- Local-only game and supplied Update directory excluded from public Git. Documentation published separately.

## Prototype 03 - 2.5D chibi conversion

- Source: the supplied 30-pose purple/gold chibi sheet plus 16 newly painted front, front-quarter, rear-quarter and rear keys. 288 registered cels (interpolated/deformed from those keys, not 288 independently drawn images), 40 action/direction combinations, 192 x 192 tiles. The former mannequin assets are archived outside the active hero directory.
- Pixel QA: every cel audited, at least 7 px transparent margin, no detached casting socket or rectangular matte; final non-lateral dash distinct from sprint. All eight crescent release cels align with the 228 ms contact.
- 13/13 deterministic runtime tests passed (including movement/collision, dash, authored idle timing, palm position, single depth-aware crescent, hit/respawn).
- 323 browser assertions passed on the exact final file in isolated Windows Chrome: native Three.js r160 and forced Canvas, all 40 real-input action/facing combinations, contact timing, miss, HP 100 -> 66 -> 32 -> 0, automatic respawn and repeat hit, landscape 844 x 390 emulated touch cast/dash. Zero external network requests, page or console errors. Physical iPhone not tested.
- Visual comparison, frame contact sheets and test JSON are saved privately under local/proof/prototype-03. The offline HTML was rebuilt from installed source and matches the verified candidate byte-for-byte (SHA-256 dad46315b6518d9ce10bb6d6bc2199eedbf73cca5d13ab69a4476e13034aa11c). Prior build and assets are preserved in local/backups/prototype-02-before-chibi.
- Release boundary unchanged: public main/Pages are documentation only; test HTML and art are local.
