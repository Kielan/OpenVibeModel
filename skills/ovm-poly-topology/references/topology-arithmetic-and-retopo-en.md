# Universal Quad Topology Arithmetic, Subdivision Pole Mechanics, Five-Step Retopology, and Existing-Asset Surgical Protocols

> This document distills polygon-topology mathematics and asset-editing engineering discipline applicable across subject areas. For anatomical topology applications such as the six eye/mouth facial regions, torso shoulder openings of `6×6=24`, and pelvic transitions of `64→40`, see `ovm-head-face` and `ovm-body-wardrobe`. **Do not record the first vertex twice in any closed loop.**

---

## 1. Parity Conservation Theorem, Opening/Branching Arithmetic, and Coons / Grid Fill Discipline

### 1.1 Quad Parity Conservation Theorem (An Inviolable Topological Law)
For any open surface patch or strip-shaped bridging region composed entirely of quads, containing $F$ faces, $E_{\text{in}}$ interior edges, and $E_{\text{bnd}}$ boundary edges, the total edge incidences counted per face always satisfy:

```text
4 * F = 2 * E_in + E_bnd   =>   E_bnd = 2 * (2 * F - E_in)  (always even!)
```

Three fundamental rules follow:
1. **A closed hole with an odd number of boundary edges cannot be filled exclusively with quads**: No matter how many quad loops are extruded inward or outward, the parity of the opening's boundary edge count **never changes**;
2. **Even-difference rule for bridging two loops**: If two closed loops `A` (with $N_A$ edges) and `B` (with $N_B$ edges) are connected exclusively by quads with no other openings, their total boundary $N_A + N_B$ must be even. Therefore, the edge-count difference **`|N_B − N_A|` must be even**. An odd difference requires tracing back upstream to change the subdivision count of a segment (or routing it to an open boundary where segment counts can change / another odd boundary so the two cancel in pairs);
3. **Even parity is necessary, not sufficient**: Once the boundary is even, ensure that **corresponding transition landmarks are aligned**, edge-length proportions are balanced, and the four corners lie where loop flow can legitimately change direction.

### 1.2 Opening Arithmetic, Central-Bridge Branching, and the Coons Curved-Boundary Patch Formula
- **Opening a regular grid**: Delete `m × n` interior faces and isolated interior vertices from a regular quad grid. The remaining boundary perimeter always contains **`2 * (m + n)` edges** (e.g., `6×6 → 24` edges for a shoulder opening, `7×9 → 32` edges for an ear root);
- **Splitting one loop into two (central-bridge branching)**: Let the main loop contain $N$ edges (with $N/2$ edges on each side between its front and rear midpoints). Insert $k - 1$ new vertices to construct a $k$-edge central bridge between those midpoints. Joining each side to the bridge yields two child loops of **`N/2 + k` edges** each (for example, a `64`-edge lower pelvic opening plus a `7`-vertex, `8`-edge central bridge produces two `32 + 8 = 40`-edge leg openings). Both sides **must traverse the same bridge vertices in opposite directions**, so every bridge edge has exactly two adjacent faces;
- **Coons curved-boundary patches and Grid Fill**:
  - Define four consistently parameterized boundaries: bottom $C_b(u)$ and top $C_t(u)$ (left→right), left $C_l(v)$ and right $C_r(v)$ (bottom→top), and four corners $P_{00}, P_{10}, P_{01}, P_{11}$. Smooth interior vertex interpolation is then:
    ```text
    P(u, v) = (1-v)*C_b(u) + v*C_t(u) + (1-u)*C_l(v) + u*C_r(v)
              - [(1-u)(1-v)*P00 + u(1-v)*P10 + (1-u)v*P01 + u*v*P11]
    ```
  - Multiply any additional outward bulging displacement by **`16 * u * (1 - u) * v * (1 - v)`** so boundary displacement is exactly zero (reuse existing boundary vertices). Then inspect tangent continuity with the adjacent rows;
  - When using Blender `Grid Fill` to close an even opening (e.g., arrange a 16-edge opening into `4×4` cells, or `5×5` vertices, reusing 16 boundary vertices and adding nine interior vertices), use the `Offset` parameter to position all four corners (valence-3 vertices) in smooth, low-deformation areas.

---

## 2. Density-Transition Arithmetic (`3-to-1` / `4-to-2` / `5-to-3`) and a Reproducible Staggered Loop-Insertion Algorithm

Never allow `Ctrl+R` loop cuts to traverse the entire model merely to increase local density around eye sockets, mouth corners, or fingers. Use the following three all-quad structures (even reductions of two edges) to transition smoothly from high-density to low-density regions:

### 2.1 Three Classic All-Quad Loop-Insertion and Reduction Structures (Two-Edge Change per Unit)

#### (A) `3-to-1` Diamond / Chevron Reduction (3 Edges → 1 Edge, Difference −2)
The most compact local face-reduction structure produces an accompanying pair of a **valence-5 vertex (E-pole) and a valence-3 vertex (N-pole)**. It is suitable for cheeks in front of and behind the ear, finger roots merging into the palm, and density reduction from forearm to upper arm:
```text
Low-density side (1 edge):   T0 ─────────────────── T1
                              │  ╲                 ╱  │
                              │    ╲     Q_top   ╱    │
                              │      M0 ─────── M1    │   <- Stagger the inset corners to avoid 180° angles!
                              │      │         │      │
High-density side (3 edges): B0 ─── B1 ───── B2 ─── B3
```
- **Three quad cells**: `(T0, B0, B1, M0)`, `(T0, M0, M1, T1)` (or, as needed, construct a top diamond `(T0, M0, M1, T1)` + two slanted side cells + a bottom-center cell `(M0, B1, B2, M1)`, for four all-quad cells with no triangles);
- **Geometry requirements for preventing pinching**: If the three vertices of the middle two segments on the high-density side are stretched into a straight line, subdivision creates a pronounced dark line at the transition. Pull the intermediate nodes `M0/M1` toward the low-density side to establish a full diamond angle.

#### (B) `4-to-2` Nested Return Loops (4 Edges → 2 Edges, Difference −2)
Allow the middle two columns of edges to turn back gracefully and close into loops in a smooth region, without transmitting diagonal zigzags into the main silhouette. This is especially suitable for transitions from the eye region to the forehead/temples, fingers merging into the back of the hand, and the face narrowing toward the back of the neck:
```text
Low-density side (2 edges):  T0 ──────── T1 ──────── T2
                              │           │           │
                              │    M0 ────┴──── M1    │   <- The two inner loops make a U-turn at M0-M1
                              │    │   ┌─────┐   │    │
High-density side (4 edges): B0 ─ B1 ─ B2   B3 ─ B4 (5 vertices, 4 edges)
```
- **Structural analysis**: The two outer edges pass straight through along `B0→T0` and `B4→T2`. The two surplus inner longitudinal lines turn back and close through the central U-shaped transition face `B1-B2-B3`. At the U-shaped inner corners, two symmetrical **valence-3 vertices** are formed, with two **valence-5 vertices** at the outer edges respectively. All faces are regular convex quads.

#### (C) `5-to-3` Wide Symmetrical Density Reduction (5 Edges → 3 Edges, Difference −2)
In a wide face strip (e.g., forearm→palm root, leg→instep, chest armor→shoulder armor), embed a `3-to-1` structure between two straight-through protective edges to obtain a very stable `5-to-3` transition:
```text
Low-density side (3 edges):  T0 ───── T1 ─────────── T2 ───── T3
                              │        │  ╲         ╱  │        │
                              │        │    M0 ─── M1  │        │
High-density side (5 edges): B0 ───── B1 ── B2 ─ B3 ── B4 ───── B5
```
- **Rules for multiple loop insertions in one step**: Never **crowd multiple insertions or reductions into the same row**. Stagger them circumferentially, and **insert at least one ordinary equal-edge-count buffer loop between adjacent density-increase bands**, providing room for subdivision surface tension to dissipate.

### 2.2 Multi-Step Loop-Insertion Example (`24 → 32 → 40 → 44`) and Reproducible Script Pseudocode
To bridge a `24`-edge loop to a `44`-edge loop (an even edge-count difference of `+20`), arrange the transition in three longitudinal steps: **`24 → 32 → 40 → 44`** (placing `4, 4, 2` insertions respectively, each adding `+2` edges to the next loop, with ordinary loops between density-increase bands). For two loops `A` and `B` with consistent traversal directions (indices taken modulo their respective loop lengths):

```text
j = 0
For each edge i → i+1 of A:
    If a loop insertion occurs at i:
        Add face (A[i], B[j+2], B[j+1], B[j])
        j += 2
    Add face (A[i], A[i+1], B[j+1], B[j])
    j += 1
Check that j equals the number of vertices in B
```
- **Geometric preprocessing to prevent flat angles**: The insertion face `(A[i], B[j+2], B[j+1], B[j])` has three consecutive vertices on loop `B`. Beforehand, **stagger the middle vertex `B[j+1]` longitudinally away from `A`**, and move **the two neighboring vertices `B[j]` and `B[j+2]` slightly toward `A`**. Otherwise, an internal angle approaching 180° inevitably creates pinching under subdivision. After construction, unify winding to match existing surface normals and inspect newly created valence-3 and valence-5 vertices under specular lighting with one subdivision level. If pinching occurs, immediately move the poles away from the outer silhouette and bending folds.

---

## 3. Pole Mechanics under Catmull-Clark Subdivision and Elimination of Four Major Topology Defects

### 3.1 Subdivision Mechanics of E-Poles (Valence 5) and N-Poles (Valence 3)

| Pole Type | Geometric Origin | Catmull-Clark Subdivision Behavior | Acceptable Placement | Strictly Forbidden Areas |
| :--- | :--- | :--- | :--- | :--- |
| **E-Pole (valence 5)** | Roots of extruded faces; intersections where loops traveling in different directions merge or diverge | The surface is only $C^1$-continuous here (second-order curvature can exhibit local ripples); high-curvature bends readily develop star-shaped creases or pinched shading spots | Outside the bony zygomatic prominence, outer orbital rim toward the temple, base of the alar groove, lateral/posterior mouth-corner muscular hub (Modiolus), **neatly aligned along interfaces between modular loop regions** | Upper and lower eyelid folds, lip white roll and vermilion surface, sharpest point of the mouth corner, elbow/knee compression folds, illuminated center of the forehead, and primary silhouette ridges |
| **N-Pole (valence 3)** | Convex corners (such as a cube vertex) or local loop terminations | Relatively mild, but can create small convex bumps at abrupt concave/convex transitions or when stretched aggressively during subdivision | Smooth regions on the nose tip or underside of the chin, crown/hair whorl or back of the skull, paired with E-Poles on gently curved bony planes | Narrow pointed edges and centers of strongly specular curved surfaces |
| **Poles of valence ≥ 6** | Sphere poles; incorrect convergence of multiple edges at one vertex | Subdivision inevitably produces persistent **radial star-shaped pinching (Pinching Star)** and dark normal centers | **Forbidden on organic deformation surfaces and specular curved surfaces** (tolerable only on locally flat hard surfaces or tiny concealed non-deforming areas) | All organic faces, joints, and doubly curved painted shells |

### 3.2 Four Hidden Topology Defects That Must Be Eliminated
1. **Acute-angle / concave diamond faces (malformed kite-shaped quads)**: Although the face has four vertices, one interior angle is extremely acute or concave. Triangulation during game-engine import inevitably produces dark normal spots and lighting tears. Subdivide neighboring edges and reconnect with `J` into regular convex quads; dissolve isolated vertices with `Ctrl+X`;
2. **“Floating wire edges” accidentally created with `F` over an existing face**: Selecting two vertices on an existing face and pressing `F` merely creates an independent floating edge without cutting the underlying face. **Rule: Use `J` (Connect Vertex Path) or `K` (Knife) to split existing faces; use `F` only to fill edges or faces across empty space**;
3. **Coincident duplicate vertices caused by canceling an `E` extrusion without undoing it**: Right-clicking to cancel after `E` rather than using `Ctrl+Z` leaves overlapping vertices in place, silently damaging quads by turning them into N-gons. Inspect regularly and **merge cautiously within isolated groups** (never select everything and merge close upper/lower lips or upper/lower eyelids without isolation);
4. **Blindly extending one long loop through the entire body**: Inserting a `Ctrl+R` cut through the whole model to increase local density, without terminating it via `3-to-1` / `4-to-2` transitions, causes face-count inflation and makes broad curved surfaces difficult to smooth.

---

## 4. Five-Step Clean Retopology Workflow (From Locked Clay Blockout to Animation Master)

When receiving a locked `*_Blockout_Ref` template from `ovm-blockout-sculpt` (or constructing a mesh directly using polygons), follow this strict sequence to avoid adjusting primary forms while simultaneously fixing scattered triangles:

1. **① Primary Anchor Loops**: First construct deforming boundaries and hard plane-transition ridges—periorbital loops, perioral loops, nasolabial/mask loops, mandibular silhouette, neck loops, shoulder/deltoid loops, hip/underwear loops, and elbow/knee buffer loops (at least **≥2 loops** for elbows and knees, typically three external buffer loops / one to two internal compression loops; leave **3–4** evenly spaced twist loops between the thoracic cage and iliac crest across the waist and abdomen). **Keep the vertex count of every closed loop even**;
2. **② Bridge Strips**: Build primary bridge strips along the sternum/spinal midline, brow–nasal bridge–upper lip, shoulder–upper arm, and hip–thigh. Connect anchor loops into a stable low-density skeletal mesh framework (at this stage, verify that all key valence-5 poles are in safe regions);
3. **③ Parity Matching**: Check the parity of each unfilled window's boundary edge count and the segment counts of opposing sides. Place `3-to-1` / `4-to-2` / `5-to-3` transitions in smooth areas to ensure no unfillable odd-boundary holes remain;
4. **④ Fill & Relax**: Fill intermediate face strips with `Grid Fill` / Coons patches / `F2`, combined with `LoopTools → Relax / Space` (for advanced foreground work, use `EdgeFlow → Set Flow`) to distribute face widths and curvature flow evenly;
5. **⑤ Shrinkwrap + Plane Re-Sharpening**: Exclude the oral cavity, inner orbital walls, nasal cavities, and narrow gaps behind the ears from `Shrinkwrap`. Check and compensate for **2%–5% volume loss caused by chordal approximation and subdivision** (see `ovm-blockout-sculpt`'s `retopo-handoff-and-cage-bridge.md`). Switch to **one subdivision level + a specular oblique-light Matcap**, rotate through 360°, and verify that there are no ripples, pinch marks, or flipped faces.

---

## 5. Surgical Protocol for Existing `.blend` Assets and Modular Detachable Interfaces

### 5.1 Five Rules for Safe Surgery on Existing Commercial / User `.blend` Models
When taking over projects that are already rigged and contain shape keys (ARKit 52 / Visemes / expression keys), drivers, or custom split normals, follow the principle of a **minimum disturbance radius**:

1. **Absolutely lock vertex order and total vertex count**:
   - As long as an object has `data.shape_keys`, bone weights, drivers, or `Data Transfer(TOPOLOGY)`, **never invoke `Remesh`, `Decimate`, `Boolean`, whole-mesh `from_pydata` reconstruction, or overwrite the original mesh using `bpy.data.meshes.new_from_object()`**. Any of these operations will silently destroy all shape keys and drivers!
   - When changing only the silhouette or proportions, prioritize **in-place vertex-coordinate editing** (Edit Mode / Sculpt `Grab` & `Elastic Deform` / `Lattice`), or create non-destructive shape keys prefixed with **`PREVIEW_*`** so the user can inspect the form with sliders. Once satisfied, decide whether to merge them into `Basis` (`Blend from Shape`) or retain their drivers;
2. **Never use global `Merge by Distance` without isolation**:
   - Legitimate design gaps between upper/lower lips, upper/lower eyelids, overlapping hair cards, and closely fitted linings and outer garments are often smaller than `0.5–1.5 mm`. Global distance merging instantly welds mouths or eyelids shut. Hide unrelated regions first, or merge only an explicitly selected centerline or single boundary group;
3. **Always inspect unintentionally affected vertices after reshaping**:
   - After using Proportional Editing or shape keys to refine forms, compare vertex-displacement lists before and after the modification. Restore unintentionally displaced neighboring cheek, hair, or collar vertices to `Basis`;
4. **Isolate the radius of major local revisions (surgical sectioning method)**:
   - If a component must be substantially rebuilt (e.g., replacing only the hairstyle or rebuilding one hand), first save the current project in place, and call `ed.undo_push` at the end of the reconstruction. Separate and rebuild only the affected subcomponent along a stable closed loop, strictly maintaining a one-to-one correspondence of **interface-loop vertex counts, order, and world coordinates**. Leave all other intact components untouched;
5. **Preserve live custom normals and modifier evaluation order**:
   - During export or modification, check whether the object has unapplied facial/hair `Data Transfer(CUSTOM_NORMAL)` or a dual `Armature` modifier stack. Never blindly Apply all modifiers and destroy rigging or normal transfer.

### 5.2 Precise Mathematical Seam Verification for Modular Detachable Interfaces (Head / Hand Replacement, Ear / Tail Removal)
Split components only when interchangeability is explicitly required, and follow this three-step validation cycle:
1. **Retain a continuous reference; split along a stable loop**: First retain a **complete continuous version** as the acceptance reference. Split along an even-count closed loop away from extreme bends. Preserve the **corresponding vertex IDs, loop order, shape-key deltas, and bone weights** on both sides. Separately mark caps that should be visible only when detached;
2. **Strict evaluation order + two-threshold mathematical proof for distance welding**:
   - Reassembly evaluation order is fixed: **Complete skeletal/shape-key deformation for each separate component → remove paired caps → combine geometry → weld only designated boundary loops → perform subdivision on the unified mesh last**;
   - Before distance merging, measure two quantities: **maximum error between corresponding paired vertices `d_pair_max`** and **minimum distance between any non-paired vertices `d_unpair_min`**. The welding threshold must lie strictly within **`d_pair_max < threshold < d_unpair_min`**. If no safe interval exists, the mapping is misaligned; **never guess the threshold**;
3. **Four-state verification and rapid diagnosis of two typical seam defects**:
   - Test the four states individually: **detached, reassembled, unilateral replacement, and dynamic bending**. After reassembly, compare vertex/face counts, open-edge counts, adjacent-face counts, corresponding posed vertex distances, and seams under oblique lighting against the continuous reference (after subdivision changes the mesh arrangement, compare using **bidirectional surface distances**);
   - **Base cage is seamless, but cracks appear only after subdivision** → individual components were subdivided prematurely. Restore the order “weld first, then subdivide the unified mesh”;
   - **Geometry has zero seam gap, but a dark or colored line remains** → inspect normal orientation, custom split normals, UV seams, and face-corner tangent attributes.
