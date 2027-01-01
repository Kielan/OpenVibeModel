# UV and Texture Strategies, Lighting Validation, and Blender 4.2+/5.x Rendering and Shading Engineering Pitfalls

> **Engineering fundamentals**: Texture clarity depends on **UV utilization and visual-frequency discipline**, not blindly piling on 4K/8K noise. Good lighting enhances good forms; spectacular lighting can conceal bad topology. Silent changes in Blender 4.2+/5.x engine identifiers, Principled BSDF v2 sockets, Cycles GPU fallback, the compositor, and color management (`AgX` vs. `Khronos PBR Neutral` vs. `Standard`) can completely distort a sound artistic intention in the viewport.

---

## 1. Selecting UV and Texture Strategies According to the Target

### 1.1 Five UV Architecture Decision Options

| UV strategy | Suitable assets and objectives | Essential production rules |
| :--- | :--- | :--- |
| **1. Single Hand-Painted Atlas** | Anime / Live3D / stylized indie games (e.g., one 4K primary texture + separate control maps, or 1K accessories / 2K head and body) | Unwrap the front face as **one continuous, symmetric UV island with no center seam** (centerline `U=0.5`; hide seams at the hairline, behind ears, and beneath jaw) for SDF compatibility and detailed painting. Deliberately allocate `1.5×–2.5×` texel density to the face and eyes if needed |
| **2. Gradient Strips / Straight Rectangular UV Strips (`UV Squares`)** | Stylized hair, faux braids, ribbons, cel-shaded clothing, and pixel-precise interior outlines | Straighten hair cards, braid segments, and clothing UVs into **perfectly horizontal/vertical rectangular strips with consistent orientation**. One longitudinal gradient can create dark roots → soft middle → bright tips and continuous angel-ring highlights. Axis-aligned UVs keep hard-edged color blocks and interior ink lines free of aliasing even in 5cm close-ups |
| **3. Multi-Tile UDIM (`1001+`)** | AAA PBR film/close-up assets, high-fidelity realistic characters, and multipart heavy armor | Separate head, torso, clothing, and equipment into multiple tiles to maintain consistent high texel density, rather than forcing everything into one 8K texture and exhausting VRAM |
| **4. Trim Sheets & Floaters** | Hard surfaces, mecha, weapons, and repeated armor patterns/rivets/heat vents/inscriptions | Build large silhouette-breaking components as real 3D geometry. For shallow surface relief and industrial micro-details, bake normals/AO/height using **Trim Sheets or high-poly Floaters**. Never cut dozens of holes directly into broad smooth curved surfaces and destroy their topology |
| **5. Mirrored Overlapping UVs vs. Intentional Symmetry Breaking** | General texel-saving strategy for all asset categories | Limbs, hands, feet, and symmetric accessories can use mirrored overlapping UVs to double texel density (during baking, offset the entire mirrored half by `U + 1.0` to prevent overlapping bake artifacts). **Scars, asymmetric animal markings/patterns, Heterochromia, chest-emblem lettering, and one-sided battle damage** require separate, independent UV islands |

### 1.2 Hard-Edge Baking, Texel Density, Mip/Bleed, and Texture Compliance Checks
1. **4-in-1 hard-edge synchronization rule (mandatory for low-to-high-poly normal baking)**: Every low-poly hard edge requiring a sharp transition must be assigned **all four**: `Bevel Weight` + `Crease = 1.0` + `Mark Sharp` + **`Mark UV Seam`**. Hard shading edges without corresponding UV seams inevitably produce black normal-map seams!
2. **Texel density and Mipmap Padding (prevent black bleed)**: First use `Average Island Scale` for ordinary components (increase weighting for primary visual areas such as the face and eyes as needed). Leave at least **`4–8px` (1K/2K)** or **`8–16px` (4K)** for inter-island spacing and texture-edge extension (Bleed / Margin). Otherwise background black pixels will bleed into model seams as distant views switch mipmaps.
3. **Texture resolution restraint and channel conventions**:
   - Game-industry examples (such as statistics covering 460+ textures from *Marvel Rivals*): approximately **65% are `1024×1024`** (accessories/shoes/masks), **28% are `2048×2048`** (head/torso/core clothing), and only **~4% are `4096`**.
   - **Normal-map green-channel handedness**: The DirectX convention (UE5 / most commercial game `_N` maps) is **`-Y`**. When importing into Blender (OpenGL **`+Y`**), invert the green channel for preview (or separate RGB after Image Texture and apply `1 - G` to G).
   - **Common channel-packing conventions**: `_ORM` (`R=AO, G=Roughness, B=Metallic`; image color space must be **`Non-Color`**. Never mistakenly use `sRGB`, which causes nonlinear distortion of metallic and roughness values!). Stylized assets often additionally use `_S` (stepped specular/tint map), `_E` (emission), and hair `AN/AO/ID/M` texture sets.
4. **Automated technical texture inspection**: Before delivering textures and normal maps, run `check_maps.py` from `ovm-review-tech` to automatically check PNG IHDR/bit depth, 8-bit unit tangent-space normal bounds (`|‖n‖ - 1| ≤ √3/255`), negative-Z reversed normals (`B < 127`), channel-isolation safeguards for image edits, and **Nyquist texel-bandwidth validation (at least `≥ 4.0px` per cycle)** to prevent moiré in fine fabric weaves at medium and long distances.

---

## 2. Hair Anisotropy, Tangent Flow, and Cross-Material Contrast Rules

### 2.1 Removing the Plastic Appearance from Solid Stylized Hair (Anisotropy + Detail Normal)
Simply enabling `Anisotropic` on smooth hair tufts produces stiff highlights resembling clear-coated plastic tubes. A proven production recipe (Pavel Drabkin / Riot-style examples):
1. **Unify hair-strand tangent directions (choose either approach)**:
   - *Lightweight method without Flow Map*: Completely straighten all hair-tuft UVs into rectangular strips pointing in the same direction (all downward or all upward).
   - *UV-independent method*: Paint a **Flow Map (Anisotropic Direction Map)** to guide highlights across UV seams.
2. **Overlay a longitudinal striped Detail Normal Map (essential step)**: Add a slightly blurred Detail Normal consisting of parallel vertical stripes with varied widths and spacing along the hair flow. Procedurally, use `Cells` / noise with unlocked aspect ratios, stretch it strongly along the longitudinal direction (e.g., `Scale X ≈ 4.2, Y ≈ 0.04`), and blur slightly; hand-paint along the path for complex curls. This immediately breaks up stiff highlight bands into silky, hand-painted-looking waves.

### 2.2 Avoid Uniform Plastic Reflections and Respect Curved-Surface Boolean Normal Behavior
- **Break the default plastic coating**: Never leave the entire character with the default Principled BSDF `Roughness 0.5 / Specular 0.5`. Clearly distinguish light-absorbing velvet fur (`0.78–0.95` + `Sheen`), matte cloth (`0.80–0.92`), semi-matte leather (`0.38–0.55`), brushed metal (`Metallic 0.85–1.0, Roughness 0.20–0.38`), and wet glossy corneas/paw pads/patent leather (`0.02–0.18` + `Coat`). See `fur-skin-and-color-extremes.md` for detailed parameters.
- **Binary Metallic rule**: Except for rare cases such as oxidation transitions or coatings, metallic values should be either `0` or `0.85–1.0`. Establish metal layering through **Roughness variation (high roughness in dirt-collecting crevices, low roughness on worn edges) + clear, broad bevels**, not an ambiguous `0.4` gray metal.
- **Normal behavior around holes cut into curved surfaces (disproving the universal applicability of `Weighted Normal`)**:
  - For flat hard surfaces, use `Shade Smooth → Smooth by Angle (GN) → Weighted Normal`.
  - **Never apply `Weighted Normal` directly to holes cut into curved armor, helmets, or cylinders** (in Blender 5.3.1 tests, peak normal-angle error actually worsened from `32.97°` to `39.65°`!). Duplicate and preserve the intact smooth curved shell from before cutting, and use **`Data Transfer (CUSTOM_NORMAL, POLYINTERP_NEAREST, max_distance)`** to reduce the error to `0.65°` (affects only the outer curved shell, automatically excluding the cutout's interior walls and bevels).

---

## 3. Studio Lighting and LookDev Validation System

> **A two-way warning: bad lighting can ruin an excellent model, and spectacular lighting can hide basic mistakes.** Never use overexposed Bloom, extremely dark backlighting, or heavy filters to conceal intersections, collapsed forms, or normal-related holes. Likewise, do not misjudge dark or stylized materials under a single default gray lighting setup.

### 3.1 Four Validation Lighting Setups and Their Distinct Responsibilities (Preventing Single-View Blind Spots)

| Validation environment | What it specifically checks | Blind spots and pitfalls |
| :--- | :--- | :--- |
| **1. Clay + Neutral studio lighting** | Major volumes, silhouette proportions, and plane transitions (first pass the form review in `ovm-review-aesthetic`) | **Matte gray clay conceals 70% of curved-surface normal ripples**; it cannot replace specular and material validation |
| **2. Glossy Red / Car-Paint Matcap inspection** | Pinching around hard-surface cutouts, small dents in organic cheeks/foreheads, and seam creases | Tests surface smoothness only; does not represent color or stylized shadow rhythm |
| **3. Standard three-point lighting + dual rim lights (Key + Restrained Fill + Rim/Kicker)** | Character volume and layering, silhouette separation from background, stability of dark/light fur color anchors | **Most common pitfall**: Raising global Fill Light drastically to brighten the image washes dark hair into pastel gray-green plastic and flattens white collar highlights. Brighten through local-color clarity and shadow hue shifts instead; keep fill restrained |
| **4. Neutral low-contrast HDRI vs. dramatic/night lighting** | Neutral HDRI calibrates real PBR Albedo/Roughness relationships; dramatic/dark lighting checks for clean shadows, readable pure black/white fur, and lively eye brightness | Never begin by using high-contrast warm/cool dramatic lighting to fake atmosphere; switch back to neutral HDRI and rotate through multiple views to recheck |

### 3.2 Lens Focal Length and Same-Camera Evidence
- Use **`85–150mm`** narrow-FOV telephoto lenses for character/creature form review and LookDev presentation (avoid the facial bulging associated with close-up views using Blender's default `50mm`). Physical collectible figures and designer toys can be compared using **`150–300mm`** lenses.
- For repeated LookDev comparisons, lock camera position, focal length, and exposure (use `view_studio.py` from `ovm-core`) so observed changes come from real material/lighting improvements rather than an illusion caused by changing the viewing angle.

---

## 4. Blender 4.2+/5.x Rendering, Shader, and Color-Management Engineering Pitfalls

### 4.1 Choosing Among Three Color-Management Transforms (AgX vs. Khronos PBR Neutral vs. Standard) — The Most Common Source of Color Shifts!

> Before adjusting materials or comparing them against concept art, **first inspect `scene.view_settings.view_transform` and `look`**. Blindly changing texture saturation or lighting intensity without knowing the active View Transform only makes the image muddier.

| View Transform | Optical behavior and practical effects | Best applications | Critical pitfalls and safeguards |
| :--- | :--- | :--- | :--- |
| **`AgX`** *(Blender 4.0+ default)* | Automatically rolls bright and highly saturated colors smoothly toward warm hues/white and **actively desaturates** them, simulating film-like highlight roll-off | Realistic PBR, Cycles cinematic strong lighting/high dynamic range (HDR) scenes, metal/glass caustics | **Major pitfall for anime/hand-painted textures**: Bright candy colors, fluorescent pink/cyan, and clean pink skin painted in CSP/PS are washed gray and orange. If texture saturation is drastically increased to counteract AgX, importing into Unity/Warudo immediately produces toxic fluorescent colors |
| **`Khronos PBR Neutral`** *(Blender 4.2+)* | Designed for color calibration of e-commerce, product, and game PBR assets: nearly **1:1 with no color shift or desaturation** in low/mid brightness regions, with gentle compression only in extreme highlights to prevent clipping | **PBR texture color checking, designer toys/collectible figures/product presentation, and NPR × PBR hybrid assets** (balances accurate high-saturation local colors with unclipped highlights) | Extreme cinematic overexposure does not have the same film-like roll-off as AgX, but this is the most honest general-purpose LookDev color-calibration baseline |
| **`Standard`** | No tone mapping; **faithfully reproduces sRGB concept art and hand-painted Albedo values 1:1** | **Pure Unlit hand painting, high-purity cel shading/Live3D 2D appearance, matching original color palettes** | Even slightly excessive scene lighting or Emission can cause **hard RGB channel clipping in highlights (dead white or muddy yellow patches)**. When using `Standard`, strictly restrain light/emission intensities and reserve highlights for controlled ramps or restrained compositor Glare |

### 4.2 Tested Blender 4.2+/5.x API and Rendering Pitfalls (Including 5.3/5.4+ and the 6.0 Transition)

1. **Cross-version EEVEE engine identifiers**: Blender `4.2–4.x` uses **`'BLENDER_EEVEE_NEXT'`**, while Blender **`5.0+`** returns to **`'BLENDER_EEVEE'`**. Scripts must switch dynamically using `bpy.app.version` or enum introspection, never hardcode the old identifier.
2. **Silent Cycles CPU fallback (7× performance penalty)**:
   - Many external/commercial `.blend` files are saved with `scene.cycles.device = 'CPU'`, or specify `'GPU'` but have **zero** `CUDA / OPTIX / METAL / HIP / ONEAPI` devices enabled under `preferences.addons['cycles'].preferences`. Cycles silently falls back to CPU without an error and runs seven times slower.
   - Never blindly modify user preferences! First use `scene_probe.py` from `ovm-core` to take a side-effect-free snapshot of actually available GPU devices. Confirm they are enabled before setting `scene.cycles.device = 'GPU'`.
3. **Principled BSDF v2 / 5.4+ OpenPBR dynamic socket introspection (never guess socket names; prevent localized-UI errors)**:
   - Never look up a node by its display name `"Principled BSDF"` (the Chinese UI immediately raises `KeyError`). Always identify it using **`n.bl_idname == 'ShaderNodeBsdfPrincipled'`**.
   - Exact Principled BSDF v2 socket names: **`Specular IOR Level`** (not `Specular`), **`Coat Weight`** (not `Clearcoat`), **`Sheen Weight`** (not `Sheen`), **`Subsurface Weight`** (not `Subsurface`), **`Transmission Weight`** (not `Transmission`), and **`Anisotropic`** (never `Anisotropic IOR Level`).
   - For Blender 5.4+ new shader nodes (such as **OpenPBR Surface**) or any node with uncertain sockets, first run `scene_probe.py --describe-node <bl_idname>` to read every actual input/output socket name and type inside a temporary scratch node tree, without side effects.
4. **Breaking API migrations during the Blender 5.x → 6.0 transition**:
   - **`Material.use_nodes` / `World.use_nodes`**: Writing these in 5.3+ triggers `DeprecationWarning` (removal expected in 6.0). In 5.x, check **`mat.node_tree is not None`** directly; write `use_nodes = True` only when `bpy.app.version < (5, 0, 0)`.
   - **5.0+ compositor architecture migration**: The old `scene.node_tree` and `CompositorNodeComposite` have been replaced by **`scene.compositing_node_group` + `NodeGroupOutput`**. Properties such as the `Glare` mode have moved into **MENU input sockets**. Always use `hasattr` and `--describe-node` introspection before writing compositor scripts.
   - **Cycles / material properties moved upward**: `scene.cycles.use_persistent_data` → **`scene.render.use_persistent_data`**; `mat.cycles.displacement_method` → **`mat.displacement_method`**.
   - **EEVEE shadow-pool limit**: The `eevee.shadow_pool_size` enum maximum is `'2048'`. In large scenes with many lights, disable `use_shadow` on auxiliary fill/ambient lights to prevent shadow-pool overflow and black flickering.
   - **EEVEE `Render Method: Blended` silent Z-buffer fallback**: In 4.2+/5.x, if no transparent node participates in the node tree, the material-slot order is automatically ignored. Insert `Mix Shader(Transparent BSDF, Main, Fac=Value(1.000))` to lock the draw queue (see `lookdev-npr-pbr-hybrid.md`).
5. **Baking, paths, and visibility pitfalls**:
   - **Multires normal baking**: If the viewport level is not set to zero, the bake produces an empty image. Set `levels = 0, render_levels = total`.
   - **Cycles AO baking**: Isolate the target component (remove surrounding occluding clutter) and set a reasonable `distance` (e.g., `≈ 0.08` for character components), or the bake will be entirely black.
   - **Relative paths and export**: Never pass Blender's `//textures\foo.png` to `PureWindowsPath` (which misinterprets it as a UNC path). Always use `bpy.path.abspath` / `bpy.path.basename`; explicitly add `export_materials="EXPORT"` for GLB export.
   - **Viewport-hidden / render-visible mismatch**: Commercial assets often set clothing/hair to `hide_viewport=True, hide_render=False`. Before LookDev inspection and rendering, use `scene_probe.py` to check `visibility_mismatch`, preventing missing parts that result in bald or unclothed characters.
