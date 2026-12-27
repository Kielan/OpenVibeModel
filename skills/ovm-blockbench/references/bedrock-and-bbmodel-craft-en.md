# Bedrock Coordinate System, Hidden Pitfalls in `.bbmodel` 4/5, and Dual-Mode MCP Guide

> Contents: 1. [Bedrock coordinate system and recursive `Rz · Ry · Rx` pivot transformations](#1-bedrock-coordinate-system-and-recursive-rz--ry--rx-pivot-transformations) · 2. [`X=0` mirroring rules and zero-thickness `inflate` pitfalls](#2-x0-mirroring-rules-and-zero-thickness-inflate-pitfalls) · 3. [`.bbmodel` 4.x/5.x structure, hidden exports, and merging manual edits](#3-bbmodel-4x5x-structure-hidden-exports-and-merging-manual-edits) · 4. [UV density, normal-map green channel, and coplanar Z-fighting](#4-uv-density-normal-map-green-channel-and-coplanar-z-fighting) · 5. [`blockbench-mcp-plugin` dual modes and path hygiene](#5-blockbench-mcp-plugin-dual-modes-and-path-hygiene)

## 1. Bedrock coordinate system and recursive `Rz · Ry · Rx` pivot transformations

Never guess the signs based on intuition. Bedrock `1.12.0+` entity space follows a fixed right-handed coordinate system (1 block = `16` model units):

| Axis direction | Meaning (from the character's own perspective) | Positive rotation `[rx, ry, rz]` (degrees, around the `pivot`) |
| :---: | :--- | :--- |
| **`+Y`** | Upward (`y = 0` is ground level at the soles of the feet) | `ry > 0`: The front `-Z` turns toward the character's **right side `-X`**. |
| **`-Z`** | **Forward (`north` face)**; `+Z` is backward (`south`) | `rz > 0`: The bottom end swings outward toward the character's **right side `-X`** (`rz < 0` swings toward the left side `+X`). |
| **`-X`** | **Character's right-hand side** (left side of the image when viewed from the front); `+X` is the left-hand side | `rx > 0`: The top end tilts forward `-Z` / **the bottom end swings backward `+Z`** (use positive `rx` for long hair at the back or backward-swinging legs to avoid clipping through the legs). |

- **Recursive pivot matrices:** Parent-child bone transformations must compose matrices level by level around each respective `pivot`, using the order **`Rz · Ry · Rx`**. **Never directly add the parent and child groups' Euler angles as scalar values.** After modifying any group's `pivot`, recheck every animation track that rotates that group.

## 2. `X=0` mirroring rules and zero-thickness `inflate` pitfalls

- **Precisely mirror a cube or bone across `X = 0`:**
  1. Position: `from_x' = -to_x`, `to_x' = -from_x` (or, in Bedrock `origin/size` notation, `origin_x' = -(origin_x + size_x)`), and `pivot_x' = -pivot_x`.
  2. Rotation: **Keep `rx` unchanged and negate both `ry` and `rz` (`[rx, -ry, -rz]`).**
  3. Texture: **Swap the UVs of the `east` and `west` faces** (and mirror the corresponding horizontal UV spans as needed).
- **Never apply `inflate` to zero-thickness planes:** `inflate` expands all six faces of the base bounding box outward by an equal distance (negative values shrink it inward; excessively negative values can invert the geometry and produce slices). **Applying a nonzero `inflate` to flat hair cards, eyelashes, or decals with a size of `0` along any axis creates four unwanted, extremely thin side faces.** This causes black edge lines and coplanar flickering. Adjust the coordinates to change the spacing between layers instead of applying `inflate` to zero-thickness planes.

## 3. `.bbmodel` 4.x/5.x structure, hidden exports, and merging manual edits

- **The `groups[]` / `outliner[]` split in BB 4.x vs. 5.x:** Newer `.bbmodel` versions move group definitions (`name`, `origin`, `rotation`, `visibility`, `export`) into the top-level **`groups[]`**, while **`outliner[]`** stores only `{uuid, children}` tree references and element UUID strings. Reading `outliner[]` solely as old-style nested dictionaries will miss all group properties. Read both tables together when parsing or merging. Use `bbmodel_convert_legacy` when converting back to a format that Blockbench 4.x can open.
- **Silent export pitfall: `visibility: false ≠ export: false`.** Reference cubes, positioning helpers, or discarded drafts hidden in the editor (`visibility: false`) **still retain `export: true` by default**. When exporting `.geo.json`, they can silently end up in the game and cause ghost geometry and clipping. Before finalizing, audit all elements and groups with `visibility: false` and `export: true`.
- **Merging manually edited drafts:** Match elements and groups by UUID. Merge only fields with meaningful differences (geometry, UVs, pixels, and alpha), ignoring JSON key order, trailing decimal zeros, and PNG recompression noise. If an external tool has regenerated UUIDs, establish a mapping using hierarchy + name + geometric bounding box, and flag uncertain matches. Do not overwrite the user's manually edited draft wholesale.

## 4. UV density, normal-map green channel, and coplanar Z-fighting

- **Generic `.bbmodel` logical UVs vs. YSM 2.6 physical whole-pixel UVs:**
  - In generic `.bbmodel` files, texture `uv_width` and `uv_height` are decoupled from the PNG's physical pixel dimensions. **Zero-span UVs (`u0 == u1`) can legitimately sample a single texel and tile it across an entire face. Never delete a geometry face simply because its UV area is zero.**
  - In contrast, **YSM 2.6 strictly requires per-face UV dictionaries**, `description.texture_width == png_width` (1 UV unit = 1 pixel), and each face's `uv` and `uv_size` must use non-overlapping, in-bounds integers `≥1`.
  - **Box-UV vs. Per-Face UV:** Faces, eyeballs, and emblems need locally high texel density (e.g., `24×24`–`48×48 px` for the front of the face). Use per-face UVs to allocate pixels by region. Low density is sufficient for solid-color mechanical blocks or simple limbs to save texture space.
- **Normal-map green-channel inversion:** The Generic (`free`) format uses the **OpenGL convention (G points upward)**. **Blockbench flips the normal map's green channel only for the Bedrock format (DirectX convention).** Always check the G-channel direction when reusing PBR normal maps across formats.
- **Rules for correcting coplanar flickering (Z-fighting):**
  - Classify an overlap as genuine Z-fighting only when two visible faces have **normals pointing in the same direction** (`n1 · n2 > 0.99995`), are **coplanar** (plane separation `≤ 0.012`), have a meaningful two-dimensional overlap area (`> 0.03`), and have noticeably different texture colors. This distinguishes genuine flickering from valid back-to-back, double-sided contact.
  - When fixing it, **preserve the original front-to-back layering of the design** (if an offset of `> 5e-5` already exists, keep the existing front face in front). Apply minimal, mirror-symmetric shifts along the normal (`step ≈ 0.02`), keeping equal `inflate` values or symmetric offsets on left/right mirrored cubes. **Never indiscriminately override the existing layer order by always raising the smaller cube above the larger one.**

## 5. `blockbench-mcp-plugin` dual modes and path hygiene

- **UTF-8 without BOM and exact path capitalization:** All Bedrock and YSM `.json` files must be encoded as **UTF-8 without BOM**. All paths in manifests must be relative paths using forward slashes (no `\`, no absolute paths, and no `..` traversal outside the root). Even on macOS and Windows, capitalization must match the actual filenames on disk **character for character** (ZIP archives and Linux servers are strictly case-sensitive).
- **Headless Stdio MCP (preferred for automation and parallel processing):**
  - Launch: `bunx github:jasonjgardner/blockbench-mcp-plugin --root <dir>` (or `npx -y ...`), strictly sandboxed within `--root`.
  - Concurrency safety: Every read returns a `revision`. When writing to disk, pass `expected_revision` for compare-and-swap (CAS) optimistic locking plus atomic renaming.
  - Notable tools: `bbmodel_edit` (validates restrictions in real time against the target format), `bbmodel_validate` (includes **`self_test`** for mutation-based self-verification and GeckoLib rules), `bbmodel_export_bedrock_geometry/animation`, `bbmodel_contact_sheet` (WebGPU multi-view contact sheet; requires Node 23.6+ and a GPU), `bbmodel_web_url` (opens directly in a browser via `#loaddata`, without a server), and `blockbench_launch` (one-click handoff to the desktop application). Writes include an `ai_used` field by default (disable it with `--no-ai-disclosure`).
- **Desktop HTTP MCP (`127.0.0.1:3000/bb-mcp`):** Suitable for editing models collaboratively with the user on the same screen, previewing particle effects, and integrating with the plugin ecosystem. The official plugin store prohibits AI plugins, so the user must install this plugin manually via its URL.
- **Two critical limitations to remember:**
  1. **The GUI does not reload files from disk.** After Headless mode writes to disk, reopen the file in the desktop application.
  2. **`bbmodel_validate_animations` tests only numerical keyframes.** Bézier curves are linearized, and Molang channels are skipped entirely.
