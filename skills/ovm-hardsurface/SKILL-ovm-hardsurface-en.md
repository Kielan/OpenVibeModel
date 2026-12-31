---
name: ovm-hardsurface
description: Photo-guided instruments, functional assemblies, hard-surface modeling, curved carapace armor, mechanical props/weapons, stylized chunky gear, ornate/baroque relief, OpenVDB SDF organic overlays, and optional isolated Python CAD (build123d) in Blender. Covers bevel scale semiotics, normal physics, multi-engine routing, and deterministic native scripts.
---

# Hard-Surface Modeling, Curved Armor, Decorative Relief, and Parametric CAD (`ovm-hardsurface`)

Hard-surface modeling is neither a single discipline nor a field that can be covered by one rigid modifier stack. From CNC industrial machinery, vehicles and architecture, close-fitting curved armor, and designer-toy cartoon props to Baroque metal relief, hybrid skins with organic drips, and 3D-printed mechanisms with 0.1 mm tolerances, **a single complex asset often requires two or three geometry engines working together**.

This skill separates **modeling philosophy (the Way)** from **multi-engine geometry and normal-processing techniques (the Craft)**, freely combining methods according to the geometric properties and visual intent of each component. Once the components have been constructed, rigid-body mechanical rigging is delegated to `ovm-rig-perform`, highlight and silhouette review to `ovm-review-aesthetic`, and hard-surface assembly auditing to `ovm-review-tech`.

---

## I. Establish Material Perception and a Unified Design Language Before Moving Vertices (the Way)

1. **Bevel scale = perceived material and volume scale (Bevel-Width Semiotics)**:
   - For the same set of volumes, changing only **the ratio of edge bevel radius to local thickness** can completely transform the perceived material, weight, and visual style. Even **within a single realistic asset**, the bevel widths of rubber grips or polymer guards and machined metal housings must be distinctly different (the materials should be distinguishable during the gray-model stage by highlight-band width alone):

   | Visual style and material category | Bevel radius ratio | Highlight bands and perceived material |
   | :--- | :---: | :--- |
   | **Realistic military / CNC industrial machinery** | `1%–3%` | Extremely fine, sharp, cool machined highlights → steel/aluminum/titanium alloys; heavy and austere |
   | **Anime-style painted outer armor / biomimetic muscle armor** | Outer shell `2%–5%` · Internal structure `1%–2%` | Continuous, streamlined shell highlights + sharp seams → painted or ceramic outer armor enclosing dark matte internal structures |
   | **Heroic stylization / chunky cartoon props** | `6%–14%` | Broad, bright highlight bands + nonparallel flares/tapers → thick-coated alloys and heavy-duty engineering plastics |
   | **Designer toys / candy-colored plastic / cute, soft-looking figures** | `15%–30%` | Soft, broad highlight gradients + plump 8–10-sided cylinders → matte injection-molded ABS; a safe, tactile toy-like quality |

2. **A unified design language for hard-surface equipment and organic base bodies**:
   - **Anatomical flow and clearance at flexible joints**: Seams in close-fitting muscle armor or mechanical shells must follow muscle and skeletal boundaries (the lower edge of the pectoralis major, the deltoid cap, the outer arc of the quadriceps, and the tibial crest), rather than placing rigid boxes indiscriminately on an organic body. Major flexion regions such as the inner elbow, back of the knee, armpit, waist, and abdomen must never be sealed behind a single rigid metal plate. Leave room for **deep-matte accordion bellows or exposed mechanical hinges**, using real physical gaps and Contact AO to unify industrial layering with movement clearance.
   - **Structural honesty (Hard-Core-First)**: For Baroque filigree, dripping cream or frosting, or extravagant mythological weapon skins, first establish an honest rigid core recognizable in 0.1 seconds and its functional motion paths (sight line, grip position, pivot axis, and magazine path). Then layer the decorative pieces. Never knead and weld the hard shell and soft ornamentation into one disastrous mesh.
3. **70 / 20 / 10 visual density, semantic rationalization, and glossy red-paint inspection**:
   - Preserve **60–70% clean, uninterrupted primary shell surfaces** (allowing highlights to flow), **20–30% orderly mechanical junctions** (conveying industrial precision through alignment, radial arrays, and parallel bevels), and **≤10% small narrative details**. During Blockout, use 45° views and top/front views to verify stepped thickness transitions and eliminate the flat-cardboard look caused by tracing a side view and extruding it uniformly. Leave a real `0.3–1 mm` bevel on melee-weapon cutting edges to catch cool highlights.
   - When working from densely detailed AI concept art, first perform a **semantic naming self-check** (do not cut Boolean details from blurry fragments whose engineering or design function cannot be identified). For engineering three-view drawings, remember that **orthographic does not mean all three views share the same scale** (the approximate perspective error across different depths is `Δz/(D+Δz)`). Do not invent absolute millimeter dimensions when no explicit scale is available.
   - **Glossy red-paint inspection**: Diffuse gray models conceal approximately 70% of surface-normal ripples. After constructing doubly curved armor, cutting curved openings, or conforming relief to a surface, switch to a high-gloss red-paint/automotive-paint MatCap and rotate through 360° to inspect highlight continuity.

---

## II. Triangulated Reasoning Contract and Anti-Local-Patch Discipline

- **Triangulated reasoning contract and prevention of skill-induced tunnel vision**:
  - Every modeling operation must cross-check three sources of evidence: **the user's design references and intended material perception ⇄ the normal physics and empirically tested Blender 5.x specifications in this skill's `references/` ⇄ visual inspection of live 360° red-paint highlights and silhouettes**.
  - **Never skip `references/` and blindly reuse old workflows** (for example, indiscriminately applying `WeightedNormal` to doubly curved armor and worsening peak normal error to `39.65°`; using the removed enum `'FAST'` or `gn_mod["Input_1"]` in Blender 5.3; creating sealed internal cavities by leaving Boolean cutters coplanar with the surface; or omitting `--factory-startup` when running headless `blender -b`, thereby triggering GPU crashes from commercial add-ons).
  - **The bevel categories, geometry-engine routes, and failure examples in this documentation are starting points, never boundaries**. Industrial and armor design likewise rest on the implicit premise that **the proportions, silhouette, and surface transitions must first look visually comfortable, convincing, and aesthetically pleasing**. Actively draw on your own knowledge of industrial design, mechanical structures, and art to identify awkward proportions, broken highlights, and implausible assemblies that no skill has explicitly mentioned.
  - **Never equate “0 non-manifold elements / 0 Boolean errors” with a premium industrial aesthetic**. A topologically perfect metal brick can still look stiff and cheap; visual quality must be assessed holistically by `ovm-review-aesthetic`.
- **Anti-local-patch discipline (Anti-Local-Patch: switch geometry engines to address the cause rather than applying patches)**:

| Common hard-surface failure | Prohibited ineffective local patch | Correct architecture-level change |
| :--- | :--- | :--- |
| Broad, wavy dark artifacts appear after Boolean openings are cut into doubly curved armor | Adding arbitrary knife cuts or stacking `WeightedNormal` | Switch to an **intact reference shell `Guide_Body` + `Shell-Masked DataTransfer(CUSTOM_NORMAL)`** (error `39.65° → 0.65°`) |
| Thick relief or ventilation grilles flatten into paper-thin sheets when conformed to a curved surface | Manually pulling individual vertices outward to restore thickness | Switch to **a `2D-Lattice(W=1)` with `Shrinkwrap`**, and add a `Lattice` modifier to the relief to retain 100% of its thickness and openwork |
| Multiple intersecting oblique Booleans cause `Bevel` spikes or force the bevel width to zero | Deleting and reconnecting faces or forcing in dozens of fragmented support loops | For high-poly work, switch to **Blender 5.3 OpenVDB SDF `SDFGridFillet`** / Lazy Remesh; for precision-tolerance components, switch to isolated **`build123d` CAD** with user consent |
| The entire weapon or mechanical armor looks like a thick wooden board extruded from a side view | Cutting meaningless detail lines into broad planar surfaces | Return to Blockout and use 45°/top views to rebuild **stepped thickness transitions + Contact AO between separate components** |

---

## III. Freely Select Geometry Routes According to Intent and Component Properties (the Craft)

| Component geometry and visual intent | Preferred zero-dependency native route (Blender 4.x / 5.x) | Core rationale and key safeguards | Direct reference / script |
| :--- | :--- | :--- | :--- |
| **Close-fitting organic surfaces / doubly curved streamlined shells**<br>(muscle armor, helmets, vehicle bodies, streamlined fairings) | **Reference-shell derivation** (for advanced smooth base shells, use **GN multi-curve NURBS lofting `build_nurbs_loft`** to generate a pole-free `Guide_Body`): lay simple quad patches along structural lines → `SubD → Shrinkwrap → Solidify(Shell/Rim) → Bevel → Shell-Masked DataTransfer` | Tests showed that curved-surface Booleans with `WeightedNormal` worsen peak normal error to `39.65°`; using an intact reference body with `DataTransfer(CUSTOM_NORMAL)` reduces it to just `0.65°`. For extremely advanced industrial Class-A surfaces, ask the user whether to install `SurfacePsycho` | [Curved Armor and Boolean Stacks](references/carapace-and-booleans.md)<br>`scripts/hardsurface_ops.py` |
| **Precision openings / grooves on flat and regular curved surfaces**<br>(mechanical housings, rails, brackets, architecture, and rigid weapon cores) | **`Boolean(MANIFOLD/EXACT)` + `Bevel(MITER_ARC)` + `Smooth by Angle` + `WeightedNormal`** | Cutter ends at openings must extend beyond the surface by `≥1–5 mm` to prevent sealed cavities from coplanar geometry. Combine batch cutters and perform a post-operation world-space AABB degeneracy check. Restrict `WeightedNormal` to flat/regular surfaces | [Curved Armor and Boolean Stacks](references/carapace-and-booleans.md)<br>`scripts/hardsurface_ops.py` |
| **Thick 3D relief / badges / ventilation grilles conformed to curved surfaces** | **Flat 2D `Lattice(W=1)` with `Shrinkwrap`**, plus a `Lattice` modifier on the thick relief | Applying `Shrinkwrap` directly to a thick 3D component flattens it into a 2D pancake. Lattice-based conformation preserves 100% of its 3D thickness and openwork | [Curved Armor and Boolean Stacks](references/carapace-and-booleans.md)<br>`scripts/hardsurface_ops.py` |
| **Chunky designer toys, cartoon-stylized hard surfaces, ergonomic grips** | **Wide support loops and large rounded bevels using `SubD` + playful non-destructive deformation with `Lattice`/`SimpleDeform`** (or Blender 5.3 SDF fillet prototyping) | First build a neat, symmetrical structure aligned to orthogonal axes, then apply an overall lattice to break rigid parallel lines. Move grip topology poles onto flatter transition surfaces | [Stylized and Ornate Relief](references/stylized-and-ornate-relief.md) |
| **Relief, decorative strips, trim, and piping extending along a single path or following a surface** | **Surface-conforming `NURBS / Bézier` curves** (with `Shrinkwrap(use_apply_on_spline=True)` to conform without flattening, a five-point flat-bottomed roof-ridge cross-section + `Weld` + `Smooth by Angle`) or **parallel-transport sweeping** | The five-point crested cross-section saves 57% of faces compared with a default circular tube and produces a sharp highlight ridge. In 5.3, `CurveToMesh` requires `InputRadius → Scale`; enable `Miter Scale=True` if needed to prevent pinching at sharp bends. Before sweeping, check the cross-section's circumcircle against the bend radius to prevent self-intersection | [Stylized and Ornate Relief](references/stylized-and-ornate-relief.md)<br>`scripts/hardsurface_ops.py` |
| **Viscous organic overlays such as dripping cream / frosting / ice / lava** | **Hard-Core-First** + Blender 5.3 native **OpenVDB SDF Grid** (`MeshToSDFGrid → SDFGridBoolean → SDFGridMean/Fillet → GridToMesh(0.0)`), automatically falling back to `Voxel Remesh` in 4.x | Blender 5.3 SDF produced a 100% watertight conforming shell without visible artifacts in 94 ms. Set `GridToMesh` to `Threshold=0.0`; a built-in 40M voxel budget guard prevents freezing | [Stylized and Ornate Relief](references/stylized-and-ornate-relief.md)<br>`scripts/hardsurface_ops.py` |
| **Number decals, micro-bolts, shallow relief, transparent visors, and liquid canisters** | **Add-on-free decals** (`Subsurf(SIMPLE)+Shrinkwrap+disable shadows`), **baked floating details with turned-down skirt edges**, and **double-shell emissive canisters / thin-shell Fresnel visors** | Keep large silhouette-breaking components as actual 3D geometry. Use decals or baked normals for small surface-hugging details without damaging the primary shell topology | [Stylized and Ornate Relief](references/stylized-and-ornate-relief.md)<br>`scripts/hardsurface_ops.py` |
| **0.1–0.25 mm precision tolerances, intersecting variable-radius fillets, industrial arrays / printed mechanisms** | **Optional isolated Python CAD (`build123d` → `.glb` / `.stl` / `.3mf`)** | Enable only with user consent when B-Rep clearly outperforms mesh-based modeling. **Never contaminate Blender's bundled Python environment or require `uv`**; seamlessly fall back to native Blender methods if constrained | [Parametric CAD Bridge](references/cad-build123d-bridge.md) |

- **Blender 5.x common failure-prevention checklist**: Use `'MANIFOLD'`/`'EXACT'` for Booleans (`'FAST'` has been removed); set GN parameters through `gn_mod.properties.inputs.Input_1.value` (IDProp has been removed); explicitly connect `InputRadius → Scale` in `CurveToMesh` (enable `Miter Scale=True` for sharp hard-surface bends if needed); set `use_apply_on_spline=True` when applying `Shrinkwrap` to a surface-conforming curve; set `dimensions='3D', use_bezier_u=False, use_endpoint_u=True` for NURBS curves; set `Threshold=0.0` for `GridToMesh`; always include `--factory-startup` in headless batch runs.

---

## IV. Zero-Dependency Native Modeling Building Blocks and Dual-Track Review Routing

> **Domain isolation reminder**: The following scripts are specifically intended for hard surfaces, rigid components, and decorative elements. **Never** apply destructive modifiers to organic character meshes containing shape keys or drivers. Write all check results to disk with `--out work/<report>.json` and read them from there, preventing shell redirection from contaminating JSON.

1. **Hard-surface atomic operation library and CLI (maintained within this skill)**: [scripts/hardsurface_ops.py](scripts/hardsurface_ops.py)
   - Import directly into Blender Python scripts using `import`, or invoke the packaged deterministic native operations through the command line: `boolean_bevel_wn` (batch cutter consolidation + cutter extension check + world-space AABB degeneracy guard + `MANIFOLD`/`EXACT` + `bevel_weight_edge` + `Smooth by Angle` + `WeightedNormal`), `curved_carapace_transfer`, `build_nurbs_loft` (Blender 5.x GN lofting with 15 nodes and heterogeneous multiple curves, producing a zero-pole, all-quad Class-A `Guide_Body` with straight UVs), `wrap_relief_via_2d_lattice`, `crested_filigree_curve` (supports `BEZIER`/`NURBS`, `Miter Scale`, and `Shrinkwrap(use_apply_on_spline)`), `sdf_drip_overlay` (native Blender 5.3 OpenVDB SDF with automatic fallback for 4.x + a 40M voxel guard), `parallel_transport_sweep` (includes a preliminary circumcircle/bend-radius check), `mirror_clean` (reverses winding in sync with mirroring), and `place_surface_decal`.
   - Command-line self-test example:
     ```sh
     blender -b --factory-startup --python <ovm-hardsurface>/scripts/hardsurface_ops.py -- --self-test --out work/hs_ops_check.json
     ```
2. **Specialized technical auditing for hard surfaces and multi-component assemblies (handled by `ovm-review-tech`)**:
   - `check_hardsurface.py` is centrally maintained by **`ovm-review-tech`**. It **does not falsely flag valid planar Boolean N-gons or triangles**, and focuses on BVH self-intersection attribution within islands versus across islands; pairwise clearance rules (`min_mm` for motion/printing clearance versus `allow_overlap` for legitimate hidden interlocking); internal buried faces detected by BVH; world-space normals per connected shell (automatically exempting valid hollow cavities); custom/sharp-edge normals and modifier ordering; and negative/nonuniform scale checks. It outputs three-state JSON (`pass / fail / degraded`) and a summary of ≤10 lines:
     ```sh
     blender -b --factory-startup --disable-autoexec path/to/asset.blend \
       --python <ovm-review-tech>/scripts/check_hardsurface.py -- --rules work/clearance.json --out work/hs_audit.json
     ```
3. **Cross-skill collaboration**:
   - Glossy red-paint highlight inspection, 70/20/10 density, and pure-black silhouette review → **`ovm-review-aesthetic`**;
   - Organic base bodies and high-precision quad control cages → **`ovm-poly-topology`** / **`ovm-blockout-sculpt`**;
   - 100% rigid single-bone weighting, cycle-free hydraulic pistons (`0.0000°` zero error), floating armor with movement clearance, and FPS weapon reload rigging → **`ovm-rig-perform`**.

---

## V. Direct Reference Reading List (As Needed)

- [references/carapace-and-booleans.md](references/carapace-and-booleans.md) — Three-step concept rationalization; curved-surface normal physics (`39.65° → 0.65°`); muscle-armor stacks derived from the base body; comprehensive Blender 4.x/5.x Boolean, bevel, and weighted-normal pitfalls; real component assembly; joint primitives; and conforming thick relief using a 2D lattice.
- [references/stylized-and-ornate-relief.md](references/stylized-and-ornate-relief.md) — Bevel-scale psychology; six-dimensional comparison of industrial designs and designer toys; wide-support-loop SubD and lattice-based cartoon shaping; four-track Hard-Core-First hybrid workflows; five-point crested Baroque filigree; native Blender 5.3 OpenVDB SDF drips; decals/floating details and transparent effects components.
- [references/cad-build123d-bridge.md](references/cad-build123d-bridge.md) — Clear boundaries for when `build123d` is advantageous or unsuitable; cross-platform isolated Python environments without mandatory `uv`; `.glb`/`.stl`/`.step` bridging; two-stage beveling and downstream triangle-mesh management.
- [scripts/hardsurface_ops.py](scripts/hardsurface_ops.py) — Zero-dependency native modeling building blocks (the hard-surface and multi-component assembly audit script `check_hardsurface.py` is routed to `ovm-review-tech`).

- [Photo-Referenced Props and Functional Assemblies](references/photo-prop.md) — Multi-view calibration, continuous curved shells, rows of components and string paths, and the division of responsibilities between source components and character instances.
