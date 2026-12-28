# Ford Mustang Shelby GT500 — Blockbench model

This repository originally contained only the visual brief and references, so this first deliverable is an editable **Blockbench free-model project** rather than a loader-specific Java entity.

## Files
- `models/Ford_Mustang_Shelby_GT500.bbmodel` — full editable geometry, outliner groups, embedded atlas, and animation tracks.
- `textures/mustang_atlas.png` — 128×128 pixel-art texture atlas also embedded in the project.

## What is modelled
- Dark graphite fastback body, dual black racing stripes, hood scoop/heat extractor, front fascia, grille, headlights, side mirrors, rear spoiler and rear diffuser.
- Four segmented tyres, alloy multi-spoke rims, brake rotors, red calipers and wheel-arch trim.
- First-person cockpit: cross-spoke steering wheel, automatic shifter (no clutch), dashboard, paired speakers, Music controls, monitor, DVD slot, 67 sticker, rear-view mirror and hanging Christmas tree.
- Three separate red, green and blue DVD props.
- Only two blocky first-person arms (blue sleeves and tan hands); no player torso.

## Animation tracks
- `Steering • turn left 90°`
- `Steering • turn right 90°`
- `Automatic transmission • shift`

The steering and shifter are on separate bone tracks so they can be played together by a controller that supports concurrent animation layers. The right arm is animated along with the shifter.

## Scale and orientation
The model is authored in Blockbench free-model coordinates. The car is about 30 units wide and 68 units long including the rear nitro tips. Front of the car points toward negative Z; Y is up. This is a detailed blocky 3D model, not a photorealistic mesh.

## Integration still needed
The repository did not specify a Minecraft version, loader (Forge/Fabric/NeoForge/Bedrock), or in-game model format, and contains no mod source/build files. Therefore the project is deliberately kept in portable Blockbench format instead of guessing at a runtime API. Once the target Minecraft version, loader, and desired runtime format are known, the model can be exported/adapted and connected to the vehicle entity and first-person animation controller.
