# Hybrid Blockout-First Workflow: Decoupled References, SVG Blueprints, and 3D-Guided Paint-Over

**Contents**: [I. When to Use Hybrid Blockout-First](#i-when-to-use-hybrid-blockout-first) · [II. Decoupling Multiple Reference Roles](#ii-decoupling-multiple-reference-roles) · [III. SVG Orthographic Silhouettes and Hard-Edged Marking Blueprints](#iii-svg-orthographic-silhouettes-and-hard-edged-marking-blueprints) · [IV. 3D Blockout First and Orthographic Paint-Over Feedback Loop](#iv-3d-blockout-first-and-orthographic-paint-over-feedback-loop) · [V. Cross-Genre Reuse and Stop-Loss Boundaries](#v-cross-genre-reuse-and-stop-loss-boundaries)

---

## I. When to Use Hybrid Blockout-First

2D image generation is not the only preparatory route to a 3D model. In any of the following situations, recommend this workflow first (or switch to it when repeated 2D generations stop yielding worthwhile improvements):

- The original illustration uses **strong perspective, an extreme wide-angle lens, a highly dynamic pose, or substantial occlusion**, making it difficult for a 2D model to rectify it into strict orthographic views.
- The subject is an **anthropomorphic creature, non-mammalian nonhuman character, multi-limbed creature, winged or large-tailed character, complex mecha-girl, or precision asymmetric weapon**; 2D generation readily drifts in muzzle length, leg articulation, left/right orientation, or perspective thickness.
- The user wants **cross-proportion or cross-style translation**, or already has **multiple references with distinct roles** (body shape, facial shape, clothing/equipment).
- A 2D turnaround still drifts or becomes blurrier after **2 consecutive rounds**; further rerolls have very low marginal returns.
- The target is **3D printing, figurines, or multiple interchangeable outfits**, requiring physical volume, center of gravity, and a shared base body to be locked before producing consistent illustrations.

---

## II. Decoupling Multiple Reference Roles

Do not force 4–5 conflicting requirements into one image or generation request. Instead, separate references by responsibility:

1. **Write a reference role map in `design/spec.md`**: for example, `Ref A` governs overall head-to-body ratio and leg shape, `Ref B` governs facial planes and expression, `Ref C` governs the 60-30-10 fur palette and marking map, and `Ref D` governs outer armor or weapon construction.
2. **Group references by role in the freeform area of `ovm-board`**: the main rail (`rail: true`) contains only primary-view assets evolving through successive stages. Place local references in the freeform area, using **virtual board-only zones (`zones`)** as needed for body posture/proportions, head/face surface feel, and clothing/weapon construction. Draw group-level links from the zone heading `🔗` to the corresponding anatomical regions of the main image.
3. **Consume references in stages in Blender**: focus only on body posture/proportions during initial shaping, facial shape during head modeling, and markings/materials during texturing and refinement. Prevent secondary details from disrupting the primary forms early on.

---

## III. SVG Orthographic Silhouettes and Hard-Edged Marking Blueprints

For agents with strong vector drawing capabilities, **SVG is a cost-effective intermediate bridge between 2D design and 3D blockout** (optional, not mandatory):

1. **High-leverage applications**:
   - **Hard-edged markings and color partitions**: during clay modeling and topology work for stylized, anime, and anthro characters, markings are fundamentally well-defined hard-edged color blocks (soft-edged fur is determined later in rendering). Drawing front/side markings, ear-tip gradient boundaries, and symmetric/asymmetric garment color panels directly in SVG is far more stable than repeated generation rerolls.
   - **Front/side silhouette envelopes and hard-surface cross-sections**: vector paths can supply exact `(X, Z)` and `(Y, Z)` coordinates for weapon contours and sections, mecha armor panel seams, sole patterns, bags, guard thickness, and **garment patterns**, directly guiding Blender blockout and cross-section loop placement.
2. **Standard procedure and verification boundaries**:
   - Save transparent-background orthographic SVGs in `design/`, with horizontal proportion landmarks such as the `0H` ground line, knee, crotch, waist, shoulder, chin, eye line, and crown.
   - Overlay the SVG on the reference or compare layers in `ovm-board` to verify alignment. **Avoid purely mathematical drawing without visual checks, which can introduce stiff puppet-like proportions into 3D.**

---

## IV. 3D Blockout First and Orthographic Paint-Over Feedback Loop

When 2D generation cannot lock three-dimensional consistency, **delegate proportions and orthographic consistency to the Blender 3D engine, and markings, expression, and surface details to the image model**, exploiting the strengths of each:

### Step 1 · Freeze the Lightweight Spec and Build `*_Blockout_Ref` Directly in Blender
- After freezing `design/spec.md` (and optional SVG blueprints), use `ovm-core` to build a low-poly blockout in the foreground Blender session. Organic characters may use volumetric primitives or low-density quad cages; mecha-girls and weapons may use beveled boxes and cylindrical internal structures; printable parts can begin with rough volumetric sculpting.
- Apply approximate local color blocks sampled from the original artwork to major parts early, so the 60-30-10 rhythm is easy to judge visually.

### Step 2 · 360° Form Review and a 2-Minute Early Motion Test
- Inspect the plain gray silhouette, three-quarter appeal, and appearance at the intended focal length in the foreground. For prints, figurines, and weapons, check **50–85mm perspective**; for anime portraits, use **85–150mm**; for sculptural comparisons, use **200–300mm**.
- Spend 2 minutes posing the blockout's digitigrade feet, large tails, wings, heavy armor, and oversized weapon attachments to eliminate proportion dead ends early. Capture front/side/back and three-quarter views for `ovm-board` approval as needed.

### Step 3 · Export Orthographic Clay Renders with Locked Proportions
- Maintain the same orthographic camera scale and `Z=0` horizontal ground line (optionally use `ovm-review-aesthetic`'s `scripts/view_studio.py` for offscreen capture). Export clean front, 90° side, and 180° rear clay views (plus top/front/rear views for weapons) as `design/blockout_ortho.png` or a composite triptych:
  - Use a light-gray matte clay model or flat local colors, with optional very subtle cavity shading or contour cues for volume. **Disable glaring highlights and cluttered strong cast shadows.**
  - Ensure limb spacing, tail/wing roots, and asymmetric parts align strictly across the views.

### Step 4 · Feed `ovm-imgen` (or Other Available Image Tools) for High-Consistency Paint-Over Refinement
- Assign the two images strictly separate responsibilities (see the multi-image editing guidelines in `ovm-imgen`):
  - **`Image 1` (3D orthographic clay sheet)**: **lock geometric silhouettes, head-to-body proportions, limb positions, orthographic camera alignment, and ground line 100%**.
  - **`Image 2` (original illustration/design anchor)**: **provide only identity traits, facial expression, fur colors and markings, garment textures, hard-surface details, and material feel; explicitly ignore its original perspective, dynamic pose, and background**.
- Example core prompt lock clause:
  > `"Paint over the 3D orthographic clay turnaround in Image 1 using the exact character identity, facial expression feel, 60-30-10 palette, markings, hair flow, and costume/surface details from Image 2. Strictly preserve Image 1's exact front/side/back silhouettes, head-to-body ratio, limb positions, horizontal alignment, and flat ground line. Ignore Image 2's dynamic pose and perspective. Flat shadowless diffuse studio lighting on solid neutral light-gray background. No extra text or watermarks."`
- Append the paint-over result to the right of the board's main rail using `board.py patch` for acceptance review.

---

## V. Cross-Genre Reuse and Stop-Loss Boundaries

- **Multi-Outfit**: repeatedly reuse the same locked base-body orthographic clay render as `Image 1`, branching different outfits in one hop. This eliminates drift in height, shoulder width, waistline, and heel height between outfits.
- **Weapon / Mecha-Girl Skin Exploration (Skinning)**: first lock a credible functional weapon or outer armor blockout using Blender or parametric CAD. Then repeatedly paint over the same orthographic clay render to explore cold-steel tactical, rounded designer-toy, or Baroque/dessert-relief skins, retaining a functional silhouette recognizable in 0.1 seconds.
- **Source-priority stop-loss rule**: paint-over supplies a high-consistency appearance blueprint for detailed modeling, texturing, and sculpting. **Never let small 2D perspective deviations in a paint-over overturn 3D blockout proportions already verified at 360° and 50–85mm.** If the primary form needs changing, revise the 3D blockout first and re-render the base image.
