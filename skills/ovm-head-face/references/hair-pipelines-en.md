# 3D Hair and Fur Production Pipeline Manual (7 Complementary Engines and Blender 5.x Pitfalls)

> **Core engineering discipline**: Whenever mature add-ons (such as `HairMesh` and `Mio3 UV`), NURBS / Geometry Nodes curve lofting, single-dome ripping, or sculpting and retopology can produce more natural, smoothly flowing volumetric hair locks, **prioritize the appropriate add-ons and streamlined modeling engines. Never reduce an entire hairstyle to manually written Python that assembles tubes or surface patches vertex by vertex!**
> The seven pipelines below are not a closed, mutually exclusive menu—**different approaches can be freely combined on the same head according to region and design intent** (for example, an inner scalp cap + `HairMesh`/NURBS primary locks + `SubD+crease` blade-like focal clusters + a few surface-hugging flyaways). Consult the [ovm-core add-on list](../../ovm-core/references/environment-and-mcp.md) and proactively ask the user about installing complementary open-source extensions when appropriate.

---

## 1. `HairMesh` Add-on Pipeline (Preferred for Stylized Volumetric Hair in Blender 5.1+, Bidirectional Human–AI Collaboration)

`HairMesh` (free and open source under GPL-3.0, tested and stable in Blender 5.1/5.2/5.3.1) is built on a pure-Python **quad lofting engine combining two boundary curves, extruded walls, and quaternion-based parallel transport across three cross-section stations** (neither Geometry Nodes nor a purely modal black box). It is extremely well suited to both manual editing by humans in the foreground and programmatic construction by agents:

- **Fully automated non-modal agent control + preservation of 100% of the Live project for human editing**:
  1. Generate `.hairmesh` JSON according to hair flow (`app: "anime-hair-modeler"`; coordinate conversion `from_blender(x, y, z) = (x, z, -y)`);
  2. Call the public non-modal operators in sequence through the live foreground MCP session:
     - `bpy.ops.hairmesh.import_project(filepath=..., scale_mode='MANUAL', scale=1.0, import_head=False)`
     - `bpy.ops.hairmesh.convert()` → `bpy.ops.hairmesh.confirm_conversion()`
     - `bpy.ops.hairmesh.conversion_view(mode='BAKED')`
  3. While generating clean, editable quad hair patches, **retain the complete Live source project**. The human user can press `Shift+Alt+H` in the foreground at any time and directly drag the boundary curves to refine curvature and thickness without rebuilding from scratch.
- **Three essential pitfalls identified through source-code testing**:
  1. **No automatic UVs**: Meshes exported by `HairMesh` contain no UV layer by default. **Installing and using `Mio3 UV` alongside it is strongly recommended** for one-click vertical straightening of hair-patch UVs;
  2. **Running `Confirm` again resets downstream data**: Calling `confirm_conversion()` again overwrites and rebuilds the target mesh, deleting any UVs, vertex groups, and shape keys already created on it. Focus on shaping until the overall form and grouping are finalized, then unwrap UVs and paint weights (or prepare a data-transfer workflow);
  3. **Symmetry centerline vertices are not welded automatically**: With symmetry enabled, the vertices of the hair patches on either side of the centerline are separate by default. After assembling and finalizing the model, use `Snap to Mirror Plane` + `Merge by Distance` to eliminate centerline gaps.

---

## 2. Native NURBS Curve Lofting & Flip-Free Geometry Nodes Sweeps (Preferred Add-on-Free Method for Flowing Shapes)

When `HairMesh` is unavailable, or when flowing long hair, wavy hair, large ear-fur tufts, and ribbon-like locks must be constructed quickly with very few control points, **prefer NURBS curves (rather than Bézier)**. They avoid cumbersome pairs of handles, provide inherently continuous smooth curves, and naturally generate straight parametric UVs.

- **Six empirically tested Blender 5.x NURBS pitfalls (omitting any one can readily cause failures)**:
  1. **Default `2D` flattening pitfall**: `bpy.data.curves.new(..., type='CURVE')` defaults to **`dimensions = '2D'`** (the Z coordinates of all control points silently become zero!). Scripts creating 3D hair-lock curves must explicitly set **`dimensions = '3D'`**;
  2. **`Bezier → NURBS` kinks and swallowed control points**: Converting Bézier curves to NURBS leaves **`use_bezier_u = True, use_endpoint_u = False`** (four points produce a stiff 45° kink, and extruding the fifth, sixth, or seventh point in Edit Mode causes points to be swallowed). Always set **`use_bezier_u = False, use_endpoint_u = True`** (recommended `order_u = 4`);
  3. **Eliminate 180° flips over the crown (Twist)**: The default `Z_UP` can suddenly flip the curve by 180° and twist it like a rope as soon as it passes over the crown or approaches the vertical Z axis. Set **`twist_mode = 'MINIMUM'`**, or use **`SetCurveNormal` (`inputs["Mode"].default_value = "Free"`)** in Blender 5.3 Geometry Nodes to anchor each point's orientation to the outward scalp normal (measured dome-conformity score: `0.9953`);
  4. **Off-center crested profiles and explicit radius connections in 5.3**: Avoid uniform circular tube cross-sections. Use flattened crescent profiles with 4–6 points or diamond profiles with a sharp crest instead (draw them in the XY plane and apply Scale; `bevel_object` respects object `scale` but ignores `location/rotation`). **In Blender 5.3, explicitly connect `GeometryNodeInputRadius → Scale` on `CurveToMesh`** (otherwise all tip-tapering radii become ineffective, producing uniform sausage-like tubes);
  5. **Tip closure and end-cap welding**: `tip_radius = 0` leaves coincident, unmerged vertices, while `use_fill_caps = True` generates unwelded triangular end caps. After conversion to mesh, carefully clean each lock individually or use the `4×4` quad tip closure described in §3;
  6. **Rotate automatic UVs by 90°**: Automatically generated curve UVs run along the curve in the **horizontal `U` direction**. After converting to mesh, rotate them all by 90° before applying vertical gradient coloration and anisotropic highlights.
- **Multi-section lofting and post-conversion shaping**: For broad, flowing waves of loose hair, use Blender 5.3's native **GN multi-curve lofting** directly (loft several differently shaped cross-section curves into a pole-free, all-quad mesh; see `build_nurbs_loft` in `ovm-hardsurface/scripts/hardsurface_ops.py`). This avoids the frustration of manually adjusting single-rail curve twist with `Ctrl+T`. After establishing the overall flow with conventional curves, **convert them to meshes as early as possible and switch to Sculpt `Grab` / `Elastic Deform`** to refine conformity and silhouettes from all 360°.

---

## 3. Low-Poly Quad Control Cage + `SubD` Creased Ridges (`crease_edge`) and Four-Station `4×4` Tip Closure

For hair clusters that require precise control over every edge flow, crisp highlight ridges, or strict compatibility with game and animation topology loops, this is the most dependable add-on-free fine quad-modeling pipeline:

1. **Four-station construction + off-center crested cross-sections + parallel transport**: Arrange closed cross-sections at key stations such as **the root, widest point, turning point, and tip**, assigning each ring independent width, thickness, and twist. Create an off-center primary ridge on the front surface and a gently receding back surface. Project the width axis of the previous ring onto the plane perpendicular to the new tangent and normalize it (switch to an auxiliary axis if nearly parallel). Confirm ring by ring that the ridge is continuous and does not flip before connecting the quads;
2. **Blender 5.x `crease_edge` + premarked `seam` for 100% closed ridge preservation**: Write the primary ridge edges of each hair lock to the floating-point crease layer **`bm.edges.layers.float["crease_edge"]`** (values around `0.45–0.65` adjust blade-like ridge sharpness for collectible figures and anime-style games; **note that the old `bm.edges.layers.crease` has been removed in 5.x**). Premark **`edge.seam = True`** at the same time and use `Subsurf(2–4)`. In testing, creases and seams remained **100% closed and faithfully preserved after subdivision, with no jagged edges**, yielding both sharp highlight ridges and orderly UV seams in one pass;
3. **`4×4` quad tip closure and three subdivision defects**: Let hair roots penetrate the skin or supporting locks slightly. Keep an even number of edges around the tip opening (for example, divide 16 edges into four groups of four to fill a `4×4` quad grid, progressively raising the interior grid points toward the tip), avoiding high-valence star-shaped poles. Enable subdivision and inspect every tip for **① blunt ends (too flat), ② pole pinching, and ③ excessive thinness causing the back surface to penetrate the front and flip faces**. If control relationships depend on curve sampling order, rebuild the mapping whenever the curve's point count or direction changes.

---

## 4. Single-Dome Shell `V` Ripping + Surface-Lifted Flyaways + Two Low-Poly Faux Braid Methods

Especially suitable for projects requiring **low polygon counts (around 20,000 faces for the entire character), a hairstyle that never falls apart from any of 360° of viewing angles, no black gaps between locks, and hand-painted-quality cel shading or simulated translucency through dome normals**:

1. **Single-dome shell `V` ripping**: Shape a smooth eight-sided dome from a single cube or plane to conform to the skull, first establishing the 360° cranial form and a continuous normal field → use **`V` (Rip)** in each designated region to open hair partings, then pull them downward along the curvature and pinch the tips;
2. **Minimal dark inner lining shell**: Create a minimal, solid-colored dark lining shell inside the outer hair (keep the outer form simple and the inner surface clean to reduce visual noise; for a bob haircut, place simplified inverted-cone hair ends along the inner ring to prevent visible cavities in low-angle shots, without cluttering the lining with sculpted details);
3. **Surface-lifted flyaways to break the helmet-like appearance**: Instead of attaching random tubes to a smooth cap, cut **one tiny V-shaped opening directly into the hair shell or animal-ear surface and extrude a flyaway** (sharing the continuous normal field of the main hair). Add only 2–3 delicate strands along the outer silhouette;
4. **Two low-poly faux braid methods**:
   - **Origami cross-cut edge method**: Zigzag folding → array → use `Split Edge` along the weave pattern to create crisp, angular ridges;
   - **Five-sided dual-column instanced heart-shaped lobes**: Instance symmetrical lobe segments (edit one lobe to update the whole braid), producing a fluffy, rounded appearance with very fast reshaping.

---

## 5. Full-Form Sculpting + Three Tiers of Uncompromising AI Crest-Preserving Retopology & Six Figure-Hair Techniques (Adapted for Blender 5.x)

Especially suitable for large fur clusters with considerable creative freedom and an emphasis on flowing sculptural forms, thick collectible-figure hair, and P3 physical 3D-printed hair components:

- **Avoid compromises caused by human fatigue**: Human-authored tutorials often compromise because manual edge refinement is time-consuming, recommending that artists "refine only the two main forehead locks and use the automatic retopology results directly for the remaining secondary locks." For an agent, straightening blade-like ridge edges in batches is merely a matter of processing time—**secondary fur clusters delivered for animation or game engines should likewise preserve their crests and eliminate jagged edges, without leaving rough, defective boundaries**.
- **Blender 5.3.1 `Quadriflow` empirical warning**: Testing found that `quadriflow_remesh(use_preserve_sharp=True, preserve_attributes=True)` **completely loses sharp edges on closed meshes (`out_sharp_preserved = 0`)**. Do not expect it to preserve hair-lock ridges directly!
- **Three-tier crest-preserving retopology strategy**:
  - **Tier 0 (Native direct output)**: When the intended form is clear, use the low-poly control cage + `crease_edge` + premarked `seam` + `SubD` workflow in §3 to achieve the result directly without rework;
  - **Tier 1 (User already owns `QuadRemesher`)**: First divide the sculpted hair volume along its primary ridge into separate front and back materials (`MAT_Front` / `MAT_Back` or `Face Sets → Materials`), then enable **`Use Materials = ON`** to lock the outer silhouette ridge in place;
  - **Tier 2 (Add-on-free high-resolution sculpt-to-quad conversion)**: **Crest-Locked Clamshell**—extract a closed contour loop along the primary ridge, use `Shrinkwrap` to conform two regular quad patches (front and back) separately to the high-resolution sculpt, then weld them along the ridge and mark it as a `Seam`.
- **Practical methods for collectible-figure hair and finely sculpted hairstyles in Blender 5.x**:
  - Establish the overall sculptural form using `Clay Strips` to build volumes → light `Smooth` while preserving the crests → `Pinch` to sharpen the primary ridges → very light `Mesh Filter`;
  - Spindle-shaped strand grooves (elegant recessed grooves tapering at both ends) can be generated consistently using a three-line groove-pressing method along the longitudinal direction, based on `sin(π·t)^p`;
  - When refining only one side of a thin hair patch, use the normal-based half-space condition `dot(v.normal, side_dir) > 0.25` in scripted operations to provide backface penetration protection equivalent to `BackfaceMask`;
  - **Eliminate the modeling-clay or glossy-plastic appearance**: On vertically straightened UVs, overlay a procedurally generated, longitudinally stretched, slightly blurred Detail Normal Map (for example, strongly stretch `Cells` longitudinally and apply a slight blur), or use Geometry Nodes to generate multi-frequency `Wave/Gabor` fine-strand displacement based on straight UVs. Combine this with anisotropic highlights (optionally connect grayscale noise to `Anisotropic Rotation`);
  - **P3 physical 3D printing exemption**: Hair components intended for GK (garage kit) or collectible-figure printing may retain high-density, watertight sculpted shells and appropriately separated components with interlocking joints, without requiring conversion to animation-ready quad meshes.

---

## 6. EEVEE Stylized `Hair Curves` (P2 Offline Rendering Only; Observe Real-Time Engine Limitations)

Suitable for rendering fluffy, cloud-like, or painterly stylized animal fur and soft anime hair directly in Blender EEVEE (**strictly observe the delivery boundary**: P1 real-time interactive platforms such as VRChat / Unity / VRM / UE cannot directly run Blender `Hair Curves`. For real-time projects, use Shell-Fur, polygonal fur clusters, or alpha hair cards instead):

- **Key empirically tested configuration**: Set `Curves` to `Shape = Strip` and disable shadows cast by the curves themselves with **`visible_shadow = False`** (to avoid unwanted, chaotic shadows);
- **Essential rule for preventing lighting reversals when the character turns**: After reading `Attribute("surface_normal")` in the material, **convert it using `Vector Transform (Object → World)`** before connecting it to `Principled BSDF (Roughness = 1.0) → Normal`;
- **Prevent black speckling from EEVEE ray tracing**: Set the material's **`Render Method` to `Blended`** (instead of the default `Dithered`);
- **Automatic base-color inheritance and gentle wind**: Use a shared base-color node group so that the underlying mesh's Color Attribute is automatically inherited by the `Spline` domain of `Curves`. Add `Displace Hair Curves` at the bottom of the stack to produce gentle movement in the wind (for additional shading adjustments, see `ovm-lookdev/references/fur-skin-and-color-extremes.md`).

---

## 7. Onion-Style Six-Layer Crossed Alpha Hair Cards & Hybrid Solid-Geometry/Card Pipeline

Suitable for realistic or semi-realistic characters and high-budget next-generation hybrid characters that require exceptional airiness and strand layering in close-up views:

1. **Six-slot 4K texture atlas with progressively decreasing strand density**: Cover the hairstyle from dense to sparse in sequence—opaque scalp-covering base layer → medium-density primary cards → medium-sparse gap-filling cards → silhouette-breaking groups → extremely sparse flyaways + fine baby hairs along the forehead;
2. **Six layers of cards arranged from the inside outward**: Scalp base color → **`1 dense parent card + 2 semi-sparse child cards in a cross arrangement`** (completely eliminates the paper-thin appearance in side views!) → main-volume silhouette breakers → counter-directional variation → silhouette flyaways → fine baby hairs along the forehead;
3. **Hybrid solid-geometry + sparse-card pipeline**: Use a thick, solid hair core on the inside (§1–§5) to firmly establish volume and silhouette from all 360° of viewing angles. Overlay extremely sparse alpha flyaways only along the hair edges and tips to break up the silhouette—**success depends on strictly matching the core and outer cards in color, brightness, roughness, and highlight frequency bands**;
4. **Avoid harsh hairline edges**: In real-time engines, use **Pixel Depth Offset (PDO)** for hair roots, reduce root AO, and soften the Edge Mask. Inspect the model from all 360° under real-time lighting, paying particular attention to black gaps that expose the underlying surface.
