# Optional Parametric Python CAD (`build123d`) × Blender: Cross-Platform Integration and Hard-Surface Tool Ecosystem Guide

Parametric B-Rep CAD (powered by the OpenCASCADE kernel) is not a replacement for Blender. It is an **optional backend used only for specific precision-geometry requirements and kept isolated in a separate process throughout the workflow**. If the user declines to install external Python dependencies or is working in a restricted offline environment, seamlessly fall back to Blender's native `Boolean(MANIFOLD)`, Blender 5.3 OpenVDB SDF, or SubD pipeline and continue toward delivery.

## Table of Contents

1. [Clear Boundaries: When CAD Outperforms Blender and When It Is the Wrong Tool](#1-clear-boundaries-when-cad-outperforms-blender-and-when-it-is-the-wrong-tool)
2. [Backend Selection: Why `build123d` Is Preferred (Including Measured PyPI Package Sizes and Coexistence Conflicts)](#2-backend-selection-why-build123d-is-preferred-including-measured-pypi-package-sizes-and-coexistence-conflicts)
3. [Cross-Platform Isolated Environment Setup (Never Contaminate Blender Python or Require `uv`)](#3-cross-platform-isolated-environment-setup-never-contaminate-blender-python-or-require-uv)
4. [File Format Integration and Native Import in Blender 4.x / 5.x](#4-file-format-integration-and-native-import-in-blender-4x--5x)
5. [Downstream Triangle Mesh Management, Two-Stage Beveling, and the Role of Blender Hard-Surface Add-ons](#5-downstream-triangle-mesh-management-two-stage-beveling-and-the-role-of-blender-hard-surface-add-ons)

---

## 1. Clear Boundaries: When CAD Outperforms Blender and When It Is the Wrong Tool

Do not blindly idolize CAD. Propose enabling it only when the analytical B-Rep kernel provides a clear engineering advantage.

### Four Scenarios Where CAD Truly Outperforms Blender's Polygonal Booleans
1. **3D-printed mechanical parts requiring precision tolerances of `0.1–0.25 mm`**: fursuit movable-jaw hinges, BJD ball-joint sockets, dovetail slides, magnetic alignment holes, M3 countersunk screw recesses, and snap-fit clips. Tolerances can drift after polygonal thickening and Boolean operations, whereas parametric CAD allows all assembly clearances to be updated together by changing a single line, `clearance = 0.25`.
2. **Large or variable-radius fillets at oblique intersections of analytical surfaces (B-Rep Fillet & Chamfer)**: when creating large rounded transitions between two obliquely intersecting cylinders or at complex groove junctions, polygonal `Bevel` operations readily produce overlapping spikes or are clamped down to `0`. OpenCASCADE computes precise intersections on analytical surfaces, with virtually no broken faces as long as the radius does not exceed the wall thickness.
3. **Highly repetitive precision industrial arrays**: standardized rails (Picatinny MIL-STD-1913 tooth spacing and bevel angles), angled muzzle-brake vent holes, radial turbine-style headphone blades, gear and ratchet tooth profiles, and honeycomb ventilation grilles. Loops and `PolarLocations` are an order of magnitude simpler and more reliable than writing `bmesh` operations by hand.
4. **100% watertight manifold geometry by construction (Manifold-by-Construction)**: use the result directly as a high-poly normal-map baking source or as a 3D-print-ready part, without having to repair dozens of non-manifold edges afterward.

### Five Scenarios Where CAD Is Definitely the Wrong Choice (Do Not Force It!)
1. **Close-fitting, doubly curved organic shells or anatomy-following armor**: creating freeform NURBS/Gordon surfaces for armor or streamlined sculptural shells that follow the S-curves of human anatomy is cumbersome and rigid in CAD. Blender's `Guide_Body + Shrinkwrap + Solidify + Shell-Masked DataTransfer` workflow is considerably more suitable.
2. **Soft, plump designer toys and cartoon-stylized props**: these require the tension of broad, non-uniform rounded edges, playful `Lattice` deformation, and a hand-sculpted figurine aesthetic. CAD tends to produce excessively austere and rigid industrial fillets.
3. **Any organic or soft component requiring skinned deformation**: character limbs, faces, clothing, and flexible hoses.
4. **Real-time low-poly game assets requiring directly hand-painted or symmetrically unwrapped UVs**: OCCT tessellation produces **100% triangular meshes containing numerous narrow sliver triangles**. These cannot be directly unwrapped into clean low-poly UV layouts. Separate low-poly retopology is necessary, or CAD should be used only as the high-poly baking source.
5. **Creative phases requiring intuitive silhouette adjustments in the foreground application**: when frequently moving vertices, adjusting curvature, or sculpting droplets, offline script iteration is much slower than real-time modifiers in the Blender viewport.

---

## 2. Backend Selection: Why `build123d` Is Preferred (Including Measured PyPI Package Sizes and Coexistence Conflicts)

| Candidate backend | Measured PyPI dependencies, wheel sizes, and coexistence conflicts | Suitability for AI Agent programming and debugging | Role within this skill |
| :--- | :--- | :--- | :--- |
| **`build123d`** (`0.14.x`) | Based on **`cadquery-ocp-novtk >=8.0,<8.1`** (no VTK bloat): macOS arm64 `60.17 MB` / Linux x86_64 `63.73 MB` / Windows amd64 `45.54 MB`. Supports Python **`3.11–3.14`**. The complete installation, including `numpy`/`scipy`/`ezdxf`/`lib3mf`, is only **`120–160 MB`**. | **Best fit**: explicit Python variables, context managers (`with BuildPart():`), and algebraic operations (`Box(...) - Cylinder(...)`), comprehensive type annotations, and error stack traces that identify precise lines, allowing the Agent to read tracebacks and iteratively correct its own code. | **Default preferred parametric CAD backend** |
| **`CadQuery`** (`2.8.x`) | Pins **`cadquery-ocp <8.0`** and necessarily pulls in **`vtk` (`98.23 MB`) + `casadi` (`52.7 MB`) + `llvmlite` (`38.7 MB`) + `numba`**, totaling **`350–500+ MB`**. **Because of OCP version conflicts, never install it in the same virtual environment as `build123d`!** | Implicit chained workplanes are susceptible to selector drift in long operation chains, making errors harder to locate. | Compatibility only when the user already has CadQuery code assets. |
| **`FreeCAD` Headless** | No standalone `pip` wheel; requires the entire Qt/Conda bundle or desktop installation (`~1–1.5 GB`). | Verbose API with a reliance on global document state; fragile when separated into headless operation. | Only for opening or converting existing user `.FCStd` projects. |
| **Pure NumPy B-Spline surfaces** | Zero external dependencies (can perform simple clamped B-Spline `loft` / `sweep` / `patch` operations). | Clearly established practical limitations: **lacks analytical surface fitting, intersection and offset operations, and variable-radius fillets** (all requiring the OCCT kernel). | Complements conventional Blender meshes but cannot replace precision B-Rep modeling. |

---

## 3. Cross-Platform Isolated Environment Setup (Never Contaminate Blender Python or Require `uv`)

### Two Absolute Rules
1. **Never install `build123d` into Blender's bundled Python**: Blender minor-version upgrades may erase its built-in `site-packages`, and the `numpy>=2,<3` / `scipy` / OCCT dynamic libraries bundled with `build123d` are highly susceptible to ABI conflicts with the user's other Blender add-ons. **Always export files from an external, isolated Python subprocess and then load them with Blender's native importers**.
2. **Never require the user to install `uv`**: obtain the user's consent first, dynamically detect the Python interpreters and isolation tools already installed on their machine, and select one of the three options according to their preferences. If the user does not want to install any additional packages, immediately and gracefully fall back to Blender's native hard-surface pipeline.

### Cross-Platform Python Detection and Isolation Options

| Platform | Python `3.11–3.14` detection priority | Encoding and shell precautions (aligned with cross-platform conventions) |
| :--- | :--- | :--- |
| **Windows (PowerShell 5.1 / 7 / cmd)** | Check **`py -3`** → **`python`** in that order. **Avoid** the `WindowsApps\python3.exe` placeholder alias that launches the Microsoft Store by default. | Set **`PYTHONUTF8=1`** before execution (PowerShell: `$env:PYTHONUTF8=1`). Enclose paths containing spaces or Chinese characters in double quotes. **Do not** invoke Git Bash from within PowerShell. |
| **macOS / Linux** | **`python3`** (confirm the version is within `3.11–3.14`). | UTF-8 by default. |

Choose one isolated execution option based on the tools already available on the user's machine. Always write complex CAD code into **`work/<part>_cad.py`** before executing it; never concatenate multiple lines of code into a single command-line statement.

- **Option A · Standard-library `venv` (universal, no additional tools; recommended default)**:
  ```sh
  # macOS / Linux
  python3 -m venv work/.cad-venv
  work/.cad-venv/bin/pip install build123d
  work/.cad-venv/bin/python work/bracket_cad.py
  ```
  ```powershell
  # Windows PowerShell (detect py -3 or python first)
  $env:PYTHONUTF8 = "1"
  py -3 -m venv work\.cad-venv
  work\.cad-venv\Scripts\python.exe -m pip install build123d
  work\.cad-venv\Scripts\python.exe work\bracket_cad.py
  ```
- **Option B · User's existing `conda` / `mamba` environment**:
  ```sh
  conda create -n ovm-cad python=3.12 -y
  conda run -n ovm-cad pip install build123d
  conda run -n ovm-cad python work/bracket_cad.py
  ```
- **Option C · Only when `uv` is already installed on the user's machine and the user prefers it**:
  ```sh
  uv run --with build123d work/bracket_cad.py
  ```

---

## 4. File Format Integration and Native Import in Blender 4.x / 5.x

Practical testing in Blender 5.3.1 confirmed that the following importers are built in: `import_scene.gltf`, `wm.stl_import`, `wm.obj_import`, `wm.usd_import`, and `wm.fbx_import`. **There are no native `.step` or `.3mf` importers**, and the old `bpy.ops.import_mesh.stl` operator has been completely removed.

| Integration route | Additional Blender add-on required? | Assembly component hierarchy preserved? | OCCT analytical smooth normals preserved? | Recommended use |
| :--- | :---: | :---: | :---: | :--- |
| **Default preferred format: `.glb`** (`export_gltf(..., binary=True)` → `bpy.ops.import_scene.gltf`) | **No add-ons!** | **Fully preserved** (multiple components become independent objects). | **Preserved!** (precise vertex normals are calculated directly from B-Rep analytical surfaces, completely eliminating STL-style faceting). | Rendering and presentation, mechanical assembly import, high-poly normal-map baking sources. |
| **Direct 3D printing: `.stl` / `.3mf`** (`export_stl` / `Mesher().write` → slicer or `bpy.ops.wm.stl_import`) | **No add-ons (STL).** | STL merges into one mesh; 3MF can preserve the hierarchy. | **Not preserved** (pure triangular faces; a small tolerance is required). | Direct physical 3D printing. **Blender 5.x must use `bpy.ops.wm.stl_import`.** |
| **External engineering assemblies: `.step`** | Install the free `STEPper Reborn` extension as needed, or convert to `.glb` using OpenCASCADE `CAD Assistant`. | Fully preserved. | Preserved, with adjustable tessellation density. | Only when handling SolidWorks / Fusion `.step` files supplied by a client and dynamic re-tessellation within Blender is necessary. |

### Minimal Working Integration Example (Save as `work/mount_cad.py`)

```python
from pathlib import Path
from build123d import Box, Cylinder, Compound, Location, Align, Axis, export_gltf, export_stl

clearance = 0.25  # mm: parametric clearance, adjustable consistently later
base = Box(40.0, 24.0, 8.0, align=(Align.CENTER, Align.CENTER, Align.MIN))
bore = Cylinder(radius=5.0 + clearance, height=12.0, align=(Align.CENTER, Align.CENTER, Align.MIN))
bracket = base - bore
bracket = bracket.fillet(1.2, bracket.edges().filter_by(Axis.Z))
bracket.label = "Pivot_Bracket"

pin = Location((0, 0, 0)) * Cylinder(radius=5.0, height=14.0, align=(Align.CENTER, Align.CENTER, Align.MIN))
pin.label = "Pivot_Pin"

assy = Compound(label="Hinge_Assembly", children=[bracket, pin])
out_dir = Path("work")
out_dir.mkdir(exist_ok=True)
export_gltf(assy, str(out_dir / "hinge_assembly.glb"), binary=True)
export_stl(bracket, str(out_dir / "pivot_bracket.stl"), tolerance=1e-3, angular_tolerance=0.1)
```

Import into Blender without any add-ons. Note that `build123d` commonly defaults to millimeters, while the glTF specification uses meters. Apply a scale of `0.001` according to the project convention, or export in meters on the CAD side. Use `ovm-review-tech`'s `check_hardsurface.py` to verify world-space dimensions and tolerance clearances:

```python
import bpy
bpy.ops.import_scene.gltf(filepath="work/hinge_assembly.glb")
```

---

## 5. Downstream Triangle Mesh Management, Two-Stage Beveling, and the Role of Blender Hard-Surface Add-ons

### 5.1 Downstream Triangle Mesh Management and Two-Stage Beveling Strategy
OCCT-exported `.glb` / `.stl` files necessarily consist entirely of triangular meshes (often containing elongated triangles). Downstream processing must be selected according to the intended deliverable:
1. **Offline rendering / 3D printing / high-poly baking sources**:
   - **Preserve OCCT analytical custom normals**: after importing a `.glb`, **do not** blindly add `Weighted Normal` or clear its custom split normals (`custom_splitnormals_clear`). Otherwise, the elongated triangles will immediately produce visible shading streaks.
   - For 3D printing, send the high-density `.stl` / `.3mf` directly from the native CAD exporter to the slicer (or deliver it after verifying pairwise clearances, `min_mm`, with `ovm-review-tech`'s `check_hardsurface.py`). Never perform lossy mesh decimation in Blender that would compromise `0.1 mm` tolerances.
2. **Real-time low-poly game assets (Low-Poly)**:
   - Strictly follow a **dual-version export strategy**, using a Boolean parameter named `INCLUDE_MICRO_FILLETS` in the same CAD script:
     - **`False` version (retain only large, shape-defining fillets)**: import into Blender as a clean low-poly reference without fragmented faces, or as a base mesh for quick cleanup and retopology.
     - **`True` version (complete industrial micro-fillets)**: use as the high-poly baking source (High-Poly) to bake normal and AO maps onto the low-poly asset.
   - Do not attempt to create a game-ready low-poly mesh by directly applying `Decimate` to a 300,000-face OCCT triangle mesh filled with `0.3 mm` micro-fillets.

### 5.2 The Role of Blender 4.2+/5.x Hard-Surface Add-ons (Prefer Native AI Alternatives; Do Not Push Paid Add-ons)
- **Free and open-source extensions (install with the user's consent only when needed for human foreground work)**: `ND` (free non-destructive Boolean, bevel, and array panels; the best free alternative to Hard Ops), `EdgeFlow` (one-click `Set Flow` to align support loops with surface curvature), `LoopTools`, and `Bool Tool` (moved to the official Extensions repository in 4.2+ and freely reinstallable). `CAD Sketcher` is suitable for humans adjusting 2D constraints in the viewport; for precision parts generated entirely through AI-written code, external `build123d` remains preferred.
- **Commercial add-ons (respect existing user purchases, never recommend buying them, and never depend on them in headless scripts)**: `Hard Ops` / `Boxcutter`, `MESHmachine`, `DECALmachine`, `Machin3tools` (now fully transitioned to paid Prime/DeusEx tiers), `Fluent`, and `Cablerator` are all modal tools for human viewport interaction. Practical testing found that `Hard Ops` directly throws a `GPU SystemError` in headless mode without `--factory-startup`. On the AI Agent side, consistently use the corresponding deterministic functions in the zero-dependency native `scripts/hardsurface_ops.py` to accomplish equivalent work.
