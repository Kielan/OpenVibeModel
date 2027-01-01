# Specification Template, Multi-Genre Engineering-View Prompt Blueprints, and Tiered Acceptance

**Contents**: [I. Lightweight Specification Template](#i-lightweight-specification-template) · [II. Cold-Start Convergence, Color Verification, and Three Open Workflows](#ii-cold-start-convergence-color-verification-and-three-open-workflows) · [III. Five 3D Engineering-View Prompt Blueprints](#iii-five-3d-engineering-view-prompt-blueprints) · [IV. L1 / L2 Tiered Acceptance and Early Stop-Loss Discipline](#iv-l1--l2-tiered-acceptance-and-early-stop-loss-discipline)

---

## I. Lightweight Specification Template

Write to `design/spec.md` (optionally attach it as a `filePath` note card in the freeform area of `board/workspace.json`). Fill only fields needed for the current asset. Express everything as **visually verifiable facts**, avoiding vague adjectives:

```markdown
# Reference & Modeling Spec · <Character / Mecha-Girl / Weapon or Asset Name>

## 1. Locked Identity
- Asset category and primary features: ... (character species/construction archetype, or functional chassis of mecha-girl/weapon/prop)
- Palette hierarchy (60-30-10 primary/secondary/accent, with board-verified HEX): ...
- Key markings/color boundaries (precise anatomical or structural zones and left/right): ...
- Key structural counts and orientations (bun/horn/ear placement, finger/toe count, paw pads/soles, or symmetric/asymmetric weapon controls): ...
- Special limbs and integrated interfaces (prosthesis start/end boundaries, wing/tail exit holes, glowing core shell walls, assembly mounts): ...
- Core expression/surface anchors (eye inclination, upper-lid cut-off, iris color, bevel width, matte/gloss material contrast): ...
- Core clothing layers or equipment priorities (only note details likely to be lost and areas requiring rationalized denoising; defer to original image for details): ...

## 2. Target 3D Feel, Style, Paradigm & Proportion
- Final use, delivery paradigm, and target rendering style: ... (e.g., VRChat real-time streaming NPR 3D-to-2D, anime-game cel shading, semi-realistic PBR, offline rendering, 3D printing, digital sewing patterns, corresponding to P1–P4 delivery paradigms; directly determines facial planes, layered hair, bevels, material contrast, polygon count, and interfaces)
- Head-to-body ratio/dimensions and build: ... (e.g., 5.0H soft-digitigrade; or weapon overall length/grip dimensions; target print height in mm)
- Cross-proportion/cross-style translation and denoising agreement (if unchanged, write "preserve original image"):
  - Immutable identity anchors: ...
  - Deliberate adjustments/simplification/rationalized denoising: ...

## 3. Resolved Gaps, Source of Truth & Reference Roles
- **Primary Source of Truth**: e.g., "Original illustration governs expression, markings, and details; orthographic references/clay blockout supplement proportions, thickness, and rear construction"
- [Confirmed] Rear view, rear collar/stripped inner layers, and exit interfaces (rear skull/ear backs/horn-ear separation/tail holes/wing roots/opposite weapon side): ...
- [Confirmed] Occluded layers and cross-sectional thickness (blade/receiver/armor inner frame/inner hem layers): ...
- [Confirmed] Profile depth, silhouette, stance/support center of gravity: ...
- [Confirmed] Symmetric/asymmetric parts (label by asset's own anatomical left/right): ...
- [Revisable inference] Items provisionally completed using plausible construction and adjustable during blockout: ...
- [Reference roles] (for multi-reference or hybrid workflows): which reference governs body shape/proportions, which face/surface feel, which markings/equipment

## 4. Route & Sheet Contract
- Selected route: L1 release as soon as sufficient for blockout / L2 complete finalized design (including layered sheets) / Hybrid Blockout-First
- Views and pose: orthographic, no perspective, A-pose (arms abducted 30–45°, both feet flat on the same horizontal ground line; weapons/props horizontally aligned)
- Lighting and denoising: flat light/soft diffuse light, no strong cast shadows or glare obscuring structural lines, neutral gray/light-gray background, no extra text or watermarks
- Left/right convention: all "left/right" refers to the character or equipment's own anatomical sides, not the image's sides
```

---

## II. Cold-Start Convergence, Color Verification, and Three Open Workflows

### 1. Cold-Start Convergence, Color Verification, and Anchor Preparation
1. **Cold-start convergence (vague ideas / scattered references)**:
   - In 1–2 conversational rounds, establish intended use, target rendering style, and broad character feel. If the description is vague, combine search, image recognition, or style vocabulary as appropriate to turn abstract terms into **2–3 concrete comparable directions** (optionally with minimal SVG silhouettes/marking sketches or generated concept anchors). Do not send open-ended questionnaires over repeated rounds.
   - Once a written agreement or 1–2 anchor images/sketches have been established, write them to `design/spec.md` and add them to the board as needed before proceeding.
2. **When color verification or multi-image comparison is needed, enable the single incremental board (`ovm-board`)**:
   - Write `board/workspace.json` (original image path + `(x, y)` color sampling pins + `"hex":"auto"` + 3–6 focused `checks`, with **`annotations` left empty**), and start `board.py serve` by default. **Do not manually edit template HTML, pay an image generator to draw color swatches, or feed screenshots of text-heavy color tables back into the image model**, to prevent layout contamination.
3. **Clean anchor cropping and restraint with image inputs**: if the original image includes a multi-panel sheet, text annotations, or swatch strips, crop a **single-subject, text-free anchor with long edge ≥1024px** into `design/`. Prefer one main anchor plus textual control per generation; use numbered multiple references only when responsibilities are explicitly separated.
4. **Compilation delegation and open tool compatibility**: fill the blueprints below with concrete visual facts, then compile and deliver using native parameters and saving constraints of the relevant `ovm-imgen` backend (GPT-Image-2.6 / Nano Banana 3), such as `size`, aspect ratio, keep clause, and reference role exclusions. If using other generation/vector tools or a local image pipeline, translate the same engineering-view standards and orthographic constraints into that environment.

### 2. Comparison of Three Open Workflows (Combine as Needed, Not a Fixed Pipeline)

| Route | Suitable scenarios | Release criteria and core strategy |
| :--- | :--- | :--- |
| **Route 1 · L1 release as soon as sufficient for blockout (recommended modeling default)** | One existing illustration, with the goal of producing a high-quality 3D model quickly | **Proceed to Blender as soon as head-to-body ratio, major front/side/back silhouettes, rear blind-spot logic, and left/right asymmetry ownership are sound.** For small errors already clarified in the original illustration (e.g., one extra finger in profile, a missing bag strap, misshapen buckle, slightly simplified marking), record "original illustration governs" in `design/spec.md` rather than wasting rounds rerolling. |
| **Route 2 · L2 complete finalized engineering turnaround** | User explicitly wants polished 2D engineering references for archiving, commercial layered sheets, or a clear illustration suitable for direct generation | Default to generating front/side/back in one step. If perspective remains, head-to-body ratio drifts substantially, or orientation repeatedly flips, fall back to a two-step method (orthographic front anchor first, turnaround second) or **generate each view separately**. Require full cross-view consistency of facial features, markings, digits, clothing, and equipment. |
| **Route 3 · Hybrid Blockout-First** | Repeated generation drift for anthros, unusual creatures, mecha-girls, precision weapons, or cross-style translation; only one strongly perspectival image; or external body/face references already available | Freely combine **decoupled reference roles + optional SVG blueprints + 3D blockout first → rendered paint-over feedback** (see `blockout-hybrid.md`). Build low-poly `*_Blockout_Ref` in Blender and confirm primary form and 3/4 appeal on the board; then feed locked-proportion front/side/back orthographic clay renders into the image model for high-consistency Paint-Over refinement. |

---

## III. Five 3D Engineering-View Prompt Blueprints

The following blueprints are modular English skeletons that may be freely adapted. Fill specific details using `design/spec.md` and visual evidence from the original image; never copy bracketed placeholders verbatim.

### 1. Character Turnaround · L1 / L2

```text
3D modeling orthographic character turnaround sheet with three aligned full-body views side by side:
(left) exact 0-degree front view, (center) exact 90-degree left-profile side view facing left,
(right) exact 180-degree back view.
Reference role: Image 1 provides character identity, facial expression feel, 60-30-10 color palette,
markings, hairstyle, and costume details; ignore Image 1's perspective angle, dynamic pose, and background.
Proportion & pose: [X.X]-head-tall proportion (crown excluding ears/horns to chin = 1H), neutral symmetric A-pose
(arms relaxed downward at ~35-40 degrees away from torso with clear underarm gap, palms facing inward,
fingers naturally separated and clearly countable, legs straight shoulder-width apart, feet flat on the same horizontal ground line).
Strict orthographic alignment: zero perspective distortion, zero foreshortening; crown, eye line, chin,
shoulders, waist, crotch, knees, and soles align across identical horizontal levels in all three views.
Identity & anatomy lock: [species/face planes/muzzle depth], [ear/horn placement], [marking map by anatomical left/right],
[exact finger/toe count], [asymmetric details locked to anatomical Left vs Right across front/side/back].
Back & blind-spot resolution: [back hair structure, collar wrap, tail/wing exit port, rear straps].
Rendering: [target surface feel — e.g., crisp flat anime colors with clean linework / soft stylized matte shading with subtle material contrast],
flat even shadowless studio diffuse lighting, solid neutral light-gray background (#E6E6E6).
No dramatic cast shadows, no perspective camera, no text labels, no color swatches, no watermarks.
```

### 2. Inner Layer / Back-Collar / Multi-Outfit

```text
Orthographic reference continuation sheet strictly matching the locked master body in Image 1.
Preserve Image 1's exact head-to-body ratio, facial features, body silhouette, A-pose geometry,
horizontal landmark alignment, and flat ground line.
Mode A (Stripped inner layer & hair-lifted back view):
Show aligned front, 90-degree side, and 180-degree back views with ONLY the outer [coat/cape/jacket] removed
to reveal the fitted inner [shirt/bodysuit/harness/straps], seam lines, and waist/tail-port attachment clearly.
Include one clean upper-back inset view on the far right with the long back hair lifted/removed to expose
the rear collar construction, shoulder strap closure, and [wing/horn/ear root] attachment.
Mode B (Multi-outfit variant, use instead of Mode A when swapping outfits):
Replace ONLY the outfit with [Outfit B description from Image 2 / spec], keeping head, face, hair, body build,
pose, heel-to-ground alignment, and neutral lighting identical to Image 1.
Flat shadowless diffuse lighting on solid neutral light-gray background. No extra text or watermarks.
```

### 3. Mecha-Girl / Cybernetic Orthographic Sheet

```text
Orthographic 3D production turnaround sheet of the mecha-girl / cybernetic character from Image 1:
aligned exact front, 90-degree side, and 180-degree back views in neutral A-pose on a flat horizontal ground line.
Zone separation: preserve the clean, low-noise stylized face and hair feel of Image 1;
render armor and cybernetic limbs with crisp structural clarity—distinct curved outer armor plates
separated by clean anatomical panel seams (following clavicle, deltoid, waist, thigh, and knee lines)
over recessed dark matte mechanical inner-frame joints (drum hinges, ball joints, pistons, clearance notches).
Surface & rationalization: rationalize any vague or tangled concept lines into clean, believable functional parts
with clear physical thickness, explicit bio-mech transition rings, and clean matte-vs-gloss contrast without
harsh specular glare hiding seam geometry.
Flat even studio diffuse lighting, zero perspective distortion, solid neutral mid-light gray background (#DEDEDE).
No extra text, no HUD clutter, no watermarks.
```

### 4. Weapon / Prop Orthographic Multi-View

```text
Orthographic 3D modeling engineering turnaround sheet of the [weapon / prop] from Image 1,
arranged cleanly on a solid neutral light-gray background (#E4E4E4) with strict orthographic alignment and zero perspective:
- Top row: exact Left-side profile and exact Right-side profile (explicitly showing asymmetric controls:
  [ejection port, charging handle, safety switch, straps/charms on their exact sides]).
- Bottom row: exact Top view (showing true receiver/blade width), exact Front muzzle/tip view,
  exact Rear stock/pommel view, and one clean cross-section thickness inset of the [blade/barrel/grip].
Design discipline: keep the functional silhouette immediately recognizable; rationalize any noisy lines into
named mechanical or decorative components; preserve the intended bevel-width material feel
([razor-tight machined steel bevels / clean molded toy wide rounded bevels / ornate sculpted crest filigree mounted as distinct pieces]).
Keep grip thickness realistic for [human hand / furry paw] clearance.
Flat even shadowless diffuse lighting, crisp edges, no dramatic reflections, no text callouts or watermarks.
```

### 5. 3D Print / Figurine / Designer Toy / Fursuit Sheet

```text
3D-printable production reference sheet based on Image 1, arranged on a solid neutral gray background (#E2E2E2):
- Left 3 panels: strictly aligned orthographic front, 90-degree side, and 180-degree back views on a flat ground line.
- Far-right panel: one natural 3/4 view rendered as if seen through a 50-85mm camera lens to verify real-world
  physical volume and silhouette appeal (catching proportion defects hidden by flat orthographic projection).
Printability & physical craft: translate all hair clumps, ribbons, ears, claws, and garment hems into solid,
physically thick, printable volumes with zero paper-thin sheets or floating detached wisps;
show clear physical standing balance (grounded feet / solid tail or base contact) and clean color-block
parting boundaries suitable for multi-part assembly or multi-color printing.
Preserve the intended tactile bevel and matte/gloss finish cues without harsh cast shadows. No text or watermarks.
```

---

## IV. L1 / L2 Tiered Acceptance and Early Stop-Loss Discipline

During self-review, cross-check **the original image (region by region) + conversation context + `design/spec.md`** together:

### 1. Mandatory L1 Baseline (Proceed to Blender Blockout Once Passed)
- **Horizontal cross-view alignment**: crown (excluding upright ears/tall hats), eye line, chin, shoulder, waist, crotch, knee, and sole (or weapon barrel axis/grip base) are approximately level, with no severe perspective skew.
- **Anatomical left/right closure**: unilateral pauldrons, crossbody straps, cross-collars, ejection ports, prostheses, and ear ornaments are fully consistent with the **asset's own left/right** across front/side/back, without accidental mirroring.
- **Modelable rear and blind spots**: rear skull, rear collar, tail hole/wing root, occluded inner layers, and key sections have clear 3D volume solutions; no crushed black shadows obscure key seams.

### 2. L2 Follow-Up Checks (Strict Only for Finalized Turnarounds or Paint-Over; L1 May Record in `spec.md` and Skip Redrawing)
- **Identity and markings**: expression, personality, 60-30-10 palette hierarchy, and marking/gradient boundaries remain faithful to the original.
- **Clothing and assembly details**: collar, sleeve shape, waist-pack hardware, skirt/gauze layering, footwear, webbing across the back, armor seams, and weapon mounts are complete and mutually consistent.
- **Common serious defects**: check each view for finger/toe counts, palm/back-of-hand orientation in front/rear views, transition rings of special limbs/grafted equipment, and meaningless smeared AI lines on hard surfaces.

### 3. Confirmation Pauses, Incremental Board, and Two-Round Stop-Loss
- **Pause at every version + incremental patch**: use `board.py patch board/workspace.json work/patch.json --project-dir .` to append the new image to the right side of the `Z=0` main rail. Record 3–6 key findings in `checks` with `anchor` (**never prefill `annotations`**). Confirm `serve` is running and provide a local link in the conversation (without `--open`) for feedback.
- **Restate before redrawing**: after receiving board feedback (`board/feedback.md` / `feedback.json` / `sketch_*.png`) or conversational feedback, briefly restate the change list and obtain confirmation before drawing.
- **Target local fixes and cut losses early for major errors**: under L1, record minor details already clear in the original image in `design/spec.md` and proceed. Under L2, when primary forms are correct, perform single-point local edits from the Master. **If 2D generation still exhibits structural drift or increasingly blurred details after 2 consecutive rounds, immediately recommend switching to Blockout-First (lock form in 3D, then feed back into Paint-Over).**
