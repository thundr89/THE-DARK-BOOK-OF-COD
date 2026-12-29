# `xmodel`, `xmodelparts`, `xmodelsurfs` & `xanim` Binary/Text Formats

Call of Duty 1 (2003, v1.5) splits skeletal and static 3D meshes into three linked archive directories (`xmodel/`, `xmodelparts/`, `xmodelsurfs/`) and stores skeletal animations under `xanim/`. All binary files are little-endian.

---

## 1. Retail Binary Format Specification

### 1.1. `xmodel/` (Model Header & LOD Table)
- **Retail CoD1 (`version == 14`):**
  - `u16 version` (`14`)
  - `f32 mins[3]`, `f32 maxs[3]` (bounding box, 24 bytes)
  - **3 LOD slots:** each `{ f32 distance; char lodSurfName[]; /* NUL-terminated, empty = unused */ }`
  - Followed by collision metadata and per-LOD NUL-terminated material/shader name runs (the first named LOD provides the base surface material list).
- **Alternate versions (`version == 5` or `20`):** `u16 version`, followed by **4 LOD slots** of `{ u32 pad; char lodName[]; }`.
- **ASCII Tool Export (`XMODEL_EXPORT` v5):** Text files beginning with `MODEL` or `//` are also valid authoring inputs.

### 1.2. `xmodelparts/` (Skeleton & Tag Hierarchy, `version == 14`)
- `u16 version` (`14`), `u16 childCount`, `u16 rootCount`
- The first `rootCount` bones/tags are identity root parts with no parent record.
- Followed by `childCount` records:
  - `u8 parentIndex` (absolute 0-based index, always `< childIndex`)
  - `f32 trans[3]` (local bind-pose translation)
  - `i16 quat[3]` (packed unit quaternion components; `w` reconstructed from unit length)
- Followed by NUL-terminated bone/tag names (e.g. `bip01_head`, `TAG_EYE`, `tag_weapon_right`, `tag_player`).

### 1.3. `xmodelsurfs/` (Mesh Geometry, Strips & Skin Weights, `version == 14`)
- `u16 version` (`14`), `u16 numMeshes`
- Per mesh header: `u8 skip`, `u16 numVerts`, `u16 numTris`, `u16 pad`, `u16 bone`
  - `bone < 65535`: **rigid mesh** bound to a single 0-based part index; vertices store `f32 normal[3], f32 uv[2], f32 pos[3]`.
  - `bone == 65535`: **skinned mesh** starting with `i16 weightedPointCount`, `i16 compactCount`:
    - Each skinned vertex stores `f32 normal[3], f32 uv[2], i16 additiveCount, i16 bone, f32 pos[3]`, plus `f32 primaryWeight` when `additiveCount != 0`.
    - Followed by `weightedPointCount` additive blend records `{ i16 bone, f32 pos[3], f32 weight }`.
    - **Bind-pose evaluation:** `primaryWeight * bone(pos) + sum(additive_i)` — this is an additive weighted sum, **not** a renormalized average (`additiveCount == 0` still transforms by its primary `bone`).
- **Triangle strips:** `u8 count`, followed by `count` `u16` vertex indices.

### 1.4. `xanim/` (Skeletal Animation Clips & Notetracks)
- **Identification:**
  - Text exports start with `ANIMATION` or `XANIM`.
  - Binary clips start with little-endian `u16 version`.
- **Channels & Pose Data:** Stores per-bone packed quaternion rotation (`scale = 1 / 32767`) and translation keyframes, optional root-motion delta samples (used by `animScripted` / `getStartOrigin` / `getStartAngles`), and clip duration / loop flag.
- **Notetrack Events:** Each clip carries an ordered list of `{ float normalizedTime; char name[]; }` events (e.g. `"end"`, `"fire"`, `"footstep_left"`, dialogue cues).

---

## 2. Implementation Notes (Engine-Agnostic Recommendations)

> *Note: The rules below describe clean-room engine implementation requirements rather than retail file bytes.*

1. **Triangle Winding:** Rewind strip triangles if your target renderer uses opposite handedness from CoD1.
2. **Tag Resolution & Attachments:** Resolve tags (`TAG_EYE`, `tag_weapon_right`, `tag_player`) against the **evaluated skeletal pose** after `<ENGINE_ENTITY_SET_MODEL>` and `<ENGINE_ENTITY_ATTACH>`, including tags belonging to attached sub-models (such as `TAG_EYE` on an attached head model).
3. **Parallel Animation Layers:** `<ENGINE_ANIM_CONTROL>` must keep body (`layer 0`) and facial (`layer 2`, `"animscript faceanim"`) channels independent so starting a facial clip does not restart the body clip, and vice versa.
4. **Authoritative Notetrack Cursor:** Advance notetracks using an allocation-free phase cursor `(prevPhase, nextPhase]` (inclusive on the initial frame at `0.0`), clamping excessive frame deltas to prevent infinite loop bursts, and scheduling real clip notetrack names instead of synthetic timers.
