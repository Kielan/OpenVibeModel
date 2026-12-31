---
name: ovm-fabricate
description: Physical manufacturing preparation in Blender strictly for 3D printing (STL/3MF, fursuit headbases, bare multi-color FDM heads, SLA/FDM figures, toys, BJD) and 3D-to-2D sewing patterning (plushies, fursuits, EVA/headbase furring skins, cosplay garments). Use ONLY when the deliverable leaves the screen for physical 3D printing or fabric cutting/sewing; do not trigger for purely digital avatars, games, or renders.
---

# Physical 3D Printing and 3D-to-2D Digital Sewing Pattern Design (`ovm-fabricate`)

When a model moves from the screen into the real world as a wearable fursuit headbase, a desktop figurine or ball-jointed doll (BJD), or a cut-and-sewn plush toy or fursuit, the underlying engineering rules change fundamentally. This skill is activated only when the final deliverable explicitly involves **physical 3D printing (P3)** or **physical sewing patterns (P4)**. Its purpose is to safely translate attractive 3D designs into real-world objects that can be printed, assembled, worn, or sewn.

---

## I. Core Principles of Physical Manufacturing (The Philosophy)

### 1. Triangulated Reasoning
In physical manufacturing, always cross-check decisions against three real-world foundations:
1. **The user's target design and actual manufacturing conditions (the highest-level constraints)**: First establish the printer type (SLA / FDM / TPU / multi-color AMS), print bed dimensions, wearer's head circumference, 17 body measurements, or fabric elasticity, as applicable. Even the most attractive design is unusable if it cannot accommodate the wearer's head, fit on the print bed, or be turned right-side out after sewing.
2. **Quantitative physical specifications in this skill's `references/` (engineering safeguards)**: Wall thickness, overhangs, assembly tolerances, hollowing and drainage holes, and the `5%/8%` stretch thresholds for darts are derived from practical printing and sewing experience. Consult the relevant specialized reference before beginning. Never arbitrarily specify zero clearance or unwrap UVs by intuition alone.
3. **Error-free software does not guarantee an attractive or functional physical object (the physical result is the final authority)**: Successful slicing does not prove that the printed object will avoid excessive bulk, broken tips, fogging, or poorly fitting joints. A pattern that flattens successfully does not guarantee that stuffing will not double its bulk or that raising an arm will not tear the neckline.

### 2. Why a Model That Looks Cute in an Orthographic View Can Fail in Reality
- **The orthographic viewport illusion**: Prolonged modeling in orthographic views removes perspective foreshortening and can gradually inflate the cheeks or distort the depth of the muzzle and back of the head. The finished object may immediately look disproportionately bulky or expressionless in the hand, or alien-like in profile. **Before finalizing any P3 physical asset, perform a full 360° inspection using a `50–85 mm` perspective lens representative of human viewing** (delegate the final perspective realism review to `ovm-review-aesthetic`).
- **Newtonian mechanics and material physics cannot be bypassed**: Zero-thickness sheets, transparent alpha hair strands, floating hair tufts, and perfectly fitting parts with `0.00 mm` clearance do not exist in physical manufacturing. Resin shrinks slightly during curing; FDM printing has layer height and first-layer elephant's foot; moisture absorption can cause TPU to soften and lose performance; non-stretch long-pile fur cannot wrap around a sphere like a rubber membrane; and highly elastic fabric can expand radially by nearly `2×` after stuffing.

### 3. Exempt Animation Quad-Topology Requirements Where Appropriate and Apply Physical Manufacturing Rules
- **P3 physical 3D printing (exempt from animation quad-loop requirements, but subject to strict watertightness rules)**: Slicers require dense, watertight, manifold triangle meshes (`.stl` / `.3mf`) rather than deformation-oriented animation edge loops. Sculpting, SDF Grid, Voxel Remesh, Boolean operations, and `Solidify` can and should be used for final production. However, strictly enforce **millimeter units (`scale_length = 0.001`), zero open edges and zero residual internal dead faces, process-specific wall thicknesses, mistake-proof asymmetric joint tolerances, drainage holes, and a low center of gravity with ground contact at `Z = 0`**.
  - **The most easily confused reversal of volume requirements**: **P3a fur-covered headbases require subtraction (reduce and smooth the headbase, allowing `5–8 mm` for short-pile fur or `20–50 mm` for long-pile fur)**, whereas **P3b bare multi-color FDM animal heads require addition (no headbase reduction, substantial sculpted fur clumps, and a three-tier part-separation strategy to reduce AMS purge waste)**. These two approaches are exact opposites!
- **P4 3D-to-2D digital pattern design (convert markings to actual mesh edges and respect the dress-form paradox)**: First honestly assess whether the project falls within the ideal applications for digital patterning (headbase fur coverings, curved-leg animal paws, plush toys, or custom garments based on 17 body measurements). Avoid forcing full-body garment patterning without a scan when it would cost more than making a duct-tape dummy (DTD). Instead of pursuing animation topology poles, cut **all structural seams and color-marking boundaries into actual continuous mesh edges**. Use conformal flattening with strict thresholds of **`5%` warning / `8%` mandatory dart cuts**, and lock the scale calibration box, seam allowances, alignment notches, and fur-pile direction arrows.

### 4. Avoid Local Patches: Manufacturing Order Is Irreversible and Physical Prototypes Are Essential
- **Strictly follow irreversible manufacturing sequences**: For fur-covered headbases and figurines with hollow eye sockets, **complete Boolean cuts for the eye sockets, mouth opening, and ventilation holes while the model is still a closed solid; hollow the entire object only as the final step**. Hollowing prematurely and then performing Boolean cuts will cause self-intersections between the inner and outer walls and broken geometry. Before cutting holes, use Mask to protect the back of the head from accidental penetration.
- **Address root causes rather than symptoms**: If flattened patterns produce underarm bulges when the arms hang down, **never pull the sleeves outward merely to eliminate the bulges** (this will also stretch and distort the neckline). Return to a `35°–45°` A-Pose dress form and resolve the problem with diamond-shaped underarm or crotch gussets. Before cutting expensive fur, complete the full validation cycle: **digital audit → measure a paper mock-up against a `1:1` calibration box → prototype with inexpensive muslin or nonwoven fabric → revise before final cutting**.

---

## II. Four Groups of Physical Constraints to Establish Before Starting

Physical manufacturing must never rely on guessed parameters. Before beginning engineering preparation, briefly confirm the relevant conditions from the following four groups with the user:
1. **Production branch and surface treatment**: Is the deliverable a **P3a fur-covered headbase** (reduced, smoothed base), **P3b bare multi-color printed head** (no base reduction, thick forms and separate parts), **P3c figurine/designer toy/BJD** (reinforced thick forms and ball joints), or **P4 3D-to-2D sewing pattern**?
2. **Printing equipment and material constraints** (P3): SLA photopolymer resin / matte PLA / PETG / flexible TPU (`95A/72A`)? What is the maximum build area of the desktop printer (e.g., `220×220 mm` / `256×256 mm`)? Is a multi-color system used?
3. **Ergonomics and measured dimensions** (wearable and fitted parts): What is the wearer's head circumference (commonly `53.5–62 cm`), and do they wear glasses? Is an accurate LiDAR scan or a set of **17 body measurements** available for full-body pattern design?
4. **Fabric elasticity and sewing practices** (P4): Will the material be non-stretch long-pile fur, crystal-soft plush (minky), or fleece? Will the seams be hand-overcast (`~6 mm` seam allowance) or machine-sewn (`8–10 mm` seam allowance)?

---

## III. Five High-Risk Failures That Look Fine on Screen but Ruin Physical Production

1. **Finalizing in orthographic view, producing an overly bulky or distorted physical profile**: Failing to switch back to `50–85 mm` human-viewing perspective for inspection from all directions before export, or forgetting to lock the scene to millimeter units (`scale_length = 0.001`) and enable `Selection Only` (which can result in hidden Boolean cutters being exported into the STL).
2. **Zero-clearance circular joints, premature hollowing, or missing drainage holes**: Zero-clearance or circular alignment pegs can make assembly impossible or allow reversed assembly. Hollowing before cutting openings can create self-intersecting, fragmented faces. Hollow SLA parts without `≥ 2` drainage holes of `≥ 2–3 mm` can suffer suction-cup deformation, while residual liquid resin may later expand and crack the model.
3. **Indiscriminate whole-head multi-color AMS printing and excessive front weight on the nose**: Changing colors layer by layer throughout an entire head wastes `50%–70%` of material in purge towers and can cause color contamination. Heavy, multilayer sculpted fur at the front of the face, without counterweight space or headband mounting points at the rear, causes persistent forward tilting during wear.
4. **Forcing T-Pose flattening and using highly elastic four-way stretch fur**: Flattening a `90°` T-Pose causes underarm bulges when the arms hang naturally; pulling the sleeves outward also ruins the neckline. Four-way stretch backing fabric stuffed with polypropylene fiberfill can expand radially by nearly `2×`, completely obscuring curved-leg silhouettes.
5. **Rotating fur-pile direction to save fabric and skipping muslin prototypes**: Rotating pattern pieces by `90°/180°` to maximize fabric utilization produces conspicuous color differences under lighting because against-the-grain fur appears pale. Skipping the `3×3 cm` calibration-box measurement check and inexpensive test sewing before cutting costly long-pile fur risks wasting the entire material if the scale is wrong.

---

## IV. Quick Routing for Four Typical Physical Manufacturing Scenarios

| Typical task | Key workflow transitions | Critical precautions |
| :--- | :--- | :--- |
| **Convert an existing digital character / VRChat model into a physical figurine or BJD** | Eliminate single-sided garment sheets and alpha hair cards → give hair tips, ear tips, and garment hems solid thickness (`≥ 1.0–1.5 mm`) → separate parts along visual seams and add mistake-proof joints and tolerances → flatten the base at `Z = 0` while maintaining balance | Merge internal intersecting dead faces before hollowing; hollow SLA parts require `≥ 2` drainage holes of `≥ 2–3 mm` |
| **Create a wearable fur-covered fursuit headbase from scratch (P3a)** | Enlarge the interior according to head circumference and reduce the exterior to allow fur thickness → establish expression through surface guide lines on a clay model viewed from multiple angles → Boolean-cut eyes, mouth, and ventilation channels while solid → hollow last and create a separate hinged lower jaw | Never hollow before Boolean cutting; mask the back of the head before cutting openings; dry TPU for 12 hours and combine it with rigid hinges |
| **Bare multi-color FDM animal head / designer toy (P3b)** | Sculpt substantial stepped fur clumps without reducing the headbase → Tier 1: physically separate large color blocks and add joints or magnet recesses with `0.20–0.30 mm` clearance → Tier 2: recess medium-sized markings by `0.4–1.0 mm` | Avoid whole-head AMS printing that wastes 50–70% in purge towers; reserve rear space for counterweights or headband mounting points |
| **Digital sewing patterns for plush toys / headbase coverings / fursuits (P4)** | Assess the dress-form paradox first → create a millimeter-scale `35°–45°` A-Pose inner form and stuffed outer silhouette → convert markings to actual mesh edges, use conformal flattening, and cut darts where stretch exceeds `8%` → include the four required output elements and make a muslin prototype | Never rotate fur-pile direction by `90°/180°` during layout; avoid the 2× expansion of highly elastic four-way stretch fur after stuffing |

---

## V. Direct Reference Documents by Deliverable Branch (Two Specialized Guides)

| Target deliverable branch | Direct reference document | Core coverage and quantitative specifications |
| :--- | :--- | :--- |
| **P3 · Physical 3D printing (fur-covered headbases / bare multi-color FDM / figurines, designer toys, and BJD)** | [references/3d-print-shells-and-bjd.md](references/3d-print-shells-and-bjd.md) | `50–85 mm` perspective and millimeter-unit validation gates; comparison of P3a/P3b/P3c; cutting openings while solid before hollowing; eye sockets and anti-fog ventilation channels; articulated jaws; four TPU precautions and part separation for small print beds; three-tier part separation to reduce AMS purge waste; five mistake-proof joint rules for GSC/OB11; SLA/BJD/FDM tolerance tables; `check_print_mesh.py` |
| **P4 · 3D-to-2D digital sewing pattern design (plush toys / fursuits / headbase coverings / cosplay)** | [references/3d-to-2d-sewing-patterning.md](references/3d-to-2d-sewing-patterning.md) | Dress-form paradox and 17-measurement checklist; `35°–45°` A-Pose and underarm/crotch gussets; marking-driven topology; Conformal/SLIM `5%/8%` dart thresholds; prevention of `2×` expansion after stuffing; four required 2D output elements (calibration box, seam allowances, notches, and fixed fur-pile direction); Blender 5.x/Plushify/CLO3D workflows; iterative muslin prototyping; `check_pattern_mesh.py` |

---

## VI. Cross-Skill Collaboration and Specialized Audit Routing

| When you need… | Collaborating skill | Handoff requirements |
| :--- | :--- | :--- |
| Organic character head and facial design, full-body proportions, expression, aesthetic form, and clay blockout | `ovm-head-face` · `ovm-body-wardrobe` · `ovm-blockout-sculpt` | Establish the primary form according to aesthetic and sculptural principles first (surface-projected guide lines on a clay model can help calibrate expression), then transfer to this skill for physical engineering |
| Cyber helmets (Protogen), precision clasps, staged assembly, and `.step` parametric CAD | `ovm-hardsurface` | Collaborate when `0.1 mm`-level precision mechanical assembly or `build123d` parametric shells are required |
| **Final aesthetic review of proportions, volume, and concealed part seams in `50–85 mm` human-viewing perspective** | `ovm-review-aesthetic` | Mandatory inspection from all directions in human-viewing perspective before export for slicing, eliminating orthographic illusions and excessive printed bulk |
| **Quantitative audits of 3D-print watertightness, wall thickness, and overhangs, and digital-pattern stretch, self-overlap, and scale** | `ovm-review-tech` | Run `ovm-review-tech/scripts/check_print_mesh.py` and `ovm-review-tech/scripts/check_pattern_mesh.py` respectively; produce three-state JSON reports and report their results separately from physical prototype testing |

### Final Pre-Delivery Checklist
- **Before P3 print delivery**: Complete inspection from all directions in `50–85 mm` perspective → verify millimeter units with `scale_length = 0.001` → pass `check_print_mesh.py` → export `.stl` / `.3mf` with `Selection Only` enabled, and document recommended wall thickness, infill, and tolerance ranges.
- **Before P4 pattern delivery**: Convert all structural seams and marking boundaries into actual mesh edges → use `Average Island Scale` to standardize scale → confirm `check_pattern_mesh.py` (`5% / 8%`) reports no uncut regions exceeding the thresholds and no self-overlap → include the calibration box, seam allowances, alignment notches, mirror markings, and fixed fur-pile direction arrows, and advise making a paper mock-up or muslin prototype first.
