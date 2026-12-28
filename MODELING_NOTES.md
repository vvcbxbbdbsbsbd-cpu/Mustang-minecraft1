# Ford Mustang Shelby GT500 — smooth body and revised cockpit

## Visual revision
- Kept the original Shelby GT500 silhouette, dual racing stripes, hood scoop, spoiler and rear diffuser. Slightly lifted the graphite body brightness and sharpened the silver/chrome highlights without changing its dark overall look.
- Replaced the large rectangular chassis/hood/door/roof slabs with a multi-section low-poly mesh shell and an arched roof crown. The body profile tapers at the nose and tail, has softer shoulders, and includes shaped wheel-arch cut-outs.
- Added curved mesh fender lips around all four tyres; the wheel assemblies remain tucked inside the body.
- Replaced flat glass blocks with thin, two-sided mesh panes fitted to the front/rear windshield frame rails and the side-window openings. The atlas glass swatch is translucent so the cockpit can be seen through the windscreen.
- Kept the door gaps as narrow visual seam lines rather than open spaces.

## Cockpit rebuilt and repositioned
- Moved the dashboard/control faces to the cabin-facing side so the screen, gauges and buttons are not pushed out beyond the windshield.
- Rebuilt the gauge binnacle, three instrument dials, central multimedia display, DVD slot/eject, Music controls, centre vents, stereo speakers, glovebox, 67 plaque, HVAC dials, tunnel, automatic selector, cupholders, footwell mats and pedals.
- Repositioned the steering wheel pivot and added a short steering column connecting it toward the dashboard.
- Reattached the rear-view mirror to the roof and kept the hanging Christmas tree below it.

## Steve-inspired driver limbs
- Added two broad Minecraft-style arms with a turquoise shirt, sleeve cuffs, brown forearms and block hands.
- Added seated driver legs with blue trousers, articulated knee/shin segments, dark shoes and soles.
- The pixel-art limb palette is drawn into unused texture-atlas tiles; it follows the familiar Steve colour scheme without importing a third-party skin file.
- Added a separate `Driver • press accelerator` animation track. Steering and shifter tracks remain independent, allowing the vehicle-side controller to blend them.

## Files
- `models/Ford_Mustang_Shelby_GT500.bbmodel` — editable Blockbench Generic Model project.
- `textures/mustang_atlas.png` — 128×128 texture atlas; includes translucent glass and the Steve-inspired limb palette.

## Important format note
The project is Blockbench **Generic Model / Free** format because it now uses custom mesh geometry for the smoother body and glass. Blockbench documents that Generic Model supports custom meshes, but it is not itself a Minecraft runtime format. This is still an editable modelling source, not a compiled mod. Before exporting to a Minecraft mod, the target version/loader and the required runtime format must be known, and mesh parts may need conversion to supported geometry.
