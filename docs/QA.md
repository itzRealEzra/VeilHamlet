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

## Prototype 03.1 - movement flicker

The original exact build reproduced intermittent whole-pose swaps during sustained walking/sprinting. Source-frame QA identified a worst crown jump of 23.14 atlas px and up to 51.43% high-contrast head flash. The corrected 3840 x 4032 atlas has 416 addresses (16 walk and 16 sprint cels per direction). Independent sprite QA verified all 256 moving samples/loop boundaries, worst crown jump 0.05 atlas px, seam 0.00 px, high-contrast head flash 0.36%, and 160 unchanged idle/dash/cast cell pixels, timings and sockets. The gait remains animated.

Runtime now preserves stride phase across walk/sprint, stabilizes analog heading and deadzone decisions, and uses trilinear hero minification on supported WebGL2; Canvas uses adaptive smoothing. Seventeen deterministic regression checks passed, including contact, collision, direction changes and phase continuity.

Exact final candidate tested in real isolated Windows Chrome at 100% zoom across 32 actual input routes (eight headings, walk/sprint, Three.js and Canvas). Each displayed all 16 cels, including wrap; no blank sprites, external requests or runtime errors. Worst measured screen-space purple silhouette centroid jump: native Three.js 14.27 -> 1.33 px and Canvas 14.65 -> 3.10 px. Stop/start, diagonal steering and sprint transitions passed. This establishes a substantial reduction in measured movement flicker, not a guarantee of zero monitor/driver-specific artifacts. Physical iOS not tested.

Local proof: local/proof/prototype-03-movement-fix (actual 60 fps comparison MP4, frame strips, complete motion reports and sprite GIFs). Previous build preserved in local/backups/prototype-03-before-movement-fix. Installed source rebuild equals tested candidate: SHA-256 1d39018d49a6b8274b9df3c754881751f19cb8b90653a53164425cec67bb8e03. Public release remains documentation only.

## Prototype 04 - fresh original articulated chibi

- The new moon-hairpin cultivator uses five newly painted source facings and three mirrored counterparts. Short split jacket, trousers, visible boots, separate articulated limbs and underpainted overlaps replace the prior character raster. 592 unique 160 x 160 cells, 3840 x 4000 RGBA atlas; 560 action cells and 32 start/settle cells. All 40 action/direction clips include 24 walk and 24 sprint frames per direction; no stale source-painting swaps.
- Independent pixel checks passed: 9px minimum gutter for the 560 action cells and 12px for the 32 transition cells, zero detached limb-sized components, clipping or transparent RGB contamination. New cells append without altering the 560 fresh action cells. Source visual inspection at gameplay scale and all loop seams passed. 272 optically tracked planted transitions passed, no marker off boot art, maximum p95 tracked drift 1.44 world pixels.
- Start uses two 40 ms single-pose articulated intermediates with immediate root movement. Stop uses visually matched reverse settling with stationary root; M1 and dash can interrupt. Worst entry silhouette change reduced approximately 40% to 12.5% across all idle phases. Abrupt extreme sprint stops still have a larger intentional pose change (worst 42.1% to 33.1%); not a claim of absolutely zero pose change, or a guarantee against monitor/driver-specific flicker.
- All 25 deterministic tests passed. Exact offline Windows Chrome QA passed 307 end-to-end assertions, all 32 sustained walk/sprint routes (eight facings x two gaits x two backends), all 32 entry/settle cases, all five actions at 70%, 100%, and 170% camera zoom, no blank/clipped visible pixels in proof, max measured finite-cel planted drift 2.838 world px. Both Three.js r160 and Canvas verified, timed M1 100 -> 66 -> 32 -> 0, respawn/re-hit, touch controls in emulation. No external requests or runtime/console errors. Physical phone not tested.
- Private exact launcher SHA-256 d3e8ce2ea3501572f1e70c63c4747e65adf8262a3bc14694d32f99b7e0b408f2; verified byte-identical rebuild. Proof and reports under local/proof/prototype-04. Previous version retained in local/backups/prototype-031-before-new-chibi. Only documentation goes to public main/Pages.
