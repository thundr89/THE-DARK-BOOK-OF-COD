# Compiled `.bsp` Format (`IBSP v59`)

Call of Duty 1 (2003, v1.5) compiles maps into `IBSP` version `59` little-endian binary files with a 33-lump directory (`{ uint32 length; uint32 offset; }`, offsets starting at byte `272`). The stock retail release contains **49 compiled `.bsp` maps** (**33 SP** + **16 MP**).

## 1. Binary Lump Directory (33 Lumps)

| Index | Lump Name | Role & Structure |
|---|---|---|
| `00` | `00_MATERIALS` | 72B/entry: `char name[64]`, `uint32 surfaceFlags`, `uint32 contentFlags`. |
| `01` | `01_LIGHTMAPS` | Static lightmap atlas pages. |
| `02` | `02_PLANES` | 16B/entry: `float normal[3]`, `float dist`. |
| `03` | `03_BRUSHSIDES` | 8B/entry: brush plane + material references. |
| `04` | `04_BRUSHES` | 4B/entry: convex collision brushes (`numSides`, `materialNum`). |
| `05` | `05_UNUSED_5` | Unused / 0 bytes across all 49 stock BSPs. |
| `06` | `06_TRIANGLESOUPS` | 16B/entry: draw surface groups (`material`, `lightmap`, vertex/index spans). |
| `07` | `07_DRAWVERTS` | 44B/entry: renderable vertices (`pos`, `normal`, `rgba`, diffuse UV, lightmap UV). |
| `08` | `08_DRAWINDICES` | 2B/entry: `uint16` triangle index buffer. |
| `09`–`10` | `CULLGROUPS` / `INDICES` | Visibility cull groups compiled from `func_cullgroup`. |
| `11`–`15` | `PORTALVERTS` / `OCCLUDERS*` | Portal geometry and occluder planes/edges/indices. |
| `16`–`19` | `AABBTREES` / `CELLS` / `PORTALS` / `CLUSTERS` | Spatial acceleration and cell/portal visibility structures. |
| `20`–`23` | `NODES` / `LEAFS` / `LEAFBRUSHES` / `LEAFSURFACES` | BSP tree nodes, leaves, and brush/surface leaf lists. |
| `24`–`26` | `COLLISIONVERTS` / `INDICES` / `BORDERS` | Patch/terrain triangle collision mesh data. |
| `27` | `27_MODELS` | 48B/entry: inline brush models (`*0` = world, `*1..*N` = `script_brushmodel` / `trigger_*`). |
| `28` | `28_VISIBILITY_OR_LGRID` | Auxiliary lightgrid/visibility data. |
| `29` | `29_ENTITIES` | ASCII key-value entity lump (`worldspawn` + all map entities, triggers, pathnodes, spawners). |
| `30` | `30_LIGHTS` | Primary/dynamic light definitions. |
| `31` | `31_VISIBILITY` | PVS (Potentially Visible Set) bitmatrix. |
| `32` | `32_LIGHTGRID` | Volumetric LightGrid samples for dynamic entities and characters. |

## 2. `worldspawn` Keys & Entity Classes (SP vs. MP)

- **Shared (SP ∩ MP) `worldspawn` keys (11):** `_color`, `ambient`, `classname`, `diffusefraction`, `minlightcolor`, `northyaw`, `suncolor`, `sundiffusecolor`, `sundirection`, `sunlight`, `sunradiosity`.
- **SP-only `worldspawn` keys (13):** `message`, `music`, `radiosityScale`, `bouncefraction`, `contrastGain`, etc.
- **MP-only `worldspawn` keys (2):** MP-specific ambient/sky overrides.
- **Entity Classes:** 15 shared classes (`worldspawn`, `script_brushmodel`, `script_model`, `script_origin`, `trigger_multiple`, `trigger_once`, `trigger_hurt`, `trigger_damage`, `trigger_use`, `misc_mg42`, `misc_turret`, `info_notnull`, `light`, `func_door`, `func_rotating`), 132 SP-only classes (`actor_*`, `node_*`, `trigger_friendlychain`, `script_vehicle`, `info_vehicle_node`, `weapon_*`, `item_*`), and 14 MP-only classes (`mp_deathmatch_spawn`, `mp_teamdeathmatch_spawn`, `mp_searchanddestroy_*`, `mp_retrieval_*`, `mp_global_intermission`).

> **Type-Conversion Bridge:** All values in `29_ENTITIES` are ASCII strings. Convert numeric keys (`script_exploder`, `script_vehiclegroup`, `script_startingposition`, `script_hillgroup`, `spawnflags`, `count`, etc.) according to [`map.md#3-official-radiantkeystxt-type-bridge`](map.md#3-official-radiantkeystxt-type-bridge) and [`../03-traps/retail-cod1-quirks.md`](../03-traps/retail-cod1-quirks.md).
