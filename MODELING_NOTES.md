# Ford Mustang Shelby GT500 — revised Blockbench model

## Latest revision
- Reduced and recessed the front and rear glazing to thin panes. The windshield atlas tile now has partial alpha, so the cockpit can be seen through the front glass.
- Reduced side window area and added structural window pillars and roof rails.
- Moved all four wheels inward and reduced their width so tyres sit within the body.
- Added segmented semicircular fender flares and dark inner wheel-arch liners around each tyre.
- Added continuous closed-door side skins, shoulder covers, sill panels and roof seam caps to close the visible gaps.
- Rebuilt both side mirror mounts with body-mounted bases and support arms. The rear-view mirror is now fixed beneath the roof inside the cabin.
- Rebuilt the cockpit: layered full-width dashboard, instrument binnacle and dials, central display, DVD slot, Music controls, paired speakers, glovebox, 67 plaque, HVAC dials, centre tunnel, automatic selector, cupholders, footwell mats and pedals.
- Rebuilt the cross-spoke steering wheel and bucket seats. The hanging Christmas tree sits below the rear-view mirror.
- First-person setup contains only two arms (dark sleeves and hands), with no torso.

## Files
- `models/Ford_Mustang_Shelby_GT500.bbmodel` — editable Blockbench project.
- `textures/mustang_atlas.png` — 128×128 texture atlas; glass uses alpha transparency.

## Animation tracks
- `Steering • turn left 90°`
- `Steering • turn right 90°`
- `Automatic transmission • shift`

Steering and gear selector remain separate animation groups; a runtime animation controller must blend them concurrently when integrated into the vehicle entity.

## Format / integration
The repository still does not specify a Minecraft version, mod loader or runtime entity implementation. This deliverable is a Blockbench free-model project, not yet a compiled Forge/Fabric/NeoForge/Bedrock mod. It has not been tested inside Minecraft.
