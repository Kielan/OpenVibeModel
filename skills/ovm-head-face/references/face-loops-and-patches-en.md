# Eye and Mouth Loops, Surface Patch Connections, and Intermediate Deformation Troubleshooting

The first principle of facial topology is **to establish the moving boundaries before filling in the rest of the face**. Concentrate quad density and continuous edge flow around the eye openings, lip opening, and nasolabial transition, where substantial sliding, folding, and stretching actually occur, rather than allowing a meaningless uniform grid to run indiscriminately through the corners of the eyes and mouth.

## 1. Begin on One Side: Establish the Moving Boundaries First

For example, assume the head's local `X` axis runs from side to side, `Z` points upward, and `−Y` points forward. Begin by defining the neutral eye openings and lip opening, together with their required ranges of motion. Even for a static character, temporary shape keys that can be reset to zero or a temporary mesh duplicate within the scene can be used to move vertices and examine deformation clearance (there is no need to save a separate `.blend` copy). When modifying an existing face, explicitly identify the **eye corners, gaze, mouth shape, and symmetry** that must be preserved.

1. **Establish landmarks**: In the front view, mark the inner and outer eye corners, upper eyelid apex, lower eyelid transition, mouth corner, and foremost chin point. In the side view, mark the nasal root, nose tip, nasal base, lip peaks, lip opening, and underside of the chin. The front view provides `X` and `Z`, while the side view provides `Y` and `Z`. If only a single front-view image is available, explicitly record the **rearward offset of the outer eye corners** and **mouth-corner depth** as inferred values, then repeatedly validate them against the three-quarter silhouette.
2. **Outline the eye opening**: Extrude from the inner eye corner along the upper eyelid to the outer eye corner, then follow the lower eyelid back toward the inner corner. Connect the final vertex to the existing starting vertex with the last edge, so **each eye corner shares a single vertex**. Insert an independent curved eye surface first (see [eye-craft.md](eye-craft.md) for eyeball geometry selection), then adjust the eyelid-rim depth vertex by vertex. Extend outward to form the eyelids and orbital rim, and turn inward to create **physical eyelid-rim thickness** and the **inner orbital wall**. Connect the outer eyelid loops to the brow ridge and cheekbone region. Construct the lash line separately; **the actual eye opening must remain clearly visible even when the lash line is hidden**.
3. **Preserve the lip opening**: `Upper lip center → mouth corner on one side → lower lip center` is an open chain. Both center vertices lie on `X = 0` and are welded to their respective mirrored counterparts, **but the upper and lower lip center vertices remain separate from one another**. Extend outward to create the lip border and perioral loops, and turn inward to create inner lip thickness (at least 2–3 loops, preventing the opening from looking like a hole in a single sheet of paper from the side). If the mouth must open, continue inward into the cranium to create an enclosed oral cavity (mouth bag), **leaving actual space for the tongue, teeth, and floor of the mouth**. Even a character designed with a **neutral closed mouth must be able to open it slightly for testing** without tearing.
4. **Connect the nose and cheeks**: Build outward from the nasal bridge midline to the nasal alae, connecting to the lower inner orbital rim and outer upper-lip loop respectively. Connect the outer edge of the nasal ala to the cheekbone region through the infraorbital area, and route the outer mouth-corner loops upward and backward into the cheek. **Match only a short section at a time: align the corresponding anatomical landmarks at both ends before distributing the intervening vertices**, leaving sufficient face width to accommodate cheek traction during smiling. Turn the outer eye corner back toward the temple, and transition smoothly from the lower cheek to the mandible.
5. **Distribute edge flow**: The density of the eye and mouth boundaries is determined entirely by curvature transitions and movement requirements. If two adjacent rows have different edge counts, first check whether a crucial anatomical transition is missing or an entire unnecessary edge flow has been introduced. Then relocate the three-valent vertices (N-Poles) and five-valent vertices (E-Poles) used to redirect flow to gentle, low-deformation bony regions. Keep loops along major structural transitions and high-traction regions strictly continuous.

## 2. Minimal Eye and Mouth Patches, Connection Geometry, and the Parity Theorem

### 2.1 The Minimal Eyelid-Rim Strip

```text
Toward the orbital rim
B0 ─── B1 ─── B2 ─── B3
│      │      │      │
A0 ─── A1 ─── A2 ─── A3   Visible upper eyelid rim
Leave the eye opening empty
```

- Take the three consecutive edge segments along `A0…A3` and extrude them outward to form `B0…B3`. Use `A0 A1 B1 B0` for the first quad and `A1 A2 B2 B1` for the next. The two faces **traverse the shared edge `A1–B1` in opposite directions**, ensuring consistent winding. These three quads contain **8 vertices and 10 edges** in total. Immediately check face normals and, if necessary, **reverse the entire row consistently**.
- **Two-stage inward fold**: Extrude another row inward from edge `A`. **First create actual eyelid-rim thickness, then recess the next row into the eye socket to form the inner orbital wall**. Continue outward from `B` toward the brow ridge and orbital rim.
- **Prevent degeneration through closed-loop indexing**: Store the starting vertex only once in a closed-loop index list. If the upper and lower eyelids each have 6 segments and share both eye corners, the entire eye-opening loop contains **12 vertices**. Match it to a separate, outward-extruded 12-vertex loop to create 12 quads. **Never bridge the upper eyelid directly to the lower eyelid**: this would fill the eye opening and cause the inner and outer eye corners to degenerate into spikes. If two adjacent rows already share a vertex at an endpoint, move the patch boundary around that shared endpoint before bridging.

### 2.2 The Lip Opening on Half of the Face

```text
Mirror plane          Cheek side
U0 ── U1 ── U2 ╲
                C
L0 ── L1 ── L2 ╱
```

- Construct **7 vertices and 6 edges** in the order `U0 U1 U2 C L2 L1 L0`. After welding `U0` and `L0` to their respective mirrored copies, the result is a **12-vertex closed mouth loop**. Extruding the half-loop outward produces 6 quads.
- **Provide real thickness and width at the mouth corner**: Move the outer-row vertex corresponding to `C` slightly outward and backward to create a mouth-corner transition with sufficient width. The inner row around `C` must likewise turn smoothly into the oral cavity. Switch to the **side view** and carefully check whether the inner lip protrudes through the external facial skin.
- **Never indiscriminately select all vertices and merge by distance when the lips are very close together**: When the upper and lower lips nearly touch, weld the midline separately for the upper-lip and lower-lip groups. This prevents `Merge by Distance` from fusing the two lips together.
- **Keep the mouth bag, teeth, and tongue separate**: Assign the inner oral cavity and outer facial skin to separate material slots. For anime/NPR characters, exclude the mouth bag from the facial custom smooth-normal transfer; otherwise, opening the mouth will reveal dirty black shadows and oily highlights. Depending on the style, the upper and lower teeth can be smooth U-shaped thin dental strips (Japanese anime/Chibi) or individually modeled three-dimensional teeth (Western stylized/realistic/long-muzzled animal faces). Model the oval or forked tongue as a separate component and leave sufficient clearance when the mouth opens.

### 2.3 Mathematical Theorem for Closed Holes with an Odd Number of Edges

If bridging two regions leaves a closed hole with an **odd number of boundary edges**, it is mathematically **impossible to fill the current boundary exclusively with quads**. In a region composed of quadrilateral faces, the sum of all face-edge incidences (the always-even number `4F`) equals twice the number of interior edges plus the number of boundary edges (`2E_in + E_bnd`). Therefore, the number of boundary edges `E_bnd` must be even.

- **Correct repair**: Change the boundary segment count and extend the cut into neighboring regions until it reaches an open boundary where segments can be added or removed, or connect it to another odd-edged boundary that also requires restructuring so the two parity discrepancies cancel each other out.
- **Common ineffective operation**: Simply extruding another row of quads inward or outward around an odd-edged hole does not change its parity at all. An even edge count only ensures topological feasibility; anatomical transition alignment and consistent quad widths must still be checked.

## 3. Cross-Style Facial Loop Topology and Safe Pole Placement

Different artistic styles place entirely different priorities on facial edge loops. Never impose one rigid wireframe template on every character:

| Facial style | Core loops and density distribution priorities | Local reduction and triangle tolerance |
| :--- | :--- | :--- |
| **Japanese anime / NPR and minimalist cute heads** | A minimal control cage (often starting with 200–350 control vertices) can establish a smooth, egg-shaped face. Preserve **concentric eye loops, closed perioral loops, and the three-quarter cheek transition line**. Keep the forehead, infraorbital area, and broad cheek surfaces open and uniformly low-density; never sculpt deep nasolabial grooves. | Use **3-to-1 / 4-to-2 reductions** deliberately in the **rear cheek in front of the ear, behind the hairline, and on either side of the tiny nose tip** to prevent dense facial loops from spreading to the back of the head. Strong cel-shaded styles (such as ArcSys) may even manually cut fixed diagonals or Rembrandt triangles at the mouth and eye corners to lock hard-shadow boundaries and prevent incorrect triangulation folds in the engine. |
| **Short-muzzled Kemono / soft-hybrid Furry** | Small lip-rim loops handle opening and closing, while larger outer muzzle-cheek loops wrap around the muzzle pads and connect to the infraorbital region. Provide 3–4 smooth sliding loops around the large eye openings. Maintain a high percentage of quads in the bare head shell (commercial master meshes can reach 95%–99%). Layer external cheek fur independently without disrupting facial topology. | Reduce the dense eye and mouth regions toward the area behind the ears and back of the head using 4-to-2 transitions. The fully concealed rear head shell does not require excessive topology perfection, but the ear-seat region must transition smoothly. |
| **Western long-muzzled Furry / realistic animal heads** | Establish a clear **Nasolabial Loop** separating the muzzle sides from the cheeks, a deep recessed fold pocket behind each mouth corner (to prevent collapse during wide opening or snarling), 3–4 transverse loops across the dorsal nasal bridge (for `NoseSneer`), and deep orbital loops around the eyes. | During modeling and weight painting, maintain 85%–97% regular quads on the head and face to support dense facial bone rigs and wide mouth opening. Triangulate consistently with the tangent space when exporting to a real-time engine. |
| **Western stylized (Pixar / Arcane) and AAA realistic FACS** | Use **six isolated loop regions** (eyes, cheeks, nose, lips, nasolabial folds, and ears each have closed loops; additional edges do not spill into the crown or nape), plus an **Incredibles Mask Loop** wrapping both eyes and upper cheeks. The upper and lower eyelids, and the upper and lower lips, must have **strictly equal segment counts within each pair**. Realistic heads require an independent **White Roll loop** and compression loops running perpendicular to the nasolabial folding band (corresponding to FACS AU1/4/6/9/12/15/20). | Animation and highly subdivided realistic models require high-quality all-quad flow. Never leave poles of valence 6 or higher in deformation regions. |

### 3.1 Pole Terminology and Safe Placement Locations

- **E-Pole (5-valent pole)**: A junction of five edges created when extruding faces or redirecting loop flow; used to branch and redirect edge loops.
- **N-Pole (3-valent pole)**: A junction of three edges at a loop termination or convex corner, often paired with an E-Pole for balance.
- **Poles of valence 6 or higher**: These inevitably produce star-shaped pinching under subdivision and expression deformation, and **must not occur on the face**.
- **Safe placement locations (bony support / low-deformation flow junctions)**: Outside the bony prominence of the cheekbone, toward the temple along the outer orbital rim, at the base of the nasal alar groove, at the **Modiolus (the muscular hub slightly outward and behind the mouth corner, rather than at its sharpest tip)**, and within the shadowed inner region of the mandibular border and underside of the chin.
- **Strict exclusion zones**: Upper and lower eyelid sliding tracks and crease lines, the white roll and vermilion surfaces of the lips, the sharpest tip of the mouth corner, the center of the nasolabial fold crease, and the illuminated region between the eyebrows on the forehead.

### 3.2 Four Hidden Topology Defects That Must Be Eliminated

1. **Diamond faces (distorted kite-shaped quads)**: Although these faces have 4 vertices, one internal angle is extremely acute or concave (common along the sides of the muzzle and at the eye corners). Engine triangulation will produce shading tears and dark patches. Subdivide neighboring edges and reconnect them with `J` into regular convex quads; dissolve isolated vertices with `Ctrl+X`.
2. **Accidentally creating loose floating edges with `F` on existing faces**: Selecting two vertices on an existing face and pressing `F` creates an independent edge without splitting the underlying face. **Strict rule: use `J` (Connect Vertex Path) or `K` (Knife) to split an existing face; use `F` only to fill an edge or face across empty space.**
3. **Coincident vertices left behind by canceling an extrusion without undoing it**: Pressing `E` and then canceling movement with the right mouse button rather than using `Ctrl+Z` leaves overlapping vertices and degenerate edges in place, silently turning quads into N-gons. Inspect periodically and use `Merge by Distance` on separate groups as necessary (first isolate upper and lower lips and eyelids that are extremely close together!).
4. **Blindly extending a single long loop through the entire head**: When increasing local density at the orbital rim, nasal ala, or mouth corner, avoid indiscriminately using `Ctrl+R` to cut loops through the forehead and back of the head. Prefer **4-to-2 / 3-to-1 local reductions**, reserving polygons for the areas where they matter most.

## 4. Precise Repairs for Mid-Blink Eyeball Penetration and Near-Closure Pinching

### 4.1 Why Can Fully Open and Closed Eyes Look Correct While a Half-Blink Penetrates the Eyeball?

Eyelids slide along a curved surface. Even when the open-eye position `P0` and closed-eye position `P1` both have adequate clearance from the eye surface, the default shape-key **linear interpolation midpoint `M = 0.5*(P0 + P1)`** follows a straight chord rather than an arc. Consequently, it can easily cut directly into the convex eye surface.

- **Midpoint resampling and parabolic corrective shape-key formula**:
  1. For every moving eyelid-rim vertex, sample the actual eye surface position and outward normal at the intended half-closed position, then offset it by the required clearance to obtain the curved-surface target `M*`. When sampling, **select only the front eye-surface region corresponding to the original eyelid rim**, preventing accidental projection onto the back of the eyeball.
  2. In a relative shape-key system referenced to `Basis`, with blink weight `t ∈ [0, 1]`, create a corrective key with the displacement encoded as **`Basis + (M* − M)`**, and assign its weight using a driver:

     ```text
     w_corr(t) = 4 * t * (1 - t)
     ```

     The correction is exactly zero at both endpoints (`t = 0` and `t = 1`). At half closure (`t = 0.5`), the weight is exactly `1.0`, returning the vertex precisely to `M*`. If using manually defined intermediate shapes, set the intermediate shape directly to `M*`.
  3. **Apply coordinated falloff and inspect the entire path**: Correct the inward-folded eyelid-rim edge and attached lash line simultaneously, with smooth falloff toward the fixed deep orbital wall (keep that wall's movement minimal). **Fixing the midpoint does not guarantee the entire path is safe**. Continue sampling at **1/4, 3/4, and near closure**.
  4. **Check blends between multiple closed-eye shapes**: The arcs of a smiling closed eye (downward or upward arch) and a natural closed eye may point in opposite directions. Inspect intermediate states when blending the two closed-eye shapes. If they fold into the eye surface only during blending, create a separate intermediate corrective target between those two states.
  5. **Inspect tightly folded quads using both diagonals**: For tightly folded quads at eye corners and inward-folded edges, **temporarily triangulate using each of the two possible diagonals** and compare triangle orientation, area, and clearance between the upper and lower inner walls. If either triangulation produces a flipped face, widen the corner fold or redistribute neighboring vertices along the tangent, preserving the clean original control cage.

### 4.2 All Static Checks Pass, but the Lash Line Still Pinches Near Closure: Weight Bisection and BVH Blind Spots

A common problem in practical cases is that every topology and static check of the neutral mesh passes, yet lash-line self-intersection or eye-corner face folding appears only **near full closure**. Use the following systematic diagnostic procedure:

1. **Use bisection to identify the first problematic weight**: With exactly the same camera position and gaze direction, inspect **open eyes, 1/4 closure, half closure, 3/4 closure, near closure, and full closure** in sequence. Inspect both the **control cage** and the **target subdivision level** at every state. Record the last successful weight `t_ok` and the first problematic weight `t_bad`, then continue sampling at their midpoint `(t_ok + t_bad) / 2` to pinpoint the moment the fold first appears.
2. **BVH geometry verification and blind-spot warning**: When scripted geometric verification is available, extract the evaluated meshes at the same state, transform them into a common coordinate system, and construct a **BVH** from their triangles. For lash-line self-intersection, compare only pairs of triangles belonging to **different faces with no shared vertices**. Separately examine occlusion and intersections between the lash line, eye surface, and eyelid rim, recording intentional contact separately from visible penetration.
   - **Critical BVH blind-spot warning**: Conventional BVH checks that exclude triangles sharing vertices **may entirely miss shared-vertex foldback and coplanar contact**! Never accept a zero-intersection BVH result as sufficient on its own. Combine it with **triangulation checks using both diagonals** and **side-view cross-section inspection with the lash line hidden**.
   - **Honest acceptance limits**: If testing reached only near closure, never claim that full closure was verified.
3. **Targeted single-variable repair**: First isolate whether the primary cause is **excessively abrupt retraction of the outer eye corner** or **excessive lash-line thickness or an unsuitable extrusion direction**. Once the cause is confirmed, modify only the corresponding region, then recheck the neutral state and all previously failing frames.

### 4.3 Supplementary Practical Techniques for Preventing Expression Intersections

- **Three-curve “football-shaped” weights and the single-edge ribbon approach** (stylized feature films / frequent mouth animation): When the mouth or eye corners become excessively rounded or develop sharp folds during deformation, consider duplicating a single mesh edge loop from the lip rim to create a guide ribbon. Let the three smooth left/center/right weight regions converge sharply at the mouth corners (forming an American-football-shaped outline). Combine this approach with fixed-length trajectory bones so the eyelids slide along the spherical surface, preserving sharp mouth corners while enabling automatic zipper-like lip closure (Lip Zipper).
- **Fallback corrections for frequent simultaneous expressions in real-time facial capture**: For ARKit 52 or VRChat Unified Expressions, supplement individual shape-key checks with tests of simultaneous combinations (such as `mouth opening/closing + smile` and `asymmetric mouth + lip press`). Create combined incremental corrective shape keys as needed for **`EyeClosed + EyeSquint`**, **`EyeClosed + BrowDown`**, and **`EyeClosed + BrowInnerUp`**. To construct them, first set both parent keys to `+1.0` and correct the intersections, then temporarily set both parent keys to `-1.0` and use `New Shape From Mix` to isolate the pure incremental Delta. After completing each individual key, highlight and inspect all displaced vertices, returning any surrounding cheek or hair vertices accidentally moved by falloff editing to `Basis`.

## 5. Symptom-Driven Isolation and Troubleshooting Table (Isolate First, Edit Vertices Second)

For every facial refinement, **change only one variable at a time to identify the root cause**. Begin actual vertex editing only after confirming it:

| Observed symptom | Change only one factor to isolate the cause | Repair after confirming the root cause |
| :--- | :--- | :--- |
| **Strong likeness from the front, but unfamiliar from the three-quarter view** | Fix the camera, hide the bangs and glasses frames, and rotate the head to observe exactly when the far eye corner disappears. | Focus on the **rearward offset of the outer eye corner, transition from the nasal bridge to the infraorbital area, and front-to-back depth of the cheekbone region**. Adjust `Y` depth first, then fine-tune `X`. |
| **Interpupillary distance is close to the reference, but the gaze looks lifeless** | Measure the **visible sclera on the inner and outer sides** and **where the upper eyelid crosses the iris** for each eye separately. Initially lock the eye surface and gaze direction. | First modify only the eye-opening curve, then test the gaze direction separately. Restore the eyelashes and glasses frames one component at a time and recheck. |
| **Open and closed eyes are correct, but the eyelid penetrates the eye during the transition** | **Hide the lash line** and inspect the side cross-section of the loop adjacent to the eye and the inward-folded loop at half closure. | Add an intermediate arc along the eye surface (`4*t*(1-t)` corrective key or an intermediate shape). Let the inward-folded edge follow the correction, while **minimizing movement of the deep orbital wall**. |
| **The mouth corner splits when slightly open or develops spikes when smiling** | First **separate mouth opening from a unilateral smile** and examine each independently, then combine them and inspect the inner mouth-corner wall in close-up. | Correct misalignment, flipped faces, or excessively narrow folds first, then distribute traction across neighboring cheek rows. Also check whether a 5-valent pole has been incorrectly placed at the mouth corner. |
| **Opening the mouth makes the chin appear to jut forward** | Switch to a true side view and compare the `Y` coordinate of the chin tip in neutral and open-mouth states. | Simulate rotation of the mandible around the hinge axis below the ear. As the jaw lowers, **retract it slightly backward** and coordinate a slight inward movement of the cheeks. |

**Required comparison images and honest documentation**: Retain comparison images from the same camera position showing **neutral, half-closed, near-closed, fully closed**, and **slightly open mouth with a unilateral smile** states. Inspect both the control cage and target subdivision level in each image, and explicitly record the angles and states at which failures occur. **If only static topology and gray-clay checks were performed in this iteration, explicitly mark dynamic deformation quality as “pending testing” in the delivery notes**. Never equate passing static checks with safe dynamic deformation.
