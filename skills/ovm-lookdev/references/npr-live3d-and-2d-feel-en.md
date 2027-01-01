# Core NPR, Live3D, and Hand-Drawn-Quality 2D Appearance Techniques

> **First principle (artistic illusion takes precedence over physical correctness)**: Making a 3D model look like first-rate hand-drawn concept art or premium Live2D does not mean adjusting physical lighting until it happens to look good. It means **systematically removing physical normal and self-shadow information that exposes 3D edges and muddy gray volumes, then reconstructing lighting, ink lines, gaze, and perspective according to the layer logic of 2D illustration**. Remember that **a 2D appearance is a whole-body visual contract**: perfecting an anime face while leaving oily cylindrical 3D gradients below the neck (the 2D head / 3D body disconnection) immediately exposes the illusion when the camera pulls back.

---

## 1. Establish the 2D Appearance Coordinates: Six Continuous Perceptual Axes and the Style Spectrum

Applying a tutorial blindly after choosing the wrong style coordinates is responsible for 90% of anime/Live3D works that fail to resemble their intended style. Before starting, establish a position along **`ArcSys Guilty Gear (extreme flat cel shading) ↔ miHoYo / Live3D (clean hand-painted appearance + controllable volume) ↔ Endfield / Lupin III (NPR face × PBR body materials)`**, then align the target using six continuously adjustable perceptual axes (rather than forcing every work into a single recipe):

| Perceptual axis | Extreme flat 2D end | Live2.5D / 360° hand-painted balance sweet spot | Cinematic atmospheric 3D end |
| :--- | :--- | :--- | :--- |
| **1. Geometric honesty of perspective** | View-dependent layered placement tricks / 100% head Z-axis flattening | Moderate camera-aligned lattice flattening (`40%–65%`) / rounded low-poly masses with telephoto perspective | Real wide-angle high/low-angle tension and physical depth of field |
| **2. Cleanliness of facial lighting** | 100% shadowless flat vector color blocks | Minimal nose accent + soft blush + clean jaw/SDF shadows | Environment-tinted cel lighting + strong neon rim lighting |
| **3. Outline presence and personality** | 2–3px white paper-cutout outer border + fine colored inner lines | Extremely fine pencil/watercolor lines derived from base colors | Highlight edges and colored shadow edges instead of black outlines |
| **4. Degree of hand-painted texture intervention** | Minimal flat and gradient color blocks | **70% hand-painted Albedo fold shading + 30% real-time toon shading** | Fine material textures + highly saturated shader transition bands |
| **5. Dynamic expression across viewpoints** | 2D manga-symbol switching + highly elastic jelly-like bounce | Counter-parented head/body pendulum motion + jelly-eye highlights + light ear/hair physics | Realistic cloth simulation against legs + complex interactions with a 3D environment |
| **6. Composition and environmental context** | Solid-color/flat graphic presentation board + fixed-camera half-body view | Alpha-channel compositing into a 2D desktop and blurred background | Complete 3D neon night street / physically lit stage |

---

## 2. Custom Normal Transfer and the Discipline of Decoupled Normals

A character's face is the area most likely to expose a cheap 3D appearance instantly. Default smooth normals amplify tiny variations around nostril wings, cheekbones, and socket edges into fragmented muddy gray shadows.

### 2.1 Two Practical Custom-Normal Workflows
1. **Egg-shaped proxy `Data Transfer` (robust general-purpose method)**:
   - Create a highly subdivided ellipsoid/egg-shaped proxy mesh (**do not use a cylinder**, which creates horizontal cuts across the forehead and chin, or **an unstretched sphere**, which causes pulling in front of the ears). Align it with the head rotation center and apply transforms.
   - Select **`Face Corner Data → Custom Normals`**. The mapping mode must be **`Projected Face Interpolated`** (**never select `Nearest`**, because the sockets, nostrils, and inner mouth-seam edges can capture back-facing normals and produce black spikes).
   - Place `Data Transfer` after `Subdivision`, and **finalize the normal strategy before producing large numbers of facial shape keys**. If an animated character retains a live proxy, attach it to the head bone using an `Armature` constraint so it follows the motion.
2. **Manual vector pasting from tilted reference planes (ArcSys / 2AM extreme hard cel shading)**:
   - In Edit Mode, construct several tilted reference planes (flat front face, slightly angled nose sides, slightly downward-facing sockets). Use `Knife` to cut a **Rembrandt triangle** into the cheekbone/cheek region (for cute or juvenile characters, move it down to the middle cheek; placing it immediately below the eye makes the character look older). Paste normals region by region with `Copy Vector → Paste Vector`; use `Reset` on the crown and back of the head to retain normal three-dimensional lighting.

### 2.2 Mandatory Exclusions and the Rules for Preventing Normal-Induced Tearing
- **Regions that must be excluded from smooth proxy normals by setting vertex-group weights to `0.0` (or separating them into independent meshes)**:
  1. **Oral Cavity and inner lips**: Never borrow outer-cheek normals, or the mouth interior will display strange reflections or dark gray cuts when opened.
  2. **Nasal Cavities and deep inner eyelid rims**: These can easily capture reversed normals and produce black patches.
  3. **Deep hair recesses and inward-folded hair undersides against the neck**: Hair transmission should use a separate zero-thickness dome proxy (see `lookdev-npr-pbr-hybrid.md`), never the facial proxy.
  4. **Rigid hard armor, metal accessories, and sharp mechanical parts**: If mechanical facets are smoothed by a spherical proxy, they immediately become soft, soap-like masses.
- **Why forcing normal seams against the geometry ruins cel shading**: Under hard-edged binary shadows, conflicts between sudden normal discontinuities and topology edge directions are amplified into jagged black lines and flickering dark patches. The mesh geometry itself should retain the minimum effective smooth curvature. Do not sculpt realistic muscle grooves into a hard-edged cel-shaded face and then try to hide them by forcing the normals.
- **Dynamic cel-shading verification (rotate the key light)**: After constructing `Diffuse BSDF → Shader to RGB → Constant color ramp`, custom normals, or facial SDF, **physically test the response by rotating the key light**. Markings and color blocks should stay fixed while the light/shadow boundary moves naturally with the key light. If the light rotates but the color blocks remain completely unchanged, immediately investigate whether shadows have been painted permanently into textures, material partitions are wrong, or the lighting direction has been locked. Keep pose, camera position, and exposure identical for before/after comparisons.
- **Shading normals and outline normals must be decoupled**: Extruding an inverted-hull outline directly along flattened facial shading normals tears holes around the nose tip, eye corners, and lip edges. Bake separate continuous smooth averaged normals into vertex colors or a dedicated UV set (such as `UV7`) solely for outline extrusion.

---

## 3. Facial SDF Shadow Textures and Light-Driven / Hand-Keyed Control

When a character needs frequent extreme expressions, or when native mesh normals should be retained for rim light and environmental reflections, **facial SDF (Signed Distance Field / Threshold Map)** is preferable to normal overrides:

1. **Core advantages**: Pixel-level shadow contour control, complete immunity to normal jitter caused by expression deformation, and full preservation of native mesh normals for environmental reflection and rim light.
2. **Two standard driving architectures**:
   - **Game-runtime three-empty head-space driver (miHoYo / Endfield style)**: Parent three reference objects, `Head Origin` / `Head Forward (F)` / `Head Up`, to the head bone. Project the horizontal key-light vector `L` into head-local space, compare **`threshold = acos(F·L) / 180°`** with a grayscale SDF texture assembled from 6–12 artist-painted frames (typically 8), and automatically sample the same texture with horizontal mirroring when light comes from the opposite side.
   - **Blender EEVEE 360° single-map mirroring + shared internal `Value` Node Group (Ito style)**: Use one SDF texture with a mathematical flipping network based on `v ∈ [0, 2)` (see `lookdev-npr-pbr-hybrid.md` for the full singularity-free formula). Encapsulate `Value` inside a shared cross-material Node Group to lock facial skin, sclera, and eye-shadow synchronization. For short films or fixed performances, **hand-keying `Value` directly** often produces better imagery than automatically linking it to the key light, because every frame can place shadows in the most appealing position.
3. **Conceal bowl-shaped sclera shadows and coordinate bangs shadows**:
   - Sample a **single grayscale value** from the threshold map at the region surrounding the eye, and fill the entire **sclera and eye-shadow UV regions with one flat value**. The moment the threshold is crossed, they switch as a whole between `0 ↔ 1`, completely removing oblique curved-surface shadows from the concave sclera.
   - Standard horizontal SDF responds only to horizontal light rotation. Strong high/low-angle lighting requires additional top/bottom transitions or rim lighting. Prefer separate ultrathin semitransparent cards for bangs shadows, or screen-space depth offset combined with a hair-root `depth shadow width mask` (black at the roots, gradually fading to white downward) to avoid discontinuities on an exposed forehead.

---

## 4. Three Outline Workflows, Mandatory Zero-Width Exclusions, and Colored Ink Techniques

### 4.1 Choosing Between Blender's Three Outline Workflows

| Workflow | Role and key advantages | Limitations and application boundaries |
| :--- | :--- | :--- |
| **1. Inverted Hull (`Solidify` Flip Normals / GeoNodes)** | **Primary approach for real-time games, VRChat, and Live3D**: no frame-rate overhead, follows skeletal deformation in real time, compatible with Unity/UE/Warudo | Requires smooth extrusion normals to prevent hard edges from splitting; carefully suppress unwanted interior lines with vertex groups/vertex colors |
| **2. Grease Pencil Line Art modifier** | **Leading choice for Blender film animation and illustration** (has comprehensively replaced outdated non-real-time `Freestyle`): real-time viewport previews + one-click baking to GP keyframes; manually erase and redraw erroneous lines on individual frames | Automatic stroke-width variation is inferior to hand drawing and cannot be directly exported as real-time skeletal outlines for games |
| **3. Compositor `Kuwahara + Laplacian` (normal/depth outlines)** | Remove the 3D appearance through post-processing with no mesh changes; multiply outline colors by lighting/environment colors to vary them naturally | Strongly depends on Z/Normal passes, works only for Blender render output; increasing Kuwahara size excessively swallows facial features |

### 4.2 Line-Width Modulation, Mandatory Zero-Width Exclusions, and Colored Ink Rules
1. **Variable width using vertex groups / `COL0` vertex colors**:
   - For Blender `Solidify` outlines, create a vertex group (global baseline `0.5`) and use Weight Paint to control stroke pressure as if using a fountain pen (face interior `0.0–0.2`, clothing corners and outer silhouette `0.7–1.0`). Game pipelines (such as the measured `COL0.G` in *Marvel Rivals*) similarly enforce tiers: soft cartoon faces `0.00–0.04`, heavy armor/major silhouettes `0.20–0.30`. Add **camera-distance compensation (Distance Fade)** to prevent marker-thick outlines when close to the camera.
   - For interior hair-tuft and cloth-fold structural lines, explicitly mark the intended edges (Sharp / Seam / texture Alpha ink lines). Never let automatic depth outlines scatter stray lines across the face.
2. **Mandatory Zero-Weight Exclusions**:
   - **Mouth Interior, Nostrils, upper/lower Eyelashes, Eye Cornea/pupils**, and for most cute characters the **center of the nose tip, inner eye corners, and lip seam**, must have outline weights forced to **`0.0`** (or use material slots without outlines). Otherwise the mouth and eye contours immediately become muddy black masses.
3. **Fine colored outline rules (no thick dead-black borders)**:
   - Top-tier Live3D and illustration-quality 3D almost never use pure black `#000000` outlines. Instead, **derive outlines from each material's base color by lowering value, increasing saturation, and shifting warm/cool hue slightly** (snow-white hair with cool gray-blue lines, warm orange hair with caramel-brown lines, magenta hair with deep burgundy lines, Chinese rice-paper aesthetics with pale cyan-gray lines).
   - **Rescue silhouettes on dark backgrounds**: When placing dark characters against dark backgrounds or livestream presentation boards, add a **2–3px white paper-cutout outer border** in the compositing layer or Shoost to reinforce the 2D standee illusion and restore silhouette readability. For **blade-like rim lighting**, use an inverted white/warm-gold outline shell + fully transparent secondary side material to precisely replace unstable Fresnel highlights on the chest.

---

## 5. Rules for Graphic Color-Block Shading Without Muddy Gray

1. **Three clean color bands (never multiply by black/gray)**: Clear pale base color → **warm peach-orange/warm pink light/shadow transition band (Terminator Saturation Boost)** → **cool gray-purple or highly saturated warm coral shadows**. Create a sense of visual breathing room through hue shifts rather than simply darkening toward gray.
2. **Do not enable default SSAO on flat-shaded anime faces**: Unless the mesh is absolutely planar, default screen-space ambient occlusion (SSAO) creates gray, muddy shadows around nostril wings, sockets, and mouth corners, instantly breaking the illusion.
3. **70% hand-painted Albedo + 30% real-time toon shading**: In Unlit/Base Color mode, paint cheek blush, darkened hair roots, and soft warm/cool cloth folds directly into the local-color texture. Real-time toon shading should only provide clean overall light direction and colored rim lighting, substantially reducing multi-angle failures.
4. **Control shadow-step softness separately for each material**: Do not use one hard-edge threshold for the entire character. Outer hair cards and clothing folds retain crisp two-step shadows; broaden `Shadow Blur` for inner back hair to simulate diffused transmitted light; make cheek transitions slightly softer than clothing. Disable volumetric self-shadowing inside the mouth during wide-open expressions so it appears as full, clean flat color blocks (prevent gray oral-cavity walls from appearing when the mouth opens).
5. **Macro-close-up vector appearance and visual denoising**:
   - Make anime blush strokes (`////`), winged lashes at outer eye corners, and 2–3 stray hairs at the silhouette into **independent floating micro-cards 1–2mm from the surface**. Close-ups retain sharpness without pixel blur, and the cards support expression switching.
   - De-sculpt the frontal nasal bridge, retaining only an extremely subtle warm nose accent (such as a 4-Quad micro-pyramid nose). Reveal the delicate nose-tip silhouette only in `75°–90°` profiles.
   - Keep the rear-hair lining shell low-poly and solid dark to reduce noise. Concentrate line and color-band detail on the outer silhouette and lit bangs.

---

## 6. 2D-Style Eye and Hair Shading and Cross-Platform Real-Time Shader Contracts

### 6.1 Core 2D-Style Eye and Hair Shading
- **Prevent goldfish eyes and downward-looking eyes from low angles**: Recess or slightly concave the iris so bulging sclera does not appear from the side, while fitting the socket and iris card to the subtle curvature of the head so low-angle views do not turn the eye shape droopy.
- **Single-sphere parallax / MatCap + bright lower crescent + dark-scene brightness clamp**: For offline/hybrid rendering, use dual-layer eyes or single-sphere Fresnel parallax irises. For cartoon shading, overlay MatCap lens reflections and a warm bright crescent in the lower half of the iris. Set a **minimum eye-brightness clamp** in night or strongly dark scenes to prevent the pupils from becoming black and lifeless.
- **Jelly eyes and 2D expression layers**: Build eye highlights as independent micro-cards with translation/rotation/scale Blendshapes for livestream pendulum drivers. Provide standard 2D switching cards for a darkened forehead gradient, expanded blush, and star/heart/spiral pupils.
- **Eyebrows / upper lashes visible through bangs**:
  - Real-time engines (Unity / Warudo / UE) use **Stencil Buffer** (bangs write a stencil value; brows/upper lashes are revealed only where that value matches; **never use `ZTest Always`**, which makes eyebrows appear through walls). In the transparent queue, the Render Queue of blush/teardrops must be lower than that of eyeglass lenses, or blush will not be visible when glasses are worn.
  - Blender real-time viewport uses a single-mesh EEVEE `Blended` material-slot draw order + `Value(1.000)` transparency trigger (see `lookdev-npr-pbr-hybrid.md`); offline compositing uses `View Layers + Holdout`.
- **2D-style hair**: Divide masses from a unified spherical crown to preserve continuous spherical normals + zero-thickness dome normals for faux light transmission + per-material `Is Shadow Ray` to remove inter-tuft self-shadowing + vertically aligned UVs to drive Kajiya-Kay angel-ring highlights.

### 6.2 Perspective Illusion Controls and Cross-Platform Real-Time Shader Contracts (Blender → Unity / Warudo / VRChat)
- **Form review and livestream cameras**: Use **`85–150mm`** narrow-FOV telephoto lenses for review/display (avoid default 50mm facial bulging). Never use orthographic projection with handheld camera shake. For an extreme 2D livestream appearance, attach a **camera-aligned lattice to compress the head along the viewing Z axis**, treated as a continuous artistic control: **`0% ↔ 40%–65% (sweet spot: remove distortion while retaining roundness) ↔ 100% (pure paper cutout)`**.
- **Target runtime shader contracts (align modeling/UVs/vertex colors in advance)**:

| Target platform / shader | Core capabilities and advantages | Critical limitations and upstream Blender requirements |
| :--- | :--- | :--- |
| **VRM standard (`MToon`)** | Broad cross-software compatibility (VSeeFace / VRChat / Warudo / VRM 1.0) | Only single-color smoothly graded shadows, easily overexposed in strong light, resembles a bright emissive sticker in darkness. Albedo must contain 70% of soft folds and warm/cool shadows; outlines need smooth normals to avoid splitting |
| **Unity / VRChat / `.warudo` (`lilToon`)** | **Commercial mainstream for anime/Kemono**: warm/cool two-step shadows, highly saturated transition bands (Terminator Boost), stencil-based brows visible through bangs, natural environmental integration in dark scenes, multi-channel emission/fur specialization | Sacrifices general-purpose pure `.vrm` compatibility and requires Unity packaging. In Blender, reserve clean independent stencil material slots (separate bangs/brows/lashes), straight hair UVs, and independent highlight/expression cards |
| **Warudo Pro (`NiloToon`)** | Commercial-grade environment-tinted shadows, screen-space bangs shadows on the face, minimum eye-brightness clamping in darkness; also highly suited to long-muzzled furry characters | Licensing restrictions; in Blender, ensure a continuous front-face UV without a center seam for SDF and hair-root shadow-width masks |
| **VRChat Furry / Hybrid (`Poiyomi`)** | Primary choice for Western furry/hybrid/sci-fi visors: MatCap overlays, soft fur-edge Rim, AudioLink/emissive anchors, rich outline and normal channels | Material slots and texture channels can proliferate; strictly control the number of material slots in Blender, separate matte fur from low-roughness patent leather/emissive slots, and export clean custom normals |

> **The final 2%–3% of 3D telltales remaining in side-by-side Live3D blind tests**: Even if the front view is already 97% convincing, enlarged close-ups can still reveal four weaknesses: ① **semitransparent mesh-fabric edges are too hard** (lack feathered watercolor gradients); ② **geometric lash-band curvature is too mechanically regular** (lacks the thick middle and softly tapered ends of a dip pen); ③ **fur/ear-fur edge pixels are slightly rounded and blunt** (lack sharp pen-like negative space); ④ **a wide-open mouth in profile exposes subtle 3D lip-wall depth**. Prioritize these four points when pursuing the strongest possible 2D appearance.
