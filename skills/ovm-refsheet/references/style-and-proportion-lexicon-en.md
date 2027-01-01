# 3D Art Style, Head-to-Body Ratios, and Cross-Proportion Translation Reference (Open Engineering Guardrails)

**Contents**: [I. Three-Axis Decoupling Framework](#i-three-axis-decoupling-framework) · [II. Open Spectrum of 3D Art Styles](#ii-open-spectrum-of-3d-art-styles) · [III. Quantitative Head-to-Body and Build Gradients](#iii-quantitative-head-to-body-and-build-gradients) · [IV. Cross-Style and Cross-Proportion Translation Principles](#iv-cross-style-and-cross-proportion-translation-principles)

> **Usage (Non-Closure engineering guardrail principle)**: This file provides **Open Reference Guardrails** for turnaround prompt compilation and proportion verification, not a closed menu of genres. Use it alongside the continuous-spectrum and commercial layering guide `prompt-vocabulary-and-translation.md` and the `ovm-core` visual vocabulary (`visual-lexicon.md`). When confirming a style with the user, inspect the original illustration first and provide **one best-fitting recommendation + 1–2 high-value alternatives**. Do not recite the whole table for the user to choose from. For hybrid styles (e.g., Endfield-style realistic techwear + luminous anime face + animal ears) or genres outside the vocabulary, freely combine the three axes: facial type/species × rendering/material grammar × head-to-body ratio and build.

---

## I. Three-Axis Decoupling Framework

Before describing the target 3D model, consider three independent dimensions separately (aligned with [ovm-head-face/cranium-and-proportions.md](../../ovm-head-face/references/cranium-and-proportions.md)), rather than rigidly coupling style, face type, and proportions:
1. **Facial type and species archetype**: human anime face (including human face + animal ears), short-muzzled feline/Japanese anthro face, long-muzzled anthro face with independent mandible, realistic human/creature skull, mechanical/nonhuman faceplate, etc.
2. **Target 3D art style and material grammar**: determines lighting response, outlines, the granularity of fur/hair groups, and distinctions between surface finishes.
3. **Head-to-body ratio, build, and stance**: determines perceived age, cuteness, shoulder-to-head ratio, limb thickness, and plantigrade or digitigrade articulation.

> Measurement reminder: always measure `1H` from **crown to chin, excluding upright ears, hair buns, and tall hats**. Treat upright ears and head ornaments separately as silhouette height.

---

## II. Open Spectrum of 3D Art Styles

The following 13 common 3D archetypes across three groups are **concrete reference guardrails for prompt writing and turnaround review**. They are illustrative anchors that may be freely combined, not an exhaustive menu:

### A. Anime NPR & Hybrid (4 Reference Types)

| Style and common references | Face and lighting grammar | Clothing/hair and material presentation | Engineering turnaround priorities |
| :--- | :--- | :--- | :--- |
| **Luminous bright-color cel shading / anime fantasy games**<br>(e.g., Genshin Impact / classic anime-style games) | Clean hard-edged SDF/two-step cel shadows, high-value saturated colors, thin colored outlines, hair-ring highlights | Fabrics and metals primarily distinguished by hand-painted local-color gradients and simple silhouettes, low-frequency PBR response, crisp ribbons/accessories without noise | Preserve bright flat local colors and clear color-block boundaries; simplify fine wrinkles and surface weathering |
| **Anime face + realistic techwear/industrial PBR hybrid**<br>(e.g., Arknights: Endfield) | Soft luminous anime facial planes and restrained thin outlines; cool cinematic ambient lighting | Clothing/equipment use **high-detail PBR material differentiation**: matte ripstop fabric, brushed/weathered anodized metal, translucent fabric and patent leather, clear webbing hardware and seam construction | **Clearly distinguish surface materials from hardware construction lines** (matte cloth versus metal versus transparent layers), while keeping the face clean |
| **VRChat / BOOTH soft cel shading and MatCap**<br>(e.g., common Japanese models in the `lilToon` ecosystem) | Multi-step soft-edged toon ramp + view-dependent MatCap/anisotropic hair highlights + rim lighting (adaptable to arbitrary world lighting) | Broad sculptural hair masses, smooth soft skin/fabric transitions, highly modular toggleable outerwear layers | Clearly illustrate front/side/back hair layering and the inner layer/base-body boundaries after removing outerwear |
| **Strong outlines / hand-painted illustrative NPR**<br>(e.g., Guilty Gear Strive / Granblue Fantasy: Relink) | Strongly flattened 2D shadow blocks, bold outer contours + selected internal ink lines, or variable-width dynamic outlines + watercolor/hatching shadows | Exaggerated volumes (thick cuffs, heavy belts, striking weapon silhouettes); some folds expressed through texture ink rather than geometry | **Distinguish real 3D silhouettes/bevels from internal ink lines/hatching reserved for textures**, preventing downstream artists from carving every drawn hatch into a groove |

### B. Furry / Anthro (6 Reference Types)

| Style and common references | Craniofacial, eye, and muzzle traits | Fur and surface grammar | Build and foot traits | Engineering turnaround priorities |
| :--- | :--- | :--- | :--- | :--- |
| **Disney / Pixar stylized realism**<br>(e.g., Zootopia) | Large expressive forward-facing eyes with **full three-dimensional muzzles**; smooth orbital transitions, muzzle does not obscure far eye in 3/4 view; clear lip and tooth anatomy | Fine fur with overall volume and continuous soft silhouettes (few spiky anime tufts); clothing naturally accommodates fur thickness | Credible mammalian skeleton fused with humanoid stance; distinct species-specific builds; concrete paw pads and claws | Profile must show real muzzle-dorsum curvature, cheek wrapping, and mandibular taper; flat light reveals anatomical volume |
| **Flat graphic animated-film 3D**<br>(e.g., The Bad Guys) | Sharp angular graphic eyes; **distinctly faceted wedge-shaped muzzle** and exaggerated brow ridge | Fur reduced to crisp geometric planes and brushstroke feel; sharp clean silhouette transitions | Strong geometric silhouette language (inverted-triangle torso, elongated or boxy volumes) | Emphasize major plane breaks and silhouette angles across front/side/back rather than rounding everything into spheres |
| **Japanese VRChat Kemono cute anthro**<br>(e.g., common Japanese anthro models on BOOTH) | Very large glossy anime eyes (**~35–45%** of face height, low-set); **substantially shortened, blunt, longitudinally compressed muzzle**, small nose, soft rounded cheeks | **Massed hair/fur clumps** (large cheek tufts, bangs, ear fur, fluffy tail masses); clean flat or soft cel shading, clear color-block markings | Commonly **4–5 heads tall** (4–4.5H soft youthful boy/girl feel, ~5H lively balance); soft body with minimal muscle lines; plantigrade or soft-digitigrade | **Profile is critical**: strictly restrain muzzle length (avoid Western long-muzzle drift), preserve rounded rear cranial depth, and remove strong shadows while retaining clean marking boundaries |
| **Western Toony anthro**<br>(e.g., Rexouium / Nardoragon / Novabeast) | **Clearly projecting three-dimensional long muzzle**, defined nose bridge, lip surfaces, and independent mandible (supporting jaw-bone/viseme rigging); slightly deeper sockets and sculpted brows; large flexible animal ears | Crisp stylized clumps on cheeks, chest, elbows, hocks, and large tails; supports soft-cartoon or stylized PBR | Wide range from 5.5–6.5H slender/agile to 4.5–5.5H soft/full; often **distinct digitigrade feet** | Profile must accurately show digitigrade landmarks (hip → forward knee → high backward hock → metatarsals → ground-contact paw pad), avoiding a broken zigzag leg; identify tail-root thickness |
| **Chibi anthro / cute mascot**<br>(2–3.5H, e.g., Animal Crossing / dolls / SD anthro designs) | Giant spherical/ovoid head (35–50% of height), dot nose with almost no muzzle projection, huge low-set eyes, oversized ears carrying species recognition | Minimal plush/clay volumes retaining only 1–2 signature tufts | Short round limbs, minimal waist segmentation, dumpling palms/four soft digits, oversized round feet for balance | Keep a full rounded skull in front and side (avoid pancake profiles); provide sufficient chin-to-shoulder clearance for head turns |
| **Semi-realistic / realistic anthro PBR**<br>(e.g., Beastars or realistic PBR anthro creatures) | Faithful species skull (long carnivore jaws and canines versus slender tapering herbivore forms); realistic brows, zygomatic bones, nasal cartilage, and lip thickness | Velvety short-fur planes with local clumps, or realistic muscles/fascia + layered PBR fur cards | 6.5–7.5H realistic skeleton fused with animal posture (heavy shoulders/slight hunch or elongated form) | Strictly neutral expressionless face, accurate profile skull and jaw hinge position, completely shadowless flat lighting |

### C. General Realistic / Stylized PBR / Chibi Humanoids (3 Cross-Genre Reference Types)

| Style and common references | Core visual and structural traits | Engineering turnaround priorities |
| :--- | :--- | :--- |
| **Stylized PBR**<br>(e.g., Overwatch / Arcane / Fortnite / Pixar humanoids) | Real three-dimensional eye sockets, nasal wings, lip surfaces + strong geometric shape language; distinct matte cloth, skin SSS, metallic paint finishes; reduced realistic micro-noise; broad readable hair masses | Clearly communicate major plane breaks, silhouette bevels, and material partitions; do not flatten into anime illustration |
| **Chibi / Nendoroid / SD deformation**<br>(2–3.5H, e.g., Nendoroid) | Giant ovoid head (40–45% of height), eyes in lower half of face, small dot nose and compact mouth; thick solid hair masses; clothing condensed to broad color-block shells | Profile must show contrast between huge cranial depth/hair volume and thin torso; **A-pose arms spread clearly to prevent short arms hitting the head** |
| **Realistic / next-generation PBR**<br>(AAA games / MetaHuman) | Complete skeletal and muscular landmarks (brow ridge, zygomatic arch, nasal cartilage, philtrum, sternocleidomastoid, clavicle, pelvis); absolutely neutral relaxed face and slightly separated fingers | **100% distortion-free orthographic views, mid-gray background, cross-polarization-like shadowless light + separate head front/side/3/4 close-ups** |

---

## III. Quantitative Head-to-Body and Build Gradients

These bands can be combined with any style.

| Band | Head-to-body ratio (crown–chin) | Shoulder width (unclothed) | Neck and torso | Limbs, hands, and feet | Common targets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Chibi / three-head proportions** | **2.0 – 3.5H** | Narrow (~0.8–1.2H, sloping shoulders) | Very short neck; explicitly allow head-turn clearance; low crotch (~30–40%) | Short thick slightly tapered tubes, simplified round palms/mittens, large round feet | Nendoroids, SD dolls, cute chibi anthro models |
| **Cute / youthful / five-head proportions** | **4.0 – 5.5H** | Compact (~1.1–1.5H, rounded shoulder line) | Short graceful neck; gentle chest–waist–hip transitions; crotch ~42–46% | Smooth soft lines, **4–5 rounded digits**; plantigrade or soft-digitigrade | VRChat Kemono (4–5H), cute youthful girls/boys |
| **Standard anime game / adolescent** | **6.0 – 6.5H** | Female ~1.25–1.5H / male ~1.6–2.0H | Slender neck, defined waist/hips or inverted triangle; elongated legs (crotch ~48–50%) | Restrained joint planes, slender hands (**fingertips reach approximately mid-thigh**) | Genshin/JRPG, common adult female/youth models on BOOTH, slender anthros |
| **Standard adult male/female / realism** | **7.0 – 8.0+H** | Female ~1.75–2.0H / male ~2.0–2.5H+ | Complete anatomical intervals (jaw–chest–navel–crotch each ~1H), crotch ~50% | Clear muscle groups, elbow/knee/ankle landmarks and real hand/foot sizes (foot length ≈ 1H) | Adult men/women, realistic PBR, tall carnivorous anthros, heroic builds |

**Independent build modifiers** (orthogonal to head-to-body ratio): slender/elongated, soft/rounded (pear-shaped), athletic inverted triangle, heavy/stocky; plus plantigrade versus digitigrade feet.

---

## IV. Cross-Style and Cross-Proportion Translation Principles

Typical scenario: standard-proportion illustration → cute VRChat five-head/three-head character. When a user-provided illustration differs in proportions or style from the target 3D model, engineering references must perform a **controlled translation**. Explicitly separate immutable anchors and mandatory adjustments in `design/spec.md`:

### 1. Absolutely Locked Identity DNA (Never Lost Across Proportions)
- **60-30-10 palette hierarchy and marking map**: retain primary/secondary/accent color ratios, facial markings, ear-tip gradients, tail rings, and iris color/highlight placement in corresponding anatomical regions.
- **2–3 distinctive silhouette traits (enlarge rather than erase)**: ear shape/notches, signature bangs parting or ahoge, tail arc/fluffiness, recognizable hats/collars/glasses/accessories. When compressing height, **moderately enlarge these signature contours** relative to the body to retain recognition at a distance.
- **Eye expression**: when scaling eye size, retain original upper-lid inclination (downturned/upturned eyes), lash direction, pupil shape, and expression tone.
- **Core outfit category and visual focus**: preserve instantly recognizable clothing construction (e.g., oversized hoodie + shorts, asymmetric cape + tie), without insisting on retaining every microscopic stitch.

### 2. Deliberate Geometric Translation (Standard 6.5–8H → Cute 4–5H / Chibi 2.5–3.5H)
- **Nonuniform vertical compression**: never crudely flatten the whole image. Enlarge the head in **width and front-to-back depth** together (keep a full spherical/ovoid cranial shell in profile). Compress legs most and shorten torso moderately, while retaining clear **chin-to-shoulder clearance** for 3D head turning.
- **Face and muzzle remapping**: lower eye line to mid-face or below, **enlarge eye height to ~35–45% of face height**. Compress and shorten long/realistic muzzles into rounded short muzzles (preserve species identity through nose shape, ears, and markings rather than forcing muzzle length); soften sharp mandibular bones into continuous rounded cheeks.
- **Hair and clothing denoising budget**: merge dozens of fine hair strands into 3–6 substantial readable masses. Remove tiny buttons, fine dark motifs, and ultra-thin layered straps that become polygon noise at 3–5 heads tall. **Proportionally thicken and enlarge** the remaining collars, cuffs, bows, and pockets.
- **Nonlinear accessory scaling**: head-adjacent accessories (glasses, clips, hats, collars) enlarge with **head scale**, not shrink with height. Check whether short A-pose arms collide with the large head or wide sleeves.
- **Limb and foot simplification**: soften muscle lines, moderately thicken wrists/ankles for cuteness and easier weight painting; 4–5H Kemono often soften sharp digitigrade legs to soft-digitigrade (or convert to plantigrade for footwear); 2.5–3.5H chibi can merge five fingers into rounded dumpling palms/mittens.

### 3. Reverse Translation (Chibi / Cute → Standard / Stylized Realistic 6.5–8H)
- Raise eye line and reduce eye proportions; restore real three-dimensional socket depth and nose bridge/muzzle depth in profile. Restore clavicles, chest-to-waist taper, pelvis width, and elbow/knee/ankle landmarks. Expand flat color-block clothing into layered garments with physical thickness, credible dressing seams, and plausible 360° attachment.
