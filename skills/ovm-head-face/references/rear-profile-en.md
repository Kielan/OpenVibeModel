# Layered Comparison of the Rear Head Profile in Top View (Technique: “What Defines the Silhouette of the Back of the Head?”)

> When the back of the head appears pointed at the center and tapers too quickly on both sides in a direct overhead view, or when adding volume to the rear hair causes the overall width in front view to drift, use this method to separate and quantitatively diagnose the **bare head shell** and the **outer edges of the hair clumps**.

**Table of Contents**: [1. Hide the Hair and Inspect the Bare Head, Then Check the Hair Roots Using Three Lines and a Rear Three-Quarter View](#1-hide-the-hair-and-inspect-the-bare-head-then-check-the-hair-roots-using-three-lines-and-a-rear-three-quarter-view) · [2. Quantitative Measurement with `rear_profile.py`](#2-quantitative-measurement-with-rear_profilepy) · [3. Operating Limits and Common Interpretation Pitfalls](#3-operating-limits-and-common-interpretation-pitfalls) · [4. Interpret the Results Before Deciding What to Adjust](#4-interpret-the-results-before-deciding-what-to-adjust)

---

## 1. Hide the Hair and Inspect the Bare Head, Then Check the Hair Roots Using Three Lines and a Rear Three-Quarter View

1. **Hide the hair first**: If the bare head itself appears pointed in top view, return to [cranium-and-proportions.md](cranium-and-proportions.md) and inspect the occipital cross-sections and transverse cross-sections of the cranial shell. Do not attempt to conceal a pointed head shell by adding more hair.
2. **If the head appears pointed only when the hair is visible**: Retain a before-adjustment screenshot from the same camera angle. In top view, draw **three parallel lines** along the front-to-back direction — one through the rear head's midline and the other two through the left and right sloping edges where additional volume is most needed.
3. **Record intersections and identify the responsible hair clumps**: On each line, record the last (rearmost `+Y`) intersection with the head shell and with the hair, respectively, and identify which hair clump actually defines the outermost hair edge.
4. **Always switch to a rear three-quarter view to confirm the hair root positions**: **The outermost point on the top-view silhouette may be the tip of a hair clump extending from farther away**, rather than a root attached to the scalp directly beneath it. Pulling that point aggressively without checking its root can easily detach the entire hair clump or disrupt the flow of its side profile.

---

## 2. Quantitative Measurement with `rear_profile.py`

When an exact comparison of before-and-after changes is required, first ensure that the target meshes are in **Object Mode (`OBJECT`)** and save the current project in place. Then run the script `ovm-review-tech/scripts/rear_profile.py`, provided by `ovm-review-tech`, in read-only fashion on the file with the same pose (simply output `before.json` before the adjustment and `after.json` afterward; there is no need to create separate parallel `.blend` copies). The script requires the character to face world **`−Y`**, with the top of the head pointing toward **`+Z`**, and measures the maximum world **`+Y`** value in top view. The following examples assume that the midline is at `X = 0`, the unit scale is `1`, and the two lateral sampling lines are `80 mm` from the midline (replace these values and the collection/object names according to the actual dimensions and coordinates):

```sh
# 1. Hair clumps organized into collections (--hair is repeatable; supports child collections and root collections that do not contain skin)
blender -b --factory-startup --disable-autoexec before.blend \
  --python-exit-code 1 --python <ovm-review-tech>/scripts/rear_profile.py \
  -- --skin "Head" --hair "Crown" --hair "Nape" --x -0.08 0 0.08 --out work/rear_before.json

# 2. Flat scene (head shell and hair clumps share the root Scene Collection; no need to change the original collection hierarchy): use the repeatable --hair-object option instead
blender -b --factory-startup --disable-autoexec flat.blend \
  --python-exit-code 1 --python <ovm-review-tech>/scripts/rear_profile.py \
  -- --skin "InnerCap" --hair-object "Hair_UpperHood" --x -0.08 0 0.08 --out work/rear_flat.json
```

---

## 3. Operating Limits and Common Interpretation Pitfalls

- **Object and collection selection**: `--skin` specifies a head-shell mesh visible in the current view layer; `--hair` specifies a hair-clump collection (including child collections, with support for matching root collections that do not contain skin). In a scene with a flat hierarchy, use the repeatable `--hair-object` option to specify individual hair-clump mesh names directly (at least one `--hair` or `--hair-object` argument must be provided). Before running the script, confirm that all selected objects are visible in the current view layer and are in **Object Mode**. **Exclude collars, outlines, and other unrelated surfaces**.
- **Hair types outside the scope of this inspection**: **Curves that have not been converted to meshes, separate Instances, and Particle Hair are outside the scope of this inspection**. If the hairstyle uses any of these forms, convert them to meshes in a temporary copy or perform a separate visual comparison. Never interpret an empty result as evidence of unobstructed geometry.
- **Evaluation and the effects of `Simplify`**: Both `--x` and the output coordinates use Blender world units and account for object transforms. The script evaluates the current frame and viewport modifiers, interpolating along triangle edges. The report's `viewport_subsurf_levels` field lists the enabled viewport subdivision levels of the selected objects, but **actual evaluation is still affected by the scene's simplification settings (`Simplify`)**.
- **Sampling and output rules**: The `--x` sampling positions are automatically sorted and deduplicated. A line with no intersection is recorded as `null`. When multiple objects tie at the same `Y` value, the object whose name sorts first is selected. Omitting `--out` prints the results only. When `--out` is specified, the destination file must not already exist by default (explicitly add `--force` to overwrite an existing file).
- **Strict alignment between before-and-after versions**: After making adjustments, save the project in place and use a new output JSON filename. Maintain **identical world coordinates, view layers, poses, hair-clump collections, subdivision levels, and units**. Compare `hair.y` between the two reports at each `X` position, then verify that `skin.y` has remained unchanged.
- **The actual meaning of `hair_minus_skin_y`**: Within a single report, `hair_minus_skin_y` is the difference between the two layers' top-view projections and may be negative. **The two values may originate at different heights (`Z`), so their difference must not be interpreted directly as the actual distance between the hair roots and the scalp**.
- **False rear-edge measurements when the head shell is connected to the shoulders and back**: If `--skin` refers to a single continuous body mesh containing the head, neck, shoulders, and back, the rearmost `+Y` point in top view may lie on the **back or shoulder blade** rather than the occipital region of the head! Before using the results, always confirm which part of the skin actually defines the rear edge along that `X` sampling line (if necessary, separate the head region in a temporary copy or compare against the side view to confirm its height).

---

## 4. Interpret the Results Before Deciding What to Adjust

1. **The midline remains essentially unchanged, the hair edges on both sides move backward, and the bare head remains unchanged**: This satisfies the goal of rounding out only the two sides. Next, return to the **front view and remeasure the total width including the hair**, preventing the effort to round out the back of the head from making the front silhouette excessively wide.
2. **`hair.object` has changed**: This means that **a different hair clump** now defines the outermost silhouette along that sampling line. **Never interpret the difference between the before-and-after `hair.y` values as the displacement of the same vertex!** Return to the roots and midsections of the hair clumps (see [hair-craft.md](hair-craft.md)) and inspect occlusion relationships and gaps between layers.
3. **All three sampling lines produce suitable measurements, but a gap is still visible from the rear three-quarter view**: **Add extra `--x` sampling lines on both sides of the gap and switch to a rear-side viewing angle to inspect the inner hair clumps**. The top-view silhouette records only the outermost envelope points; it cannot inspect internal gaps, hair-root attachment, or interpenetration between layers.
