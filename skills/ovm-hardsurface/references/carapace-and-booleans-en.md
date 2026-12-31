# Curved Armor, Boolean Cutting, Concept Rationalization, Normal Physics, and Multi-Part Assembly

This document covers the two central geometric families in hard-surface modeling—**doubly curved streamlined shells (curved armor, helmets, and vehicle bodies)** and **mechanical parts with planar or regular curved surfaces (industrial equipment, architectural structures, weapon receivers, and brackets)**—as well as pre-production concept rationalization, genuine multi-part assembly, rigid-body rigging handoff, and conforming thick reliefs with a 2D lattice.

## Contents

1. [Pre-production: three-step rationalization of AI or noisy 2D concepts and the 70/20/10 rule](#1-pre-production-three-step-rationalization-of-ai-or-noisy-2d-concepts-and-the-702010-rule)
2. [Curved-surface shading physics: why `WeightedNormal` damages curved surfaces and `DataTransfer` restores them](#2-curved-surface-shading-physics-why-weightednormal-damages-curved-surfaces-and-datatransfer-restores-them)
3. [Body-derived and reference-shell-derived carapaces and sharp-crested armor panels](#3-body-derived-and-reference-shell-derived-carapaces-and-sharp-crested-armor-panels)
4. [Planar and regular curved hard surfaces: the `Boolean + Bevel + WeightedNormal` production stack (Blender 4.x / 5.x)](#4-planar-and-regular-curved-hard-surfaces-the-boolean--bevel--weightednormal-production-stack-blender-4x--5x)
5. [Genuine multi-part assemblies, joint primitives, rigid mechanical rigging handoff, and 2D lattice relief fitting](#5-genuine-multi-part-assemblies-joint-primitives-rigid-mechanical-rigging-handoff-and-2d-lattice-relief-fitting)
6. [Engineering three-view calibration, assembly audit safeguards, and script quick reference](#6-engineering-three-view-calibration-assembly-audit-safeguards-and-script-quick-reference)

---

## 1. Pre-production: three-step rationalization of AI or noisy 2D concepts and the 70/20/10 rule

When dealing with highly detailed AI-generated concept art or structurally ambiguous 2D sketches, blindly reproducing contradictory fragments pixel by pixel can turn a model into a 300,000-face topology mess. Excessive simplification, however, strips away all of its industrial character. Complete the following **three-step process of noise reduction and rationalization** before modeling:

1. **Semantic naming self-check (do not model what you cannot name)**: Before starting, break the target down into named functional components (such as `Receiver_Upper`, `Bolt_Carrier`, `Shoulder_Pauldron_Outer`, `Elbow_Drum_Hinge`, and `Cooling_Manifold`). **Never directly use Boolean cuts to reproduce a blurry cluster of fragmented lines that has no identifiable engineering or design function**. Establish what the component actually represents first.
2. **Five-layer color-block and component planning**: Distinguish five layers in the reference image: **outer enclosure / dark matte internal framework / moving mechanical components / flexible conduits / surface relief decoration**. Establish **which part encloses which, where assembly gaps occur between parts, where the rotational pivot is centered, and which ports the conduits emerge from and reconnect to**.
3. **Preserve design intent rather than rigidly tracing pixels, and counter perspective-induced shrinkage**:
   - 2D concept art often contains impossible geometry. During Blockout, use **an entirely gray model + Flat Shading + no micro-bevels**, switch to the target perspective focal length (50–85mm), and first resolve **assemblability** and **cross-sectional variation through 360°**;
   - **Perspective volume-loss warning**: 3D perspective can significantly diminish the exaggerated volume of oversized floating wings, mechanical gauntlets, or heavily armored legs in 2D concept art. During Blockout, enlarge the silhouettes of oversized attachments at the target focal length until their visual mass is sufficient. Confirm silhouette tension before splitting the armor into panels.

### 70 / 20 / 10 visual-density and negative-space discipline
- **Large, quiet forms (60%–70% of surface area)**: Keep helmet domes, principal chest-plate surfaces, and large weapon body panels exceptionally clean, smooth, and continuous in curvature, allowing highlights and the viewer's eye plenty of breathing room;
- **Ordered medium-scale mechanical forms (20%–30%)**: Concentrate these around functional hubs such as joint drums, rails, ejection ports, thruster outlets, and headset turbines. Use **radial arrays (Radial Array / Spin), alignment, and parallel bevels** to establish industrial order (80% of the impression of precision comes from repetition and alignment rather than randomly piling up fragments);
- **Small narrative accents (≤10%)**: Small gas canisters and pressure gauges, asymmetrical industrial clamps, barcode warning decals, and cable-harness clips immediately raise commercial polish without disrupting the primary silhouette. Prefer **decals / flanged floating geometry / normal-map baking** for tiny screws, ventilation holes, inscriptions, and shallow reliefs (see `stylized-and-ornate-relief.md`).

---

## 2. Curved-surface shading physics: why `WeightedNormal` damages curved surfaces and `DataTransfer` restores them

When performing Boolean openings or oblique cuts directly on curved armor shells, helmets, vehicle fenders, or cylindrical housings, highlights often still exhibit large, wavy dark patches (Pinching), even after adding `Bevel` and `Weighted Normal`. The cause is not operator error but the **fundamentally different mathematical assumptions** of the two normal algorithms:

- **`Weighted Normal` assumes that large faces are planar**: It forcibly biases face-corner normals (Loop Normals) toward the normals of the largest adjacent polygon faces, based on face area and face angle. On planar mechanical parts, this can completely flatten the normals of narrow triangles and N-gons created by Booleans. On **doubly curved surfaces**, however, adjacent large faces are themselves mutually inclined chord planes. Forcing normals toward a single chord plane bends smooth spherical normals into faceted bands instead.
- **`Data Transfer (CUSTOM_NORMAL)` assumes an intact, uncut analytical or highly detailed reference surface exists**: Using `POLYINTERP_NEAREST` (with `max_distance` or a vertex-group mask), continuous surface normals are copied directly from the intact, smooth reference geometry (`Guide_Body` / `Ref_Shell`) before cutting or shelling back onto the outer surface loops. This completely shields normal interpolation from disturbances introduced by triangles and poles around cutouts.

### Quantitative benchmark in Blender 5.3.1 (oblique cylindrical Boolean on a quad sphere + `Bevel`)

Compare the angular deviation of all face-corner loop normals on the cut outer spherical shell from the true analytical sphere normal $\hat{n}=\vec{v}/\|\vec{v}\|$:

| Curved-surface shading method | Evaluated loop count | Maximum normal-angle error | Mean normal-angle error | Severely distorted loops (`>3°`) | Engineering conclusion |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Original `Boolean(MANIFOLD) + Bevel` | 1,694 | `32.97°` | `5.875°` | `632` | Obvious light and dark streaks around the cutout |
| Incorrectly added `Weighted Normal (FACE_AREA_WITH_ANGLE)` | 1,742 | **`39.65°` (worse!)** | `5.183°` | `617` | **Do not use `Weighted Normal` on curved surfaces** |
| **Intact-reference `Data Transfer` (`CUSTOM_NORMAL`, `POLYINTERP_NEAREST`, `max_distance=0.015`)** | 1,970 | **`0.65°` (50× reduction)** | **`0.276°`** | **`0`** | **Preferred solution for curved-surface Booleans and shells** |

> **Glossy red-paint highlight inspection (mandatory verification)**: A diffuse gray model conceals approximately 70% of normal ripples. After completing any curved shell or curved-surface cutout, switch to a **high-gloss red-paint / automotive-paint Matcap** or a low-roughness clearcoat preview and rotate the model through 360°. Only smooth, continuous highlight bands constitute a genuine pass.

---

## 3. Body-derived and reference-shell-derived carapaces and sharp-crested armor panels

Suitable for close-fitting character armor and mecha muscle armor, biomimetic shells, helmet visors, streamlined vehicle panels, and curved furniture shells. **Do not force box-shaped Boolean cutters onto armor fitted to organic curves**. First establish a hidden, highly subdivided reference body with silky-smooth curvature, `Guide_Body`, and then grow the external armor shell along its structural lines.

### 3.1 Structural panel seams and gap-shadow aesthetics
1. **Place seams along principal curvature axes or anatomical boundaries**: Close-fitting character armor should follow muscular and skeletal boundaries (the lower edge of the pectoralis major, deltoid cap margin, lateral external oblique line, outer quadriceps arc, ilium, and tibial crest). Vehicle and product shells should follow principal feature ridges and stamped-panel parting lines. This preserves slender, flowing S-curves while naturally avoiding high-curvature creases and heavily deforming regions.
2. **Floating outer armor × dark matte internals**: Glossy painted or ceramic-like outer armor floats over a dark-gray/matte-black internal framework, with clearly defined physical gaps between panels. Major bending regions such as the elbow pits, backs of the knees, armpits, groin, waist, and abdomen must never be sealed by a single rigid metal plate. Leave room for **dark accordion bellows or exposed mechanical hinges**, providing both visual layering (Contact AO) and clearance for movement without intersections.
3. **Separate organic surfaces from hard armor**: Stylized anime or realistic human faces requiring subtle expressions retain independent organic concentric-loop topology. Helmets and cheek-side armor overlap as independent hard-surface parts rather than being forcibly welded into the same topology.

### 3.2 Non-destructive curved-shell modifier stack (`curved_carapace_transfer`)

After snapping a minimal, clean patch of 20–60 quad faces onto the surface of `Guide_Body`, add the following modifiers in strict order (Blender 4.2+ allows **`Pin to Last`** on terminal `Bevel`/`Subsurf` modifiers to prevent subsequently added `Mirror` modifiers from disrupting stack order):

```text
1. Subdivision Surface (levels=2)
     └─ First subdivide to create a smooth silhouette and uniform mesh,
        avoiding ridges from directly projecting low-density corners.
2. Shrinkwrap (target=Guide_Body, method=NEAREST_SURFACEPOINT or PROJECT, mode=OUTSIDE_SURFACE, offset=clearance)
     └─ Lock the subdivided mid-surface at a consistent clearance outside
        the reference shell; armor panels smoothly follow reference-body edits.
3. Solidify (offset=1.0, use_even_offset=True, use_rim=True, material_offset_rim=1,
             shell_vertex_group="Solidify_Shell", rim_vertex_group="Solidify_Rim")
     └─ Grow uniform wall thickness strictly outward from the inner clearance
        surface (without penetrating the reference body inward);
        rim cut edges automatically use the dark internal material slot,
        and two vertex groups, Shell and Rim, are generated.
4. Bevel (limit_method='ANGLE', angle_limit=35°, miter_outer='MITER_ARC', loop_slide=False)
     └─ Create consistently wide, light-catching highlight bevels along panel edges.
5. Smooth by Angle (Geometry Nodes modifier, angle≈38°)
     └─ Define sharp-edge boundaries between broad surfaces and side cut edges.
6. Data Transfer (object=Guide_Body, use_loop_data=True, data_types_loops={'CUSTOM_NORMAL'},
                  loop_mapping='POLYINTERP_NEAREST', vertex_group="Solidify_Shell")
     └─ Essential mask! Transfer the reference body's perfect curved-surface
        normals only to the outer armor face (Solidify_Shell).
```

> **Why is the `vertex_group="Solidify_Shell"` mask essential?**  
> Without the mask, `Data Transfer` also overrides normals on the side walls (Rim) and bevel rings (Bevel) with spherical tangents. This removes the crisp thickness highlights of the armor edges and makes them look like soft rubber. The `shell_vertex_group` of `Solidify(offset=1.0)` precisely marks only the newly extruded outer shell (excluding the inner wall and cut edges), making **the outer surface 100% silky-smooth like automotive paint, and the cut edges and bevels 100% crisp and sharply defined**.  
> **Generate a pole-free Class-A `Guide_Body` directly with GN multi-curve lofting**: When a streamlined shell cannot easily be copied from an existing base body, and its geometry is essentially a single or tubular doubly curved surface lofted continuously through multiple cross-sections, call `hardsurface_ops.build_nurbs_loft(...)` directly (a 15-node Blender 5.x GN multi-curve loft supporting different point counts per cross-section and natively generating a Class-A smooth base shell with **100% quads, 0 internal poles, and a straight `[0,1]×[0,1]` UV layout**). Then combine this with the `Shell-Masked DataTransfer` method above to divide the armor into panels. The division of responsibilities with `build123d` B-Rep CAD is clear: **use GN NURBS lofting (or the optional free `SurfacePsycho` extension) for freeform smooth sculpture and streamlined exterior surfaces; use `build123d` for stringent millimeter tolerances and complex assemblies with intersecting variable-radius fillets**.
> **Prevent flat ridges when adding curved-surface support loops**: After adding support loops to doubly curved SubD panels in the live viewport, use the free **`EdgeFlow` (`Set Flow`)** extension to follow surrounding curvature and remove local ridges in one operation (only for intermediate edge loops supported on both sides). For curved-surface cutouts, match the underlying cylinder segmentation in advance (approximately 48 segments is a common compromise).

### 3.3 Irregular armor panels with sharp crests (pauldrons, blade-like wings, handguards, and faceted sci-fi trim panels)
For anime, fantasy, or hard-edged faceted armor panels with sharp folded ridges, **do not start by Boolean-cutting a cube**:
1. In an orthographic view, lay out a clean **single-layer 2D quad silhouette strip**, incorporating a central continuous spine loop (Spine Loop);
2. Raise the spine vertices uniformly along the surface normal to form a double-sloped roof-ridge cross-section;
3. Apply `Crease` to the central ridge and exterior silhouette edges (or add closely spaced support loops), then add `Subsurf + Solidify`;
4. Finally, fit the panel to the target limb or main shell using bend deformation (`SimpleDeform(BEND)`) or a 2D lattice.

---

## 4. Planar and regular curved hard surfaces: the `Boolean + Bevel + WeightedNormal` production stack (Blender 4.x / 5.x)

For hard-surface assets **composed primarily of planar and regular cylindrical surfaces**, such as machined housings, architectural components, mechanical frameworks, industrial firearm receivers, rails, and brackets, the non-destructive `Boolean + Bevel + Weighted Normal` workflow is a modern industrial workhorse that offers rapid iteration and a common source for high-poly and low-poly versions.

### 4.1 Boolean solver benchmarks and three safeguards against silent failures

#### Blender 5.3.1 benchmark (collection Boolean with 10 cutters on a tactical receiver + double-overlap coplanar stress test)

| Boolean solver (5.3.1 enum) | Time for 10 cutters | N-gon count | **Non-manifold edges** | **Non-manifold edges in overlapping coplanar stress test** | Observed visual result |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`FLOAT`** *(the former `'FAST'` has been completely removed)* | 46 ms | 21 | **24 (severe damage)** | **40 (geometry collapse)** | Blackened and broken faces, disappearance of the bottom circular opening; **do not use for hard-surface modeling** |
| **`EXACT`** | 221 ms | 16 | **0** | **0** | Extremely clean; tolerates open shells and non-manifold operands |
| **`MANIFOLD` (preferred default)** | 529 ms | **4 (cleanest)** | **0** | **0** | Cleanest topology, 4× fewer N-gons; requires closed manifold operands |

1. **Solver rule**: In Blender 5.x, the `BooleanModifier.solver` enum is **`('FLOAT', 'EXACT', 'MANIFOLD')`**. Using the old name `'FAST'` immediately raises a `TypeError`. Prefer `'MANIFOLD'` for closed manifold geometry, switch to `'EXACT'` for open shells, and avoid `'FLOAT'`.
2. **Require cutter ends to protrude beyond the target surface (`≥ 1–5 mm`)**: Testing shows that if the outer wall of a subtraction cutter is **mathematically flush (coplanar)** with the target surface, even `MANIFOLD` / `EXACT` can leave an extremely thin, closed outer wall without reporting non-manifold geometry. The intended groove becomes an invisible internal cavity! The exposed ends of all groove and through-hole subtraction cutters must **extend at least `1–5 mm` beyond the target surface**.
3. **Unify batches of cutters and guard against post-operation world-space AABB degeneration**: If multiple overlapping cutters are simply combined into one object using `bmesh` without an internal union, `EXACT` with `use_self=False` may produce an empty mesh with `0` faces. First combine the batch of cutters using a **genuine Boolean union** (or use `operand_type='COLLECTION'` with `MANIFOLD`). When the target contains hidden self-intersections, `EXACT` subtraction can occasionally and silently degenerate into a union (`DIFFERENCE → UNION`), attaching the cutter to the target instead. After every subtraction, assert that the resulting world-space bounding box `world_aabb` **never extends beyond** the original target bounding box (allowing only a small tolerance).

### 4.2 `Bevel`, `Smooth by Angle`, `Weighted Normal`, and Blender 5.x headless API pitfalls

| Operation | Obsolete Blender 3.x approach (broken or error-prone) | Correct approach tested in Blender 4.1–5.3 | Key parameters and rationale |
| :--- | :--- | :--- | :--- |
| **Bevel weights** | `edge.bevel_weight = 1.0` / `bm.edges.layers.bevel_weight` | Floating-point edge attribute **`bevel_weight_edge`**: `bw = bm.edges.layers.float.get("bevel_weight_edge") or bm.edges.layers.float.new("bevel_weight_edge")` | Pair `bev.limit_method = 'WEIGHT'` with `bev.edge_weight = 'bevel_weight_edge'`; optionally set `bev.face_strength_mode = 'AFFECTED'` when using weighted normals |
| **Bevel corners and collapse prevention** | Default `MITER_SHARP` + `loop_slide=True` + `clamp_overlap=True` | `miter_outer = 'MITER_ARC'`, `loop_slide = False`; during design, `use_clamp_overlap = False` may be used | `MITER_ARC` eliminates three-edge spikes; disabling `loop_slide` prevents oblique Boolean edges from distorting bevels; disabling `clamp_overlap` prevents a single microscopic overlap from locking bevel widths across the entire model |
| **Auto smoothing (non-destructive)** | `mesh.use_auto_smooth = True` (removed starting in 4.1) | Apply `Shade Smooth` to all faces → add the **`Smooth by Angle`** GN modifier (`bpy.ops.object.shade_auto_smooth(...)`) | **Two major 5.3 changes**: ① The Essentials path changed to `"nodes/geometry_nodes_essentials.blend/NodeTree/Smooth by Angle"`; ② `gn_mod["Input_1"]` was removed (raises `TypeError`), so use **`gn_mod.properties.inputs.Input_1.value = rad`** |
| **Auto smoothing (static, without modifiers)** | `mesh.use_auto_smooth` | `mesh.set_sharp_from_angle(angle=rad)` (native in 5.x) or set `edge.smooth` through BMesh | Marks `sharp_edge` without splitting edges; suitable for static medium/low-poly assets and headless data-only pipelines |
| **Weighted normals** | Placed before `Smooth by Angle`, or indiscriminately used on doubly curved surfaces | **Must follow `Smooth by Angle`**, `WeightedNormal(mode='FACE_AREA_WITH_ANGLE', weight=50, keep_sharp=True, use_face_influence=True)` | Enable `keep_sharp=True` to respect sharp edges. If an isolated elongated triangle still distorts shading around a cutout, add a guiding edge (use Knife to connect the nearest corners) to flatten the shading immediately. **There is no need to insist on all-quad topology on purely planar surfaces.** |
| **Headless batch processing and miscellaneous 5.2+ pitfalls** | Running `blender -b` without `--factory-startup`; using `MeshEdge.link_faces` or `vertices[::n]` | Always use **`blender --factory-startup -b`** in the background; use `bmesh` for loose edges; avoid stepped slicing of `bpy_prop_collection`; use `mirror_clean` with synchronized `reverse_faces()` for mirroring | **`Hard Ops` / `GroupPro` / `PolyQuilt_Fork`** call `gpu.shader.from_builtin` during module import, causing headless execution without `--factory-startup` to crash with `SystemError`! |

### 4.3 Alternatives for overlapping Boolean bevel failures, smooth cast-part blending, and 4-in-1 baking synchronization
- **Add-on-free smooth cast-part transitions (Gleb Alexandrov's recipe)**: Two components → `Boolean(UNION)` → `Bevel` to create a transition band → expand the face selection across the transition → `Smooth Vertices` → fine-tune with `Alt+S`. This produces smooth cast-iron or welded fillets without sculpting.
- **Two high-poly solutions when multiple Boolean bevels inevitably fail**:
  1. **Native Blender 5.3 OpenVDB SDF fillets**: `MeshToSDFGrid → SDFGridBoolean → SDFGridFillet / SDFGridMeanCurvature → GridToMesh(Threshold=0.0)`, generating watertight high-poly fillets without topology constraints;
  2. **Universal 4.x/5.x "Lazy Remesh" workflow**: Apply `Crease = 1.0` to all hard creased edges → `Triangulate(min_vertices=5)` → `Subsurf(use_creases=True)` → `Remesh(mode='SHARP')` → `CorrectiveSmooth(smooth_type='ONLY_SMOOTH')` (for rendering, high-poly baking sources, and printing only, not for low-poly assets).
- **Separate two bevel stages and follow the 4-in-1 game-asset baking rule**:
  - Retain only **large fillets that change the silhouette** in the Blockout and low-poly base. Leave micro-bevels to the high-poly or modifier layer; do not bake them permanently into the base mesh too early, creating retopology and UV difficulties;
  - On a game-ready low-poly mesh, simultaneously assign **`Bevel Weight` + `Crease = 1.0` + `Mark Sharp` + `Mark UV Seam`** to each sharp transition edge. Hard shading edges without UV seams will produce black lines in baked normals. Before exporting to the engine, add `Triangulate` to lock diagonal edges and preserve custom normals.

---

## 5. Genuine multi-part assemblies, joint primitives, rigid mechanical rigging handoff, and 2D lattice relief fitting

### 5.1 Genuine independent components (Loose Parts) and cross-sectional variation
- **A convincing multi-part assembly**: Examination of mature industrial weapon models commonly reveals assemblies of **50–55 independent connected components**. Robots and mechanical arms are split strictly according to their kinematic pairs (for example, triggers, bolts, and empty/full magazines are separate parts), naturally producing crisp assembly seams and Contact AO. Never forcibly weld everything into a single mesh.
- **Reject paper-thin extrusions traced from side views**: During Blockout, always check **stepped thickness variations** from 45° oblique, top, and front views (the primary load-bearing frame is thickest, recessed weight-reduction panels are thinner, reinforcement ribs protrude, and rails and ventilation openings have genuine depth). Preserve clean edge loops along the cutting edges of bladed weapons and sharp wing edges. At the sharpened edge, retain an **extremely fine physical bevel of `0.3–1.0 mm`** to catch cool highlights; never make a zero-thickness black edge.

### 5.2 Four modular mechanical joint primitives and rigid mechanical rigging handoff
Create a small reusable library of instanced primitives with a consistent bevel language for shoulders, elbows, wrists, hips, knees, finger joints, and linkages:
1. **Drum Hinge**: Single-axis rotating drum + countersunk bolts on the side end caps (elbows, knees, hatches, and flip-up covers);
2. **Clevis / Universal Yoke**: Two-lug fork bracket + cross pin (wrists, ankles, and swing arms);
3. **Ball Socket**: Glossy ball head + open clamp socket (shoulders, hips, and gimbals);
4. **Telescoping Piston**: Thick outer cylinder + slender chrome-plated inner rod + hinge lugs at both ends.

**Prepare for rigid-body rigging while modeling separate parts (prevent metal plates from deforming like bananas or modeling clay; see `ovm-rig-perform` for details)**:
- **100% single-bone rigid weights**: For hard armor, metal finger joints, gears, and receivers, select each entire component with `L` and assign **`weight = 1.0`** to its sole bone (tests on five open-source mechanical rigs yielded rigidity of **99.56%–100%**; for game engines, prefer rigid skinning to a single armature over object-level `BONE` parenting);
- **Cycle-free hydraulic pistons (tested in Blender 5.3.1 with `0.0000°` error)**: Never have both piston sections use `Damped Track` on each other (this inevitably produces `Dependency cycle detected` and a one-frame delay!). Instead, place passive target child bones on the upper and lower limbs (`Piston_A → TGT_B`, `Piston_B → TGT_A`), or use `Locked Track` on the outer-cylinder bone to point toward a forearm anchor, and reverse the orientation of the inner-rod bone and add `Copy Location`;
- **Floating clearance armor / gears / cables / reload animation**: Assign independent auxiliary bones to skirt armor, shoulder armor, and outer-thigh armor, using `Copy Rotation(0.3–0.5) + Limit Rotation` for automatic outward rotation. Use script-free **`Transformation` constraints** for gear meshing and bidirectional grippers (safely compatible with `--disable-autoexec`). Use `Curve + Hook` for flexible cables. For FPS magazine reload animation, use **`Child Of (Set Inverse)`** and change `Influence: 1 → 0` to detach the magazine. **Never read `.dimensions` in a Driver from an object deformed by its own armature**, as this directly triggers multiple dependency cycles. Use a static radius constant or a custom Rig property instead.

### 5.3 Flat 2D lattice shrinkwrapping (`2D-Lattice Shrinkwrap`): conform thick 3D reliefs without flattening them
> **Common failure**: Applying `Shrinkwrap` directly to badges, ventilation windows, cooling grilles, or armor openings with existing 3D thickness or openwork ornamentation pushes both the top and bottom surfaces onto the curved target, turning them into a zero-thickness 2D pancake!

**Correct zero-dependency native approach** (`hardsurface_ops.wrap_relief_via_2d_lattice`):
1. Build the relief or fastening component in a flat orthographic state, with full 3D thickness and bevels;
2. Create a tightly enclosing **`Lattice`**, setting the resolution along the normal axis perpendicular to the fitting surface to **`W = 1` (or `2`)**, and the two planar axes to **`U = 12–20, V = 12–20`**;
3. Apply `Shrinkwrap` **only to the `Lattice` object itself** (`NEAREST_SURFACEPOINT` / `PROJECT`, optionally limiting the target surface using a `Vertex Group`);
4. Add a `Lattice` modifier to the thick 3D relief and point it at this lattice. The relief can then conform freely to any doubly curved surface while **preserving 100% of its 3D thickness and openwork**.

### 5.4 Smooth organic-to-hard-surface transitions (ergonomic grips and streamlined handles)
Arrange parallel quad strips in side view according to the contours of finger grooves → extrude sideways for thickness, mirror, and subdivide to create a full, rounded gripping surface. For recessed anti-slip texture panels (Stipple Panel), run a closed protective edge loop around the outer boundary, deliberately moving the inevitable **five-valence poles (5-poles) onto flat transition surfaces** rather than corners. Maintain strictly planar double support loops at the upper interface with the receiver.

---

## 6. Engineering three-view calibration, assembly audit safeguards, and script quick reference

### 6.1 Physical calibration discipline for engineering blueprints and three-view drawings
- **Orthographic ≠ all three views at the same scale**: Composited multi-view references often use different scaling or perspective photographs. Check the reference span independently for each view;
- **Perspective error across different depths**: When calibrating dimensions from a photograph, a feature displaced by depth $\Delta z$ from the reference plane produces a scaling error of approximately **`Δz / (D + Δz)`** relative to viewing distance $D$. Homography correction applies only to coplanar reference markers;
- **Do not invent absolute millimeter dimensions without a scale reference**: If there is no explicit scale or standard component (such as an M3 hole, a standard rail, or a known human height), establish only relative proportions and approximate size ranges during the draft stage. Finalize millimeter dimensions only after the user confirms the overall length or height.

### 6.2 Multi-part assembly and hard-surface audit safeguards (handled by `ovm-review-tech`'s `check_hardsurface.py`)
- **Rule-table pairwise clearances**: Explicitly distinguish moving hinges, sliding rails, and print-tolerance parts requiring clearance (`min_mm`, for example `0.15–0.35 mm`) from intentionally hidden interpenetration in overlapping armor plates or bolt bases (`allow_overlap` / `hidden_ok`);
- **Same-island vs. cross-island self-intersection attribution + BVH detection of buried faces + per-shell nested normal checks**: Distinguish `same_island` (a genuine modeling defect) from `cross_island` (legitimate nested interpenetration). Detect buried internal faces using BVH rays cast from face centers along outward normals (much more reliable than `delete_loose` and `select_interior_faces`). Use three-axis ray parity to check world-space normals separately for each connected shell, automatically exempting legitimate hollow interior cavities. Throughout the process, produce three-state **`pass / fail / degraded`** JSON (never misrepresent skipped checks or exceptions as `pass`).

### 6.3 Corresponding script entry points
- Boolean + bevel + smoothing + weighted normals (including batch cutter union, protrusion checks, and AABB degeneration safeguards): `scripts/hardsurface_ops.py` → `boolean_bevel_wn(...)`
- Body-derived curved armor panels + shell-masked normal transfer: `scripts/hardsurface_ops.py` → `curved_carapace_transfer(...)`
- GN heterogeneous multi-curve lofting (pole-free Class-A reference shell / streamlined shell): `scripts/hardsurface_ops.py` → `build_nurbs_loft(...)`
- Lossless surface fitting of thick 3D reliefs using a 2D lattice: `scripts/hardsurface_ops.py` → `wrap_relief_via_2d_lattice(...)`
- Parallel-transport conduit sweeping (including a circumscribed-circle bend-radius pre-check) and clean mirroring: `scripts/hardsurface_ops.py` → `parallel_transport_sweep(...)`, `mirror_clean(...)`
- Specialized hard-surface and multi-part assembly diagnostics: `ovm-review-tech`'s `scripts/check_hardsurface.py`
