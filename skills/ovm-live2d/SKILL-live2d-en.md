---
name: ovm-live2d
description: Passive companion skill (never activated for routine Blender 3D tasks) covering Live2D, PSD part separation, SVG vector character illustration rigging, and Cubism and VTube Studio pipelines. Activate only when the user explicitly mentions Live2D, .cmo3/.moc3/.p2lrt/.model3.json/.vtube.json, PSD2Live, Cubism, VTube Studio, svg-live2d, or 2.5D rigging of layered 2D character illustrations. Never use for Blender 3D mesh modeling, 3D VRM, toon-rendered Live3D, or conventional 3D character skeletal rigging tasks (passive companion, Live2D / PSD2Live / Cubism / VTube Studio only, never trigger for Blender 3D).
---

# Live2D and 2D Character Illustration Rigging Companion Guide (`ovm-live2d`)

This is a **passive companion skill**, strictly isolated from the main Blender 3D pipeline. It exclusively serves **2D character illustration part separation, 2.5D deformation rigging, pure vector puppets, and VTube Studio / WebGL2 runtime delivery**. It focuses on engineering and artistic refinements where cutting-edge models are particularly prone to silent failures: the three programmable routes of 2026 and transparent EULA boundaries, hidden-surface construction and anti-cheating deformation discipline, essential Cubism/PSD2Live rigging rules, and dependency-free deterministic package validation.

## The Principles of Living 2.5D Character Illustrations and the Triangulated Verification Contract

1. **Core philosophy: Static perfection ≠ a convincing living character**:
   - Bringing a 2D character illustration to life is fundamentally not about "cutting out a few pieces of paper and translating or scaling them." Instead, it relies on **continuous construction of hidden surfaces (enough artwork remains behind a foreground part when it moves away) × 2.5D curved-surface depth and perspective (eliminating disconnected necks and parallelogram-shaped eyes) × anime-style overlapping visibility (eyebrows and eyelashes subtly visible through bangs + dynamic forehead shadows) × dual-track physics for static drape and dynamic lag (gravity counter-rotation handles static drape, while coupled pendulums provide subtle secondary motion during starts and stops)**. Together, these techniques convince the viewer that the character is alive, preserving the original illustration's 2D brushwork throughout continuous head turns and return movements without exposing paper-like gaps.
2. **Triangulated Reasoning**:
   - The workflow tables, gravity coefficients, and troubleshooting matrices in this skill and its supporting reference documents are **open Thinking Lenses**, not closed rules or parameter tables that must be copied mechanically.
   - Cross-validate every decision against three factors: **① the aesthetics of the current illustration and the user's delivery intent (highest priority) × ② visual evidence and scripted diagnostics at single-axis extremes, combined extremes, and return trajectories × ③ the host runtime contract and proprietary software EULA boundaries**. When supplemental character artwork, generation of separated parts, or local comparison boards are required, combine this skill with `ovm-imgen` or `ovm-board` as needed (total concurrent skills per task ≤ 3).

## 1. Select a Pipeline According to Delivery Intent (Do Not Force a Single Workflow)

Before starting, confirm the user's **actual runtime host and file-format contract**, select the appropriate route based on intent, and explain its capability boundaries transparently:

| Delivery intent | Recommended route and foundation | Actual deliverables and honest limitations |
| :--- | :--- | :--- |
| **Further refinement in VTube Studio or Cubism Editor** | **Clean-room open-source compilation route (`psd2live`)** (CLI or Streamable HTTP MCP at `127.0.0.1:23871/mcp`, using 18 families of `core` tools + `state` CAS) | Clean-room reading and writing of `.cmo3` (3.0–5.3), compilation of `.moc3` / `.vtube.json` / MIT-licensed Rust `.p2lrt` / Spine 4.2; no proprietary binaries. **After exporting, inspect `<name>.<target>.report.json` for the three tiers of degradation losses.** |
| **No EULA restrictions; direct use on the Web / OBS / desktop pets** | **SDK-free WebGL2 route (`nb3-live2d-studio` paradigm)** (TS + WebGL2 4×4 Bézier FFD + Stencil/FBO + local MediaPipe ARKit 52) | Static `?pkg=` deployment-free delivery, supporting `SkullSurface` curved-surface 3/4 head turns and a five-tool loopback performance bridge. **Does not produce `.cmo3`/`.moc3`** and cannot be imported directly into VTS. |
| **Clean, editable AI-generated pure vector character illustrations / Spine 4.2** | **Open pure-vector route (`svg-live2d`)** (100% Bézier `<g id="...">` layers, no embedded bitmaps/Base64 + `.svgrig.json` batch transactions) | Exports transparent PNG/GIF/MP4, an offline HTML Studio, and **Spine 4.2** skeletal/frame-by-frame animation. **Interoperates only with `cubism-cdi3` display metadata; does not produce `.cmo3`/`.moc3`.** |
| **Hand off to an illustrator or rigger for manual refinement in official Cubism** | **Manual handoff route** (8-bit RGB semantically layered `.psd` or PSD2Live `Layout` manifest + optional initial `.cmo3`) | Complete hidden surfaces, naming, and hierarchical assignments. Official Cubism Editor and `CubismSdkForWeb` are proprietary software belonging to Live2D Inc. **The Agent must never accept the EULA on the user's behalf or bundle proprietary binaries.** |

## 2. Four Non-Negotiable Anti-Cheating and Artistic Requirements

1. **Static assembly residuals ≠ correct dynamic deformation**: A very low neutral-frame MAE never proves that occluded areas are complete. Inspect the hidden underlying layers separately, particularly whether there are cut-out or duplicate facial regions behind `rear_hair`, whether the neck extends into the shadow beneath the jaw, whether the complete circular iris exists underneath the eyelids, and whether painterly upper/lower lip artwork includes its own skin-colored outer margin. Check both light and dark backgrounds for white edge fringes (`edge-matte`) and isolated `<25px` fragments.
2. **Repair only genuine gaps; never disguise failures to pass validation**: Test **individual extremes, combined extremes, worst-case intermediate frames, and return movements** across the agreed range of motion. Map all exposed gaps back into the local coordinates of the rear part, compute their union, and then extend the artwork. **Never conceal gaps by permanently joining parts, hiding components, enlarging masks, blurring or smearing the artwork, or reducing the motion range.**
3. **2.5D perspective and anime visual rules**: Reject purely planar layer sliding and skewed eyes caused by rigid spherical motion. Use unified `Body → Neck → Head` FK to eliminate neck disconnection; remove `tiltShearY` to eliminate parallelogram-shaped eyes; and use depth-aware curved surfaces to let the far-side eye narrow naturally during a 30° head turn. Preserve anime-style eyebrows (`~0.68` alpha) and upper eyelashes (`~0.28` alpha) subtly visible through bangs, together with dynamic forehead shadows cast by the bangs, **but never directly edit dynamically generated `*_SeeThrough` copies**.
4. **Separate static drape from dynamic lag; keep performance restrained and lively**: Static head tilt is handled by `Grav_*` gravity counter-rotation compensation (long outer hair `0.96–1.05` ↔ rigid hair clips `0`). Dynamic start/stop overshoot is handled by coupled pendulums (high-frequency eyelashes/highlights, medium-frequency ahoge/animal ears, and low-frequency two-stage S-wave motion at the hair tips). For subtle expressions, favor icon overlays inside the eyes, comic-style stickers, and a tongue sticking out to one side rather than redrawing the entire face.

## 3. Direct Troubleshooting of Common Symptoms

| Observed symptom | First root cause to investigate and immediate correction |
| :--- | :--- |
| **Child Warp translation becomes exaggerated and jumps after export / keyforms disappear** | Nested Warps are not isolated, or the chain was created in reverse order → Insert `canvas_rotation` (`Grav_*` / `Anchor_*`) between them, and strictly create the chain in the order `Grav_* → Warp9Ax_* → Joint* → WarpTail_*`. |
| **Gaps appear beneath the jaw during a 3/4 head turn, or bright patches/duplicate faces appear in the rear hair** | Hidden surfaces of `rear_hair` were not continuously completed, or `collar_back` was incorrectly placed in front of the bare neck → Move `face_base` aside to inspect the rear hair independently and test horizontal displacement of `±13%`; separate the rear collar lining and place it behind `body_inner`. |
| **Both eyes stretch into parallelograms when looking up diagonally and turning the head** | A `tiltShearY` term proportional to `AngleX * AngleY` was added → Remove linear vertical shear; eye-surface rotation should follow only `AngleZ`. |
| **PSD2Live reports `generated_copy` and rejects the edit** | The requested edit explicitly targeted a dynamically generated `*_SeeThrough` copy → Edit the original part or the `seeThrough*` configuration instead. Do not write the inverted visibility-window mask back into the bangs' `masked_by` field. |
| **VTS eye-closing expression has no effect or behaves incorrectly** | An `Add` expression mistakenly specifies eye closure as `0.0` (`ParamEyeLOpen` is `1.0` in its neutral state, so the closing increment should be `-1.0`), or `.model3.json` lacks the `EyeBlink`/`LipSync` groups. |
| **Physics-driven hair strands twitch, explode, or fly away when the application is switched to the background** | `.physics3.json` contains an `Output → Input` parameter dependency cycle, `VertexIndex` is out of range or points to the fixed root `0`, or the VTS frame rate does not match `Meta.Fps`. |

## 4. On-Demand Single-Hop References and Scripts

Load only the documents required by the active branch to avoid contaminating the context with unrelated pipelines:

- Part separation and hidden-surface artwork completion, `cubism-rig-laws`, gravity counter-rotation formulas, `SkullSurface` curved-surface head turns, subtle expressions, and frequency-separated physics tuning → [references/part-splitting-and-rig-craft.md](references/part-splitting-and-rig-craft.md)
- `psd2live` three-tier degradation/HTTP MCP, `nb3-live2d-studio` WebGL2 FFD, `svg-live2d` / Spine 4.2 interoperability, and VTS parameter wiring → [references/programmatic-routes-and-vts.md](references/programmatic-routes-and-vts.md)
- Dependency-free deterministic read-only validation script for exported packages / `.svg` / `.psd` → [scripts/check_live2d_pack.py](scripts/check_live2d_pack.py)

## 5. Deterministic Pre-Delivery Validation and Transparent Reporting

Run the read-only validator before a milestone or delivery (the Python 3.9+ standard library alone can validate JSON references, `b"MOC3"`, physics dependency cycles, SVG IDs/invisible remnants/embedded images, and PSD headers and layer records; when `Pillow` is installed locally, it additionally checks for isolated `<25px` fragments and white edge fringes, and transparently returns `degraded` if the library is missing):

```sh
python3 <ovm-live2d>/scripts/check_live2d_pack.py path/to/runtime_or_rig.svg --out work/live2d_audit.json
```

At delivery, report four items truthfully to the user: **the selected route and deliverable boundaries**, **the actual tested status of `check_live2d_pack.py` (`pass`/`degraded`/`fail`, including skipped checks)**, **a summary of conversion loss reports (`*.report.json`)**, and **any continuous movements and head-turn ranges that have not yet been visually tested in the actual target host (VTube Studio / Cubism / browser)**.
