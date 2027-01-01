# Native Quad Topology, Practical `cage.py` / BMesh, Live MCP Guardrails, and Hybrid Modeling Engines

> This document preserves the complete fundamentals of native vertex-edge-face mesh construction: preventing double coordinate flips, organic structural requirements, topology tracing / face strips / poles / openings / Coons patches / mirroring, a five-step Edit Mode table, guardrails for live GUI MCP editing, complete `cage.py` and BMesh code recipes, an offline four-loop exercise, and hybrid volume-flow × edge-flow modeling with six engine routes selected by component.

---

## I. Local Coordinates and Single-Conversion Convention

First mark anatomical landmarks and their corresponding coordinates using the reference images. Maintain one consistent local coordinate system throughout:
- **`+X`**: The character's left side;
- **`−Y`**: The character's forward direction;
- **`+Z`**: Vertically upward.

If sketch arrays record millimeters in the order “horizontal, vertical, forward,” **convert only once** when exporting in meters, consistently using `(horizontal, −forward, vertical) / 1000`. Never convert depth and height twice, which would reverse directions or scramble the axes.

---

## II. Non-Negotiable Organic Structure Requirements for Coding Agents

**Never assemble organic character heads or figures using the shortcut of a smooth UV sphere / high-density cylinder + mathematical 2D/3D Gaussian bulges or shallow depressions + thin strips floating over the surface!**

- **Why this shortcut inevitably fails**:
  - Source code and practical tests (including primitive-only stacking, sphere-and-box assembly, and Euclidean spherical radial displacement without geodesic isolation) show that mathematically pushing out cheeks or pressing eye sockets into a smooth sphere cannot establish genuine skeletal plane transitions. Euclidean spherical falloff also lacks topological isolation, so small adjustments to the upper eyelid or upper lip directly pull through the opposing lower eyelid, lower lip, or back of the ear;
  - Eyeliner, brow ridges, nasal bridges, and lips modeled as thin paper strips floating on a smooth eggshell may appear convincing in a colored frontal view, but the illusion immediately collapses in a clay-render close-up or three-quarter view.
- **Mandatory structural thresholds for organic heads and characters**:
  1. **Genuine facial plane transitions**: Explicitly construct the three-dimensional planes and masses of the forehead, temples, zygomatic region, cheek transitions, nose/muzzle sidewalls, and underside of the mandible;
  2. **Genuinely recessed eye sockets and eyelid thickness**: The eye opening is not a groove drawn onto a sphere. It must have orbital loops, an inward-folding eyelid thickness wall (`Return`), and genuine socket depth to accommodate the eyeball;
  3. **Continuous brow-to-nasal bridge/muzzle connection**: The glabella, nasal root, nasal/muzzle dorsum, and cheeks must connect naturally through coherent topology strips, rather than attaching the nose or mouth as external parts forcibly inserted into a sphere;
  4. **Genuine quad control cage**: Directional loops must support important openings, silhouette transitions, and deforming joints. During low-density primary-form development, prioritize **`Edge Crease = 1.0`** + one preview subdivision level to control transitions (“subdivide and conquer”). Do not bevel prematurely or add rigid support loops before the base cage is finalized, causing an explosion in topology after subdivision. Before cutting holes or recesses into curved surfaces, ensure that the base surface has enough segments to support the curvature of the opening.

---

## III. Topology and Partitioning Rules (Edges, Face Strips, Openings, Coons Patches, and Mirroring)

### 1. Trace an Edge

Record each chain's start and end landmarks, direction, whether it is closed, and intended connection. **Express shared vertices through vertex indices or BMesh references—two vertices with identical coordinates can still belong to separate surfaces.** Face type depends on the number of edges enclosing a face; vertex valence depends on the number of edges connected to a vertex. Quad topology can legitimately contain valence-3 and valence-5 vertices.

- **Edge-to-face adjacency semantics**: An interior skin edge is normally traversed **in opposite directions by two faces**; an intentionally open boundary has **one face** at the current stage; a guide wire has **zero faces**. If an edge has **three or more faces**, first look for duplicate caps, leftover internal walls, or incorrect branching.
- **Continuous vertex fans (preventing bow-tie non-manifold vertices)**: If two face fans share only one vertex, they may still be disconnected even when every edge has at most two adjacent faces. Walking around a vertex on a continuous skin should reveal **exactly one connected fan**.
- **Loop origins and segmentation**: First locate transitions at the forehead, eyes, nose, lips, jaw, acromion, axillary floor, and similar landmarks. Divide the loop into segments and insert vertices within corresponding segments. Match loop origins according to anatomical landmarks; determine the winding of the whole face strip after the ordering is consistent.

### 2. Face Strips and “Four Segments versus Five Segments”

```text
B0 ─── B1 ─── B2 ─── B3
│      │      │      │
A0 ─── A1 ─── A2 ─── A3
```

Construct one cell as `A0 A1 B1 B0` and the next as `A1 A2 B2 B1`. The shared edge `A1–B1` runs in opposite directions on the two adjacent faces. Two open chains of `N` vertices each, sharing no endpoints, produce `N−1` cells; closed loops produce `N` cells. **Do not duplicate the starting vertex in a closed-loop array.** If `A0` and `B0` are actually the same vertex, the first cell degenerates—move the partition boundary or connect it with an explicit corner face instead of creating the same column of vertices anew for every row.

**Four segments versus five segments**:
1. First verify that the vertices and edges of the open chains have been counted correctly;
2. If the four-segment side lacks an obvious transition, add a segment and route its cut into the neighboring region;
3. If the five-segment side contains redundancy, eliminate the excess edge flow along the entire strip;
4. If both silhouettes must be preserved, extend the transition into an adjacent low-curvature region to redirect the loops, and inspect subdivision pinching at valence-3 and valence-5 vertices;
5. **Avoid high-compression regions such as eyelid folds, mouth corners, and inner elbow bends**. Let face topology serve its purpose; do not use degenerate quads merely to match counts.

### 3. Openings, Parity Conservation, Coons Patches, and Closure

- **Opening a regular grid**: Removing the interior of `m × n` faces from a regular grid leaves exactly **`2(m + n)` boundary edges** (for example, removing `7 × 9` faces leaves `32` edges). Reuse the original boundary directly as the first ear-root loop; delete unused interior vertices and retain the shared edges of neighboring regions.
- **Quad closure parity theorem**: A quad-tiled region satisfies **`4F = 2E_in + E_bnd`**. Consequently, **a fixed odd total boundary cannot be closed exclusively with quads**; even parity is only a necessary condition. For example, a simple 16-edge opening can be divided into four segments of four edges, arranged into a `5 × 5` vertex grid, reusing the 16 surrounding vertices, adding nine interior vertices, and filling 16 cells. Place the four corners where edge-flow changes are permitted (see `topology-arithmetic-and-retopo.md` for the complete density-transition algorithm).
- **Coons curved-boundary interpolation patch**: Parameterize all four boundaries consistently—left and right from bottom to top, top and bottom from left to right. Compute interior vertices using `linear interpolation of top and bottom boundaries + linear interpolation of left and right boundaries − bilinear interpolation of the four corners`. Reference existing vertices directly on the boundary. Multiply outward bulging displacement by **`16u(1−u)v(1−v)`** to keep boundary positions exactly unchanged, but still inspect edge tangents against adjacent rows for smooth continuity.
- **Distinguish the purpose before closing an opening**: Eye and mouth openings turn inward to form thickness walls; cuffs connect to linings; the crown can be capped; modular interfaces retain matching loops. **Collapsing every vertex into one central point creates radial star-shaped artifacts under subdivision.**

### 4. Half-Mesh Mirroring and Delivery Verification

Mirror the half mesh across local `X = 0`. **Reuse only explicitly designated centerline vertices**; reflect all others and reverse mirrored face winding. Weld upper and lower lips at the centerline separately to their own opposite sides. Inspect the center for duplicate faces, cracks, or unintended snapping; **add one subdivision level and inspect an oblique view for abrupt discontinuities in reflections**.

---

## IV. Five-Step Edit Mode Face Construction and Live GUI MCP Editing Guardrails

### 1. Five-Step Edit Mode Face Construction Table

| Goal | Action | Immediate Check |
| :--- | --- | --- |
| **Place the first vertex** | Add a plane in the current project, select all in Edit Mode, use `M` to merge at center, and move to the landmark | Verify `Y` from the side view; do not leave all vertices on the same plane |
| **Draw a line** | Select only the endpoint vertex, then repeatedly extrude with `E` and move. To close a loop, select only its first and last vertices and connect with `F` | Check for overlapping extrusions after canceling movement. Applying `F` to the entire loop caps the opening |
| **Grow a row of faces** | Extrude selected edge segments, then individually adjust each vertex's transition and depth. To construct a single cell along an existing edge, select four appropriate boundary vertices and press `F` | Inspect shared edges, normals, face widths, and foldbacks. Build a short section first and review from an oblique view |
| **Connect to another line** | Mark endpoints, allocate segment counts, and use Bridge Edge Loops. Check closed loops for offset origins and twisting | Follow one longitudinal line all the way through to locate the first deviation from a landmark |
| **Complete the opposite half** | Align the object origin to the local symmetry plane, enable Merge and Clipping in the `X` Mirror modifier. Snap only the intended centerline to `X=0` | Ensure the centerline has no double faces, and lip-center and eyelid openings remain intact. Preserve asymmetric features |

### 2. Safety Discipline for Real-Time Model Editing in Foreground Blender Using MCP and `bpy`
When dual foreground GUI MCP connections have been configured (`blender-official` port `9876` / `blender-community` port `9877`, verify the responding port and live `bpy.data.filepath` before any operation), prioritize live `bpy` / `bmesh` editing of the open target `.blend` project:
- **Full-pipeline refinement**: Use it not only to place vertices and construct or revise topology from scratch, but also to reposition vertices in real time, refine forms, split/weld seams, configure modifiers (`Mirror` / `Subdivision` / `Solidify`), create and refine Shape Keys, adjust poses/cameras, and review screenshots from multiple angles;
- **Check the API before writing code**: For uncertain Blender Python API details or 5.x parameter changes, prioritize built-in documentation tools (`bpy_api_lookup` or `ovm-core`'s `scene_probe.py --bpy / --node`) rather than guessing from old memory;
- **Hard boundaries for live sessions**: Iterate in place within the current foreground working project. At the end of each atomic modification, call `bpy.ops.ed.undo_push(message="OVM: ...")` once (return from `SCULPT` to `OBJECT` before modifying topology). Before saving to disk, return to `OBJECT` mode and save in place (`wm.save_mainfile()`; do not routinely branch into parallel `.blend` files; use `wm.save_as_mainfile(..., copy=True)` only when the user requests a snapshot). **Never call `bpy.ops.wm.read_factory_settings` or `bpy.ops.wm.read_homefile` during a live MCP session** (these directly disconnect MCP or invalidate the viewport context; clear the scene using `bpy.data` memory cleanup with `temp_override` instead);
- **Computer Use collaboration and native-modeling boundaries**: If Computer Use is available in the environment, use it as needed to operate the Blender GUI (switch wireframe/shading overlays, enable add-ons, or handle dialogs). Geometry, topology, and batch edits must use MCP and scripts to ensure precision and reproducibility. Never substitute community MCP third-party finished-model downloads or one-click AI 3D generation for native quad editing.

---

## V. Practical Scripting with `cage.py`, BMesh, and `from_pydata`

### 1. Represent a Native Control Cage with `scripts/cage.py`

In the zero-dependency `scripts/cage.py` provided with this skill, `Cage.row` returns vertex indices, `bridge` connects two rows (automatically rejecting duplicate faces, duplicate directed edges, zero-length edges, and shared-corner degeneracy), `mirror_x` generates the opposite side using an explicit centerline, and `to_object` creates a native Blender mesh and runs `mesh.validate()`:

```python
# Add <ovm-poly-topology>/scripts/ to sys.path, then execute in your Blender construction script
from cage import Cage

g = Cage()
rim = g.row([(0, 0, 0), (.010, -.002, .004), (.022, 0, .005), (.032, .005, .002)])
brow = g.row([(0, .001, .008), (.010, 0, .012), (.022, .002, .014), (.033, .008, .009)])
g.bridge(rim, brow)                       # Three cells, facing −Y
pair = g.mirror_x([rim[0], brow[0]])     # Share only the two centerline vertices
obj = g.to_object("Brow strip")
```

### 2. Precise API Discipline for BMesh and `mesh.from_pydata`

- **Locally extending an existing mesh**: Use existing vertex references and call **`bm.verts.new(co)`**, **`bm.edges.get((a, b))`**, **`bm.edges.new((a, b))`**, and **`bm.faces.new((a, b, c, d))`**. If duplicate faces or degeneracies occur, stop at that section and correct vertex ordering. **Do not swallow exceptions and continue building faces**.
- **BMesh lifecycle and index tables**:
  - Standalone BMesh (Object Mode): After `bm.to_mesh(mesh)`, call `mesh.update()` and release the independently created BMesh (`bm.free()`).
  - Edit Mode BMesh: Obtain it with `bmesh.from_edit_mesh(mesh)`, and call `bmesh.update_edit_mesh(mesh, destructive=True)` after changing topology. Blender manages its lifecycle (never manually `free` it).
  - After adding or deleting elements, refresh the corresponding **`ensure_lookup_table()`** (`bm.verts` / `bm.edges` / `bm.faces`) before integer-index access. Prefer retaining references and semantic groupings between steps.
- **`mesh.from_pydata(points, edges, faces)` rules**: Edges can be inferred automatically from `faces`; **pass `edges` explicitly only when there are wire edges**. Before writing back, verify that vertex indices still correspond to shape keys, weights, and interfaces. **Do not rebuild an entire rigged mesh to extend a local section** (this disrupts indices and destroys all shape keys, weights, and drivers).

### 3. Offline Four-Loop Orbital Exercise (`Return / Rim / Lid / Orbit`)

Run the script in an empty background scene using a new filename. It generates a pair of practice eyelid surfaces with thickness named `EyePatch` (the four vertex-group loops are the inner wall `Return`, eye opening `Rim`, eyelid `Lid`, and outer socket `Orbit`; replace the control points with your own reference-based coordinates for production modeling rather than imposing the example proportions on the character):

```sh
blender -b --factory-startup --disable-autoexec --python-exit-code 1 \
  --python <ovm-poly-topology>/scripts/cage.py -- --out work/eye.blend
blender -b --factory-startup --disable-autoexec work/eye.blend --python-exit-code 1 \
  --python <ovm-review-tech>/scripts/check_quad_mesh.py -- --object EyePatch
```

- **Expected validation results**: **128 vertices, 224 edges, 96 quads, two islands (`face_islands=2`), and 64 boundary edges**.
- The deep inner walls (`Return`) and outer orbital loops (`Orbit`) of both eyes are intentionally open and must connect to the eye sockets and cheeks respectively. The example does not include eyeballs or expressions. Before continuing, verify orientation and outer-corner thickness, then extend the eye and mouth loops according to `ovm-head-face`.

---

## VI. Hybrid Volume Flow × Edge Flow, Six Engine Routes, and Four Delivery Paradigms

### 1. Non-Binary Hybrid Volume-Flow × Edge-Flow Principles

Sculpting/voxels/SDF (volume flow, `ovm-blockout-sculpt`) and vertex-edge-face/SubD (edge flow, `ovm-poly-topology`) are not mutually exclusive camps, but techniques that can be combined as needed on **the same character, in the same viewport, or even on the same mesh**:
- **Non-destructive hybrid editing on one mesh**: Establish accurate masses with block modeling/sculpting/SDF, freeze them as a `*_Blockout_Ref` template, and rebuild clean quads over that template with `Shrinkwrap`. Alternatively, construct clean quads directly from vertices, edges, and faces, then switch into Sculpt whenever needed to smoothly adjust the large silhouette, body proportions, or even the positions of already-painted UVs using **`Grab` / `Elastic Deform`** without destroying topology.
- **Three macro stages and a two-minute blockout motion test**: **Blockout form exploration and motion testing** → **Master Editable Asset** → **Target ecosystem delivery (in-place adaptation / branch export / master retention)**. For digitigrade legs, giant tails, wings, thick armor, wide sleeves, or exaggerated large mouths, spend two minutes at the end of Blockout attaching temporary rigid bones or posing with temporary `Shrinkwrap` to test extreme poses. This can eliminate 80% of proportional dead ends otherwise revealed only after detailed topology work.
- **Entry-point routing and isolation of the scope of mid-project changes**:
  - **New construction tasks**: If clear three-view references exist and head-to-body proportions will not change, start directly with a low-density control cage and progressively refine it. If three-view references are missing, styles must be combined, or extensive experimentation is needed, first establish the shape with a lightweight Blockout (physically separate hair from the bare head during the low-poly stage; if the hairstyle is undecided, make only a local representative fringe/rear-hair sample instead of prematurely turning the entire low-poly model into a high-poly model).
  - **Existing asset modification / outfit replacement (first-class entry point)**: Leave unrelated topology untouched, lock vertex order to protect shape keys/UVs/drivers, and lock clothing-specific physics bone groups during outfit replacement (see `topology-arithmetic-and-retopo.md` for the detailed surgical protocol).
  - **Isolate the radius of major mid-project revisions**: For minor changes, lock protected regions (retaining eye and mouth loops and topology flow) and adjust local vertices or use coordinated `Lattice` deformation. For major head-to-body proportion changes or a new face shape, save the current project in place, return only affected components (e.g., only the head, not the torso) to a coarse blockout, re-establish their forms, and reconnect them (no parallel `.blend` copies needed).

### 2. Six Engine Routes Based on Component Geometry

| Component Shape Characteristics | Preferred Zero-Dependency Native Blender Engine | Optional Extensions / Specialized Skills |
| :--- | :--- | :--- |
| **1. Multi-directional branching and merging, and dynamic deformation loop-flow regions**<br>(Organic bodies/joints requiring control of poles and loop stretching, or editing with locked vertex order) | Native quad SubD / `cage.py` + foreground Sculpt `Grab`/`Elastic Deform` for non-destructive shaping | C1 can combine a volume-sculpting handoff with clean quad reconstruction using `Shrinkwrap` → `ovm-blockout-sculpt` · `ovm-head-face` · `ovm-body-wardrobe` |
| **1b. A single `U×V` manifold smoothly swept along one principal axis or lofted across cross-sections**<br>(Continuous tapering curves, unbranched streamlined shells, surface trim strips/pipes, etc.; classify by geometry, not by specific component names) | **NURBS curve sweep** (`dimensions='3D', use_bezier_u=False, use_endpoint_u=True, twist_mode='MINIMUM'`; for surface conforming, add `Shrinkwrap(use_apply_on_spline=True)`) or **5.3 GN multi-curve loft (`build_nurbs_loft`)** → convert to pure quad mesh, then refine topology as needed | Zero interior poles, smooth curvature controlled by very few points, inherently straight-aligned UVs; see `ovm-head-face/references/hair-pipelines.md` for hair clumps and `ovm-hardsurface/scripts/hardsurface_ops.py` for the loft script |
| **2. Form-fitting curved streamlined mech armor (muscle armor)** | Derive from the base body: `Subsurf → Shrinkwrap → Solidify(Shell/Rim VG) → Bevel → Shell-Masked DataTransfer(CUSTOM_NORMAL)` *(use `WeightedNormal` cautiously on curved surfaces with holes)* | Human foreground edge refinement can use `EdgeFlow` / `LoopTools` → `ovm-hardsurface` |
| **3. Straight / regular industrial firearms and heavy-armor internal structures** | Non-destructive collection Boolean (`solver='MANIFOLD'` or `'EXACT'`, cutter protrudes beyond opening by ≥1mm) → `Bevel` → `Smooth by Angle` → `WeightedNormal` | For 0.1mm assembly tolerances / complex intersecting fillets / precision arrays, use separate `build123d → .glb` with user approval → `ovm-hardsurface` |
| **4. Designer-toy / cartoon hard surfaces with large rounded corners** | Low edge count (8–10 edges), widely spaced support loops, large bevels with `SubD` + playful taper deformation using `Lattice (3×3×3)` | Blender 5.3 native `SDFGridBoolean + SDFGridFillet` prototype → `ovm-hardsurface` |
| **5. Thick curved relief / Baroque ornament / decals** | **2D-Lattice (`W=1`) with `Shrinkwrap`** to conform while preserving thickness; Baroque ornament uses **five-point sharp-crest cross-section curves + `Weld`**; decals use `Subsurf(SIMPLE) + Shrinkwrap + disable shadows` | Bake normals for complex high-poly details → `ovm-hardsurface` |
| **6. Dripping cream / slime / melting-blob wrapping** | Blender 5.3 native OpenVDB SDF (`CurveToMesh` explicitly connects `InputRadius→Scale` → `MeshToSDFGrid` → `SDFGridBoolean`/`Mean` → `GridToMesh(Threshold=0.0)`) | 4.x fallback: `MeshToVolume` / `Voxel Remesh` → `ovm-blockout-sculpt` · `ovm-hardsurface` |

### 3. Four Delivery Paradigms (Geometry Requirements Change with Purpose)

| Paradigm | Typical Deliverables | Actual Engineering Requirements | Corresponding Specialized Checks (`ovm-review-tech`) |
| :--- | :--- | :--- | :--- |
| **P1 · Real-Time Interactive Digital Assets** | VRChat, 3D VTubers (VRM/Warudo), game characters/mods/weapons | Clean loop flow in organic deformation regions (local shadow-shaping triangles and final triangulation permitted), ≤4/8 bone influences and normalization, custom normals/SDF UVs, controlled face and material-slot counts | `check_quad_mesh.py` · `pose_audit.py` · `check_maps.py` |
| **P2 · Offline Rendering / Film and Animation** | Blender stills, animated shorts, CG masters | Smooth subdivision without pinching, 360° silhouette and lighting hierarchy; full B-Bones/drivers/dual-armature `Preserve Volume`/real hair Groom may be retained | `check_quad_mesh.py` · `view_studio.py` |
| **P3 · Physical 3D Print Manufacturing** | Fur-covered fursuit head shells / bare multicolor FDM printing / GK figures and BJDs | **SDF/voxel/Boolean/sculpting final outputs are permitted**; focus on 100% watertight manifold geometry (0 open edges/0 non-manifold elements), millimeter units, process-appropriate minimum wall thickness, ball-joint/peg tolerances, and print-bed contact and center of gravity | `check_print_mesh.py` |
| **P4 · 3D→2D Digital Patternmaking** | Fursuit padded curved legs/paws, head-shell coverings, plush-toy patterns | **Pattern-driven topology** (every color boundary and pattern-piece seam is a real mesh edge), millimeter-scale dress forms, low-stretch Conformal/SLIM UV unwrapping, seam allowances/notches/fur-flow direction | `check_pattern_mesh.py` |
