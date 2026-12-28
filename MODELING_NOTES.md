# Ford Mustang Shelby GT500 — revised Blockbench model

## Latest revision
- Reduced front and rear glazing to thin, recessed panes. The windshield atlas tile uses partial alpha so the cockpit remains visible through the front glass.
- Reduced side window area and added structural pillars and roof rails.
- Moved all four wheels inward and reduced their width so tyres sit within the body.
- Added segmented semicircular fender flares and dark inner wheel-arch liners around each tyre.
- Added continuous closed-door side skins, shoulder covers, sill panels and roof seam caps to close visible gaps.
- Rebuilt both side mirror mounts with body-mounted bases and support arms. The rear-view mirror is fixed beneath the roof inside the cabin.
- Rebuilt the cockpit: layered dashboard, gauge cluster, central display, DVD slot, Music controls, paired speakers, glovebox, 67 plaque, HVAC dials, centre tunnel, automatic selector, cupholders, footwell mats, pedals and detailed driver/passenger bucket seats with bolsters, inserts, headrests, belt straps and red piping.
- Rebuilt the three-spoke steering wheel and hanging Christmas tree.
- First-person setup contains only two arms (dark sleeves and hands), with no torso.

## Files
- `models/Ford_Mustang_Shelby_GT500.bbmodel` — editable Blockbench project.
- `textures/mustang_atlas.png` — 128×128 texture atlas; glass uses alpha transparency.

## Animation tracks
- `Steering • turn left 90°`
- `Steering • turn right 90°`
- `Automatic transmission • shift`

Steering and gear selector have separate animation groups and can be blended independently by the eventual game-side controller. Both groups are preserved in the Blockbench outliner.

## Format / integration
The repository still does not specify a Minecraft version, mod loader or runtime entity implementation. This deliverable is a Blockbench free-model project, not yet a compiled Forge/Fabric/NeoForge/Bedrock mod. It has not been tested inside Minecraft.
