# Three Programmable Workflows for 2026, VTube Studio Parameter Wiring, and Cubism Handoff

> Contents: 1. [Route 1 · PSD2Live Clean-Room Compilation and HTTP MCP](#1-route-1--psd2live-clean-room-compilation-and-http-mcp) · 2. [Route 2 · SDK-Free WebGL2 Engine Architecture](#2-route-2--sdk-free-webgl2-engine-architecture-nb3-live2d-studio) · 3. [Route 3 · Pure-Vector SVG and Spine 4.2 Interoperability](#3-route-3--pure-vector-svg-and-spine-42-interoperability-svg-live2d) · 4. [VTube Studio Export File Family and Parameter Wiring](#4-vtube-studio-export-file-family-and-parameter-wiring) · 5. [Manual Cubism Editor Handoff Checklist](#5-manual-cubism-editor-handoff-checklist)

## 1. Route 1 · PSD2Live Clean-Room Compilation and HTTP MCP

Suitable for tasks requiring genuine **`.cmo3` (Cubism 3.0–5.3)**, **`.moc3` + `.vtube.json`**, the open-source MIT-licensed Rust runtime **`.p2lrt`**, or experimental Spine 4.2/glTF output. Always retain `.psd2live` as the sole source project that can be edited further (the accompanying `.psd2live.json` is only a diagnostic report).

### Three-Tier Capability Fallback Contract (Always Inspect the Export Loss Report)
When exporting `.cmo3` / `.moc3`, PSD2Live automatically downgrades capabilities according to the target Cubism version (5.0 by default) and mandatorily writes **`<name>.<target>.report.json`**. Read this report and disclose its contents to the user before delivery:

| Tier | Cubism Compatibility | Typical Capabilities |
| :---: | :--- | :--- |
| **Lossless** | Native 1:1 preservation | Meshes, Warp/Rotation deformers, parameters, pendulum physics, motions |
| **Baked** | Baked into keyforms/parameters/pendulums | XPBD cloth and hair simulation, sway generators, geometry modifiers, automatic shadows |
| **Runtime-only** | Cannot be imported into Cubism; works only in `.p2lrt`/web/Godot/video | Dynamic lighting and stylized runtime rendering |

### Streamable HTTP MCP Engineering Rules (`127.0.0.1:23871/mcp`)
- **Prioritize the streamlined `core` mode**: Use 18 `<family>(op, request)` tool families, intent-compilation tools (`author_axis` / `author_physics` / `author_compile`), and `workspace_call` as a fallback to avoid filling the context with hundreds of flat tool definitions. Retrieve exact schemas on demand with `workspace_get_operation`.
- **CAS optimistic locking and dry runs**: First call `workspace_inspect` to obtain the opaque `state` token (do not substitute `history_node_id`). Before multi-step geometry rewrites, use **`workspace_preview_edits`** (read-only dry run) or bundle the edits into **`workspace_apply_edits`** (1–128 steps committed atomically as a single history node).
- **Geometry safety gates**: Non-finite coordinates, invalid topology, or newly introduced zero-area degeneracy (`|area| < 1e-12` or area ratio `≤ 1e-6`) block the commit with `geometry_unsafe`. Local face inversions and `<1%` collapse are reported in `diagnostics.warnings`.
- **Distinguish jobs from status**: Long-running background operations return `job-*` handles. A response of `ok: true` from `job_get` does not mean the job succeeded; verify that `data.status == "completed"`. Authoring-pose previews are decoupled from edit history, so dragging a preview does not pollute the undo tree.

## 2. Route 2 · SDK-Free WebGL2 Engine Architecture (`nb3-live2d-studio`)

Suitable for scenarios that **avoid proprietary EULA restrictions and require a purely static, zero-deployment package (`?pkg=owner/repo`) that opens directly on desktop, mobile, OBS, or as a desktop pet**. This route does not generate `.cmo3`/`.moc3` files.

- **Core deformation and rendering stack**: Pure TypeScript + WebGL2 (`{ alpha: true, stencil: true, premultipliedAlpha: true }`). Use **4×4 Cubic Bézier Surface FFD** to drive cheek/jaw deformation and rear-hair S-waves; **1D Cubic Bézier Path** to drive eyebrow, upper-eyelash, and lip curves; and **Hardware Stencil / soft-edge FBO** for three clipping relationships (`sclera → iris/highlights`, `mouth_cavity → tongue/teeth`, `body_inner → neck_shadow`).
- **Physics and facial capture**: Eleven `MultiPendulumChain` coupled pendulums plus a 2D breast-motion spring (`dt` clamped to `0.001–0.05`). Bundle MediaPipe WASM and `face_landmarker.task` locally (no external CDN). Pass every channel through a **One-Euro Filter** (zero stationary jitter, zero fast-motion latency) to implement ARKit 52 tracking and a privacy-preserving point-cloud mode.
- **Loopback performance-agent bridge**: A streamlined five-tool MCP (`get_capabilities / perform / set_state / toggle_props / interrupt`) listens only on `127.0.0.1` and validates `Origin/Host`. Dynamic capability discovery avoids hard-coding character expression IDs and supports a **0.35s smooth interruption and reset**.
- **Playwright visual acceptance pitfalls**: Enable ANGLE/GPU flags for headless WebGL2 validation and preset the first-run onboarding `localStorage` key to prevent pop-ups from obstructing the view. Test both desktop `1440×900` and mobile `390×844`, isolating each single axis and two-arm combination in turn. Eliminate console errors and resource 404s.

## 3. Route 3 · Pure-Vector SVG and Spine 4.2 Interoperability (`svg-live2d`)

Suitable for **AI-authored or AI-refined lossless vector character illustrations**, with crisp rendering at arbitrary scale and export for open-source game engines (Spine 4.2).

- **Strict pure-vector boundary**: The entire illustration consists of editable Bézier paths and densely fitted gradients. **Do not embed `<image>` elements, Base64 bitmaps, or per-pixel color blocks inside `<svg>`**. Organize semantic `<g id="...">` groups according to the part structure and ensure that every `id` is unique throughout the tree.
- **Batch commands and provenance**: Submit batch transactions through `.svgrig.json`. Concurrent edits must include `expectRevision` and `expectSourceFingerprint`. Structure entries created or confirmed by an agent (`structure.part / confirm / reject / connection`) must always be marked with `"reviewer": "agent"` and a specific supporting `note`; never misrepresent them as human-confirmed.
- **Honest interoperability boundaries**:
  - **Cubism `cdi3.json`**: Supports only bidirectional exchange of Version 3 display metadata (display names and grouping for `Parameters / ParameterGroups / Parts`). **Cubism Core, `.moc3`, `.cmo3`, and `.motion3` are not integrated**. If parameter ranges are absent, the user or source project must supply `min/max/default`.
  - **Spine 4.2**: Supports `spine-frames` (frame-by-frame fidelity) and `spine-rig` (editable single-root skeleton, region attachments, outfit-swap slots, cubic curves, and event keys, with automatic Y-axis and angle-sign inversion; read-back validation using the official `spine-core 4.2.22` reports a maximum world-matrix error of `0.000031`). Unsupported features, including bitmaps, skinned meshes, and dynamic draw order, must be individually listed in the conversion report.

## 4. VTube Studio Export File Family and Parameter Wiring

A standard Cubism / VTS runtime package uses `<stem>.model3.json` as its root manifest. Verify the following contracts at delivery:

1. **`<stem>.model3.json` and `.moc3`**:
   - `FileReferences.Moc` points to a valid binary whose first four bytes are **`MOC3`**. `Textures`, `Physics`, `DisplayInfo`, `Pose`, `Expressions`, and `Motions` must all exist and be nonempty.
   - `Groups` must include **`EyeBlink`** (e.g., `ParamEyeLOpen`/`ParamEyeROpen`) and **`LipSync`** (e.g., `ParamMouthOpenY`); otherwise, the host's automatic blinking and lip sync will fail.
2. **`<stem>.physics3.json`**:
   - `Meta.Fps` must match the VTube Studio physics frame rate (recommended **`60`**). `PhysicsSettingCount` / `TotalInputCount` / `TotalOutputCount` / `VertexCount` in `Meta` must match the actual arrays.
   - `Input` / `Output` must not form **parameter dependency cycles** (if A's output drives B and B feeds back into A, the pendulums may diverge and fly apart). `Output.VertexIndex` must fall within the index range of `Vertices` (and must not reference fixed root node `0`). `Normalization` must satisfy `Minimum < Maximum`.
3. **`<stem>.exp3.json` (the expression-delta pitfall)**:
   - Most programmatic exports use `Blend: "Add"`, where `Value` is **an increment relative to the neutral value**, not an absolute target value. Since the neutral value of `ParamEyeLOpen`/`ParamEyeROpen` is typically `1.0`, use **`-1.0`** for fully closed eyes and **`-0.22`** for a partial squint (yielding `0.78`), rather than mistakenly using `0.0`.
   - Reference only parameter IDs that actually exist in the model, and verify that `FadeInTime`/`FadeOutTime` are nonnegative.
4. **`<stem>.vtube.json` (tracking mappings and hotkeys)**:
   - `FileReferences.Model` must point precisely to `<stem>.model3.json`. `PhysicsSettings.Live2DPhysicsFPS` must match `.physics3.json` (`60`).
   - Typical smoothing values: core head/eye/mouth axes use `Smoothing 6–12` for responsiveness; body-follow parameters `ParamBodyAngleX/Z` use `Smoothing 20–24` for natural lag. Unless a separate `±60°` side-turn module has been created, do not map `FaceAngleX` to an inactive `ParamAngleX2`.
   - Every hotkey's `Hotkeys[].File` must point to an existing `.exp3.json` or `.motion3.json`, and `InputRangeLower <= InputRangeUpper` and `OutputRangeLower <= OutputRangeUpper` must hold.

## 5. Manual Cubism Editor Handoff Checklist

When the task is intended for a rigging artist to continue refinement in the official Cubism Editor, use the following package structure to minimize rework:

- **Editable master source**: A semantically named, 8-bit RGB, transparent, layered `.psd` (or a PSD2Live-exported `.cmo3` plus the original `.psd2live` project).
- **Complete mapping and transparent disclosure of losses**: Include `<name>.cmo3.report.json` (individually identifying baked and downgraded features), `edit-map.json` (layer → ArtMesh → parameter → physics mapping), and `work/live2d_audit.json`.
- **Hidden-surface and animation notes**: Explicitly list reconstructed occluded areas, planned expression toggles, expected physics groupings, and host tracking features that have not yet been tested. If native Cubism Web SDK preview is required, ask the user to obtain it personally from the official website under its EULA and specify the local path.
