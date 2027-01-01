# Visual Translation Vocabulary, Cross-Proportion Craft, and Commercial Layered Reference Standards

**Contents**: [I. Three Open Axes and Their Intersections](#i-three-open-axes-and-their-intersections) · [II. Continuous Head-to-Body and Build Gradients](#ii-continuous-head-to-body-and-build-gradients) · [III. Cross-Proportion and Cross-Style Translation Craft](#iii-cross-proportion-and-cross-style-translation-craft) · [IV. Commercial Four-Sheet Layered Designs and Specialized Sheet Standards](#iv-commercial-four-sheet-layered-designs-and-specialized-sheet-standards)

> **Non-Closure calibration principle**: This reference aligns with the `ovm-core` visual vocabulary (`visual-lexicon.md`). **Visual expression and natural language exhibit semantic sliding, rather than rigid one-to-one code labels or a closed style menu.** For guardrails mapping 13 concrete 3D archetypes to engineering turnarounds, also consult `style-and-proportion-lexicon.md`. When confirming a direction with the user, inspect the original image first and offer one best-fitting concrete description plus 1–2 high-value variants; never recite a list of genres. For any hybrid (e.g., luminous anime face × industrial techwear, minimalist fairy-tale upper body × precision mecha lower limbs, realistic firearm chassis × frosted Baroque ornamentation), combine the continuous dimensions and contrasting poles below.

---

## I. Three Open Axes and Their Intersections

Before writing `design/spec.md` or compiling an engineering-view prompt, separate three independent dimensions so form, surface feel, and proportions are not locked into a stereotyped template:

1. **Form and construction archetypes (continuous spectrum)**:
   - Head, face, and species: from flat graphic-symbol faces/masks, low-relief anime faces (plane definition, *men-date*), gently curved cheek apples, short rounded muzzles, long muzzles with clearly independent mandibles (domed, boxy, tapered wedge, broad blunt herbivore muzzle), rigid crests/angular reptilian skulls, to complete realistic skeletal landmarks and mechanical faceplates.
   - Limbs and volumes: from inflated rounded forms with suppressed skeletal landmarks, through softly curved forms and sharply cut Asaro sculptural planes, to complete muscle and tendon anatomy. Lower limbs may be plantigrade, soft-digitigrade, clearly digitigrade (hip → forward knee → elevated backward-bending hock → metatarsals → paw pads), unguligrade, quadrupedal, or non-bipedal drapery/serpent/fish tails.
2. **Surface feel, edges, and lighting grammar (evaluate the sensation produced by intersecting dimensions)**:
   - **The same bright flat local colors + minimal shading tiers**: pair with *thin colored outlines + low-relief planes* for a luminous light-illustration feel; with *no outlines + broad fleshy rounding + powdery matte finish* for designer-toy/vinyl appeal; with *high ceramic-glaze Clearcoat + localized translucency* for ceramic/candy figurines; with *bold black ink outlines + exaggerated silhouettes* for Western comics/street graphics.
   - **Bevel scale × roughness**: the same hard-surface construction reads as machined cold steel with *razor-narrow bevels (1–3% of thickness) + metallic reflections*, as mecha armor with *streamlined painted outer plates + compact dark internals*, or as injection-molded toy plastic with *broad rounded bevels (15–30% of thickness) + frosted matte finish*.
   - **Material contrast and zoned hybrids**: juxtaposing glossy lacquer, metal, ceramic glaze, or translucent jelly details against matte/velvety bases creates far more depth than uniform gloss. Engineering views must distinguish **construction requiring actual 3D seams/bevels** from **internal ink lines, hatching, or gloss reserved for textures/shaders**, so 2D hatching is not mistakenly modeled as grooves.
   - **Breaking up pure-black/pure-white subjects**: deep black subjects gain structure from warm colored rim lighting or small saturated emissive accents; pure white subjects gain volume from cool gray crevice AO and high-chroma accents. Keep local-color boundaries clear in the reference; never crush them into featureless black masses.
3. **Proportions and build (orthogonal to visual style)**:
   - Always measure `1H` from **crown to chin, excluding upright ears, horns, hair buns, and tall hats**. Upright ears, crests, and head ornaments contribute separately to silhouette height.

> **Quick method for turning vague user vocabulary into prompts**: image models drift readily when given broad labels such as anime, furry, or premium. Convert the user's intention into **visually verifiable physical/graphic cues** (numerical head-to-body ratio, muzzle projection, eye height relative to face height, matte cloth versus brushed metal versus ceramic glaze, bevel width, presence/absence of outlines, shadowless flat light). This is much more stable than stacking titles of reference works.

---

## II. Continuous Head-to-Body and Build Gradients

These four bands are **reference points on a continuous proportion scale**, freely combinable with any face type or material grammar; they are not exhaustive options:

| Reference gradient | Head-to-body ratio (crown–chin) | Shoulder width (unclothed) | Neck and torso | Limbs, hands, and feet | Common visual targets |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Large-headed cute / SD** | **2.0 – 3.5H** | Narrow (~0.8–1.2H, sloping shoulders) | Very short neck; explicitly preserve chin clearance for head turns; crotch ~30–40% | Short rounded tapered tubes, dumpling-like palms/four soft digits, large round feet anchoring balance | Nendoroids, cotton dolls, mascots, chibi creatures |
| **Compact youthful / lively** | **4.0 – 5.5H** | Compact (~1.1–1.5H, rounded shoulders) | Graceful neck and soft chest–waist–hip transitions; crotch ~42–46% | Smooth soft lines, **4–5 rounded digits**, slightly thicker wrists/ankles for weighting; plantigrade or soft-digitigrade | Cute anthro models (e.g., Kemono 4–5H), compact boys/girls, light doll proportions |
| **Elongated youth / standard character** | **6.0 – 6.5H** | Narrower ~1.25–1.5H / broader ~1.6–2.0H | Defined neck line, waist/hips or inverted triangle; crotch ~48–50% | Restrained joint planes, slender long hands (**fingertips reach approximately mid-thigh**); plantigrade or clear digitigrade | Mainstream interactive characters, elongated young adults/anthros |
| **Tall adult / realistic proportions** | **7.0 – 8.0+H** | Narrower ~1.75–2.0H / broader ~2.0–2.5H+ | Jaw–chest–navel–crotch intervals approximately 1H each; complete skeletal landmark spacing; crotch ~50% | Defined muscle groups, elbow/knee/ankle landmarks, realistic hand/foot sizes (foot length ≈ 1H) | Adult heroes, realistic/stylized PBR, tall carnivorous anthros |

**Orthogonal build modifiers** (independent of head-to-body ratio): slender and elongated ↔ soft and rounded (pear-shaped) ↔ athletic inverted triangle ↔ heavy and stocky. Large-headed, large-eared, or large-tailed characters often benefit from a **chunky foot anchor** (large padded paws or platform shoes) to stabilize their visual center of gravity at a distance.

---

## III. Cross-Proportion and Cross-Style Translation Craft

When the original illustration's proportions or style differ from the target 3D asset (e.g., a `7H` illustration converted to a `4.5H` real-time character or `2.5H` figurine, or minimalist 2D/pixel art converted to stylized PBR 3D), explicitly separate **locked elements** and **deliberate translation elements** in `design/spec.md`:

### 1. Absolutely Locked Identity DNA (Never Lost Across Proportions)
- **60-30-10 palette hierarchy and marking map**: main/secondary/accent color coverage, facial markings, ear-tip gradients, tail rings, iris colors, and highlight positions must remain in their corresponding anatomical zones.
- **2–3 distinctive silhouette traits (enlarge rather than erase)**: signature ear shape/notch, recognizable bangs parting or ahoge, tail arc and fluffiness, distinctive hat/collar/glasses/weapon silhouette. When compressing height, **moderately enlarge these signature traits relative to the body (approximately 1.2–1.6×)** to retain thumbnail recognition.
- **Expression and personality (decoupled from proportions)**: when enlarging or shrinking the eyes, preserve original upper-lid cut-off height, brow/eye tilt, downturned/upturned/half-lidded cool eyes (`ジト目`, jito-me), and lip-shape emotion. **Do not default to wide round eyes and a goofy smile whenever making a chibi.**
- **Core outfit category and visual focus**: preserve immediately recognizable outfit construction (e.g., oversized hoodie + shorts, asymmetric cape + tie); do not insist on transferring every microscopic stitch.

### 2. Forward Compression (Standard 6.5–8H → Compact 4–5H / SD 2.0–3.5H)
- **Nonuniform vertical compression**: never simply squash the entire image. Enlarge the head in **both width and front-to-back cranial depth** (retain a full spherical/ovoid rear skull in profile rather than a flattened pancake). Compress the lower limbs most, shorten the torso moderately, and explicitly preserve **chin-to-shoulder clearance for head rotation**.
- **Face and muzzle remapping**: lower the eye line to mid-face or below, and **enlarge eye height to ~35–45% of face height**. Shorten longer/realistic muzzles along their length and round their tips (maintain species recognition through nose shape, ear contour, and markings rather than forcing long muzzles). Soften sharp jaws into continuous rounded cheeks (an ultra-minimal 2–2.5H chibi can omit nose-bridge geometry entirely or use a tiny raised point).
- **Hair and clothing denoising budget**: merge dozens of fine strands into **3–6 substantial readable hair groups**. Remove tiny buckles, fine dark patterns, and ultra-thin layered straps that become polygon noise at compact proportions; **proportionally thicken and enlarge** remaining collars, cuffs, bows, and pockets.
- **Nonlinear accessory scaling by head size**: glasses, hair clips, hats, collars, and other head-adjacent accessories enlarge with **head scale**, not shrink with total height. Check whether shortened arms in A-pose collide with the large head, wide sleeves, or twin tails.
- **Limb and foot simplification**: soften harsh muscle lines, moderately thicken wrists and ankles to increase approachability and ease weight painting. A 4–5H anthro often softens sharp digitigrade limbs to soft-digitigrade (or converts to plantigrade according to footwear needs); a 2–3.5H chibi may simplify five fingers to rounded dumpling palms/mittens.

### 3. Reverse Expansion and Cross-Medium Translation (Preserve the Face × Add Dimension Below the Neck)
- **Chibi/minimal illustration → standard 6.5–8H**: raise the eye line and reduce eye proportions, restore three-dimensional eye-socket depth and nose bridge/muzzle dorsum depth in profile; restore clavicles, chest-to-waist taper, pelvis width, and elbow/knee/ankle landmarks; expand large flat clothing color blocks into layered garments with physical thickness, real dressing seams, and credible 360° attachments.
- **Flat 2D/pixel/strongly cartoon → modern 3D/PBR hybrid**: follow **preserve the head and face × add dimension below the neck**. Strictly preserve original facial symbols (never impose realistic pores, deep nasolabial folds, or blood vessels simply to look 3D). Concentrate 3D precision below the neck on fabric thickness, strap hardware, bevel highlights, and material roughness contrast, then bridge the whole body with unified lighting color temperature and transitional hair groups.

---

## IV. Commercial Four-Sheet Layered Designs and Specialized Sheet Standards

Do not force simple characters into a complete documentation package. **Select applicable sheets and local insets based on subject complexity**, prioritizing blind spots most likely to cause 3D rework:

### 1. Commercial Four-Sheet Layered Package for Complex Characters (Eliminate 80% of Layering and Clipping Rework)

| Sheet | Contents | Core 3D engineering value |
| :--- | :--- | :--- |
| **Sheet 1 · Hero Key Visual** | Strong dynamic perspective, overall lighting atmosphere, material contrast, and personality | Anchors the intended spirit and atmosphere of the finished asset, preventing a stiff puppet built solely from orthographic drawings |
| **Sheet 2 · Standard Front + Expression/Viseme Sheet** | Neutral symmetric A-pose + core geometric expressions and vowel mouth shapes + **shader/texture toggle variants** (extinguished highlights, bluish forehead shadows, blush, special pupil patterns, `> <` symbol eyes, asymmetric and flattened animal-ear/ahoge movement) | Distinguishes mesh deformation (~40%) from material/hidden-patch toggles (~60%), establishing a baseline for subsequent rigging and expression review |
| **Sheet 3 · Outer-Garment Orthographic Turnaround + Prop Breakdown** | Strictly horizontally aligned front/side/back + detached props (front/side/back), sole patterns, tail-tip gradients, **plain-gray Silhouette Check column**; optional 2H mini chibi in a corner to verify identity anchors | Locks silhouette recognition and sole/accessory mounts, preventing unsupported guesses about accessory backs |
| **Sheet 4 · Stripped Inner Layer + Hair-Lifted Rear Collar Breakdown** | **Complete inner-layer orthographic views with outer coat/cape removed** + inset views **lifting/removing rear hair and buns to reveal rear collars, straps wrapping the back, horn/ear spacing, and wing/tail exit holes** | Eliminates the most damaging layered-clothing blind spots: guessed torsos under outerwear, hair concealing rear collars/wing roots, clipping during arm elevation, and horn-ear intersections |

> **Multi-Outfit Sheet**: share one locked base-body silhouette and ground-line reference. Arrange the base inner layer → outfit A → outfit B horizontally at matching positions, eliminating drift in head-to-body ratio, shoulder width, waistline, and heel-to-ground height.

### 2. Specialized Sheets for Hard Surfaces, Mecha-Girls, Weapons, and 3D Printing

| Specialized subject | High-value supplementary views beyond front/side/back | Key pitfalls |
| :--- | :--- | :--- |
| **Mecha-girl / cybernetic body** | **Anatomical muscle-based panel seam annotations** (along clavicles, deltoid caps, rectus abdominis, iliotibial bands, and patellar rings) + **outer armor versus dark inner frame layering** + joint-flexion clearance-slot section diagram | Do not merge armor and internals into an unreadable whole. Identify which thin plates hug the body and which hinges or floating plates provide clearance |
| **Weapons and precision props** | **Both side views** (exposing asymmetric ejection ports, charging handles, safeties, etc.) + **top/front/rear thickness views** + **blade/receiver cross-section callout** + gripping-hand scale comparison | A single side cannot reveal width or asymmetry. Before generation, denoise by **semantic naming** (discard AI-generated smeared lines without a nameable function) |
| **3D printing / figurines / fursuits** | Orthographic turnaround + **50–85mm 3/4 perspective verification** + **color-separated parting seams, pegs, and support/load-bearing diagrams** (skull eye openings/jaw articulation, thick break-resistant hair groups, base center of gravity) | Cute orthographic views can easily produce unattractive prints. Verify volume under natural perspective early; reject paper-thin ribbons and floating stray strands |
