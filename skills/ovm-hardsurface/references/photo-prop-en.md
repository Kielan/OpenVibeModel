# From Multiple Reference Photos to a Handheld Prop

Start by identifying a line that determines how the object is used. On an electric guitar, follow a string from the bridge to the nut, then toward the tuning peg. The components along this path constrain one another. If one component changes, follow the same path to identify neighboring parts that need to be checked again. For a hinged box, follow the hinge axis to determine the lid's swept volume.

## Extracting Reusable Dimensions from Photographs

1. Assign a purpose to each image. Use the front view to establish the centerline, hole positions, and silhouette; use the rear view to identify cover plates and through-hole exits; and use oblique views to inspect edge tapering and occlusion. Mark asymmetric fixed components first to avoid reversing left and right in the rear view. Calibrate each image independently, using only coplanar points for correction. Knobs that protrude above the face of the body exhibit parallax.
2. Establish local coordinates and units. For this S561 modeling project, the nominal bridge line serves as the longitudinal origin, with the positive direction extending toward the nut. The transverse origin is the center of the string group, and height is measured outward from the face of the body. Perform geometric calculations in millimeters and convert units consistently when importing into the scene. Record construction parameters, observations from photographs, and unmeasured estimates separately. If a side view is unavailable, retain the ability to adjust body thickness, edge bevel width, and headstock angle.
3. Reserve a set of points that were not used in calibration for independent verification. If deviations across an entire row of points increase toward the far end, check perspective and units first. If only one point deviates, inspect the local offset of that component. Do not apply the pixel scale of a front-view photograph to the rear view.

## Let the Structure Determine Component Separation

- **Outer shell.** Lay out several cross-sectional loops inward from the outer silhouette, calculate the front and rear surface heights separately, and join them with sidewalls. Use grazing highlights to inspect the narrowest part of the waist and the two pointed horns. If pinching occurs, check whether the inset outlines intersect before adjusting local cross-section spacing.
- **Blind recesses and through-holes.** Construct the pickup cavity by connecting the boundary of the body's face to the recess lip, sidewalls, and floor in sequence. String-through holes transition from small openings on the front to counterbores on the rear, with both openings incorporated into the surface topology. Use cross sections to confirm that the passages are connected and check whether an extra face covers the floor of a recess. Keep independent pivots for removable components.
- **Repeated components.** Separate array positions from individual component offsets. In this example, the nominal scale length is 648 mm, and the distance from the nominal bridge line to the nth fret is `648 × 2^(-n/12)` mm. The 12th and 24th frets are at 324 and 162 mm, respectively. When measuring from the nut, subtract this value from the total scale length. Individual saddle compensation should change only the string contact points; do not shift the entire fret array.
- **Continuous paths.** String spacing at the bridge and nut is 10.5 and 7.03 mm, respectively. Trace each string from its rear through-hole, over its saddle, through its nut slot, and onto its tuning post. Raise the centerline by the string radius. Check the left-to-right order from the front, the relationship between the fret wires and the undersides of the strings from the side, and whether any bends are unsupported from oblique angles. Holes and tuning posts on an angled headstock share the headstock's local coordinate system.

## From the Workbench to the Character

Keep only one set of geometry in the source collection. Use instances in the character scene, saving separate transforms for the back-carried and playing configurations. Align the bridge, neck, and both hands first, then adjust the elbows, shoulders, and clothing. If the origin, scale, or axis orientation of the source asset changes, recalculate all grip points. Test switching between configurations according to [Close-Body Object Holding and Restoration](../../ovm-rig-perform/references/interaction-and-handoffs.md#贴身持物与还原).

Inspect the visible meshes in the source scene. The following is an example rule for two independent test pieces, in a scene where one Blender unit represents one meter. Replace the rule and object names with the actual project values. Do not apply this clearance to the saddle contact surfaces.

```json
{"pairs":[{"a":"Plate","b":"Knob","min_mm":0.5,"max_mm":1.5}]}
```

Load the rule using the `--rules` argument of [check_hardsurface.py](../../ovm-review-tech/scripts/check_hardsurface.py). Verify the actual matched object pairs, distances, and classifications. If components are missing or calculations are skipped, retain their unverified status. List connections that should make contact, those that require clearance, and those that permit interpenetration separately. After inspecting the assembly, check contacts again in the character scene. The outer empty object of a collection instance cannot substitute for its internal meshes. Record directional clearances of character clothing panels, surface distances between two rigid components, and manufacturing tolerances separately.

This case study validated the visual result and test placement on the character. The assembly tolerances, string tension, and intonation of a physical guitar were not measured.
