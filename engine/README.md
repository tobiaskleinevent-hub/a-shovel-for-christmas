# Snowfall Engine 0.1
Reusable browser-game engine foundation, extracted from Snowfall Lane V9. The name is provisional. The live V8/V9 pages are unchanged.

## Modules
- controller.js: reusable movement/orbit camera; collision, terrain and footsteps supplied by the game. Extracted from V9, with tests for walking, stopping and finite camera coordinates.
- animation.js: GLB v2 animation reading, linear/step sampling and quaternion interpolation, mannequin-to-Mixamo core bone map. Rest-pose/axis correction and integration still required; not yet a full retargeter.
- Rendering, lighting, procedural world, GPU skinning and snow tracks: currently in ../winter-walk.html, to extract later.
- Current stable visual snapshot: backup-snowfall-v8. V9 source: winter-walk.html, prior commit 53f90bab8e2447ea361747fa587fdceabfea5095.

## Private asset library
ChatGPT Library /Snowfall Engine/Assets/
- Human-Mixamo.glb: 86-joint Mixamo rig, 54,683 triangles, no clips. Mike Alger, CC BY 4.0, https://sketchfab.com/3d-models/rigged-t-pose-human-male-w-50-face-blendshapes-cc7e4596bcd145208a6992c757854c07
- Walk_-_forwards.glb: KinemIQ mannequin, 66 joints per skin, 1.3 s clip, 66 rotation and 1 pelvis translation tracks, 40 rotation keyframes per track. Pelvis translates ~1.36 m in local -Y; source axis conversion and target stride calibration required. No embedded license; confirm rights before public distribution. Binary assets are not published in this repository.

## V10 priorities
1. Retarget walk using rest/world-space corrections, preserve target proportions and remove forward translation from rendered pose.
2. Compare feet against world-space movement, test cycle seam and foot locking.
3. Blend to idle and eventually run with separate authentic clips. Keep camera automatic, no settings menu.
4. Real browser and iPhone performance/visual checks. Snow effects and multiplayer after movement quality.

## V10 walking build
Playable: `winter-walk-v10.html`. Clip is embedded and archived as `engine/walk-mixamo.js` (21 samples, 22 core joints). Bind-space retargeting tested offline against the supplied rig, not yet visually verified in a real browser. Walk source: https://kinemiq.app/animations/walk-forwards/ — Universal Animation Library by Quaternius, CC0 1.0. Human model: Mike Alger, CC BY 4.0 (see above). Changes: retargeted motion, runtime shading. The browser reuses V9's IndexedDB model, or fetches `character.glb` from repository root automatically; binary model not yet hosted. Place the original GLB at that path for zero-upload gameplay. V9 remains unchanged. Fast walk replaces run until a real run clip is available.

## V10.1 bundled player
The original Mike Alger GLB is hosted as 12 validated binary parts in `assets/human-mixamo/` (3,625,292 bytes; SHA-256 `41fd6403464fa58540089ca5b9385fb781c3a004c546789514c58267152febd0`). The V10.1 browser loader joins the bytes, checks the GLB header and SHA-256 where available, then loads the model without user interaction. Model CC BY 4.0, Mike Alger; credit in the game and above. This replaces the earlier manual-upload requirement. Existing V8/V9 files remain untouched.
