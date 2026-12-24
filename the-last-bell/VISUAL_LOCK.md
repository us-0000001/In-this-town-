# THE LAST BELL — VISUAL LOCK

Status: LOCKED — preserve the original approved build.

## Source of truth
- Baseline file: `the-last-bell/index.html`
- Baseline commit: `a3b9d58`
- Baseline file blob SHA: `00b466f73e3b038c6d1546cc43db861b97afef1e`
- Original browser game uses Three.js 0.160.0.
- Visual style: Roblox-inspired blocky 3D characters and environment.

## Character model construction
The existing `avatar()` function is the source of truth for the original character look. Preserve its geometry, dimensions, proportions, materials, colors, face placement, hair construction, clothing, accessories and character-specific details exactly unless the owner explicitly approves a visual change.

Original model construction includes:
- Block torso: 1.02 × 1.05 × 0.58
- Square head: 0.78 × 0.82 × 0.72
- Layered block hair with character-specific branches
- Two block eyes, eyebrows and subtle mouth
- Separate block arms, hands, legs and shoes
- Existing shirt, pants, skin, hair and shoe material colors
- Existing Aiden-specific shoulder/back detail and Jay-specific shirt detail

Do not replace this with newly generated character art, generic avatars, different hairstyles, faces, outfits, body proportions or color palettes.

## Existing named models in the baseline
- Aiden Carter
- Mia Brooks
- Jay Wilson
- Ethan Cole
- Ms. Harper
- Principal Anderson

Names do not authorize changing their appearances. Their current model parameters and construction in the baseline code remain authoritative.

## Environment visual lock
Preserve the baseline scene layout and existing visual construction:
- Green ground plane and grey road network
- Existing residential house placement, dimensions, roof and wall materials
- Existing trees and shop buildings
- Existing campus paving, academic blocks and main building
- Existing courtyard benches
- Existing classroom, board, windows and desk arrangement
- Existing scene lighting, sky, fog, camera framing and rendering style

Do not rename, relocate, replace or redesign the town, campus, academy buildings, classroom or streets without explicit approval.

## Safe improvement policy
Allowed without changing the visual identity:
- Fix JavaScript/runtime errors
- Improve collision and interaction reliability
- Improve objective progression and dialogue state handling
- Improve mobile input reliability and performance
- Improve accessibility and UI responsiveness while retaining the current HUD identity
- Add tests, diagnostics and documentation

Not allowed without explicit approval:
- Character redesign or replacement
- Changes to face, hair, clothes, body shape, proportions or colors
- Rebuilding or replacing the town/campus/classroom
- Changing the art direction, lighting palette or overall composition
- Rewriting the established storyline or character identities

## Required workflow
1. Read this file and the baseline code before every visual or character-related change.
2. Make a backup/commit before edits.
3. Keep changes narrowly scoped.
4. Compare the result against the baseline.
5. Never claim visual verification unless the updated game has actually been rendered and inspected.
