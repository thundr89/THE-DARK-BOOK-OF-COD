# Radiant `.map` Source Format & Official `radiant/keys.txt`

Separated from compiled [`.bsp` files](bsp.md), Radiant `.map` files are ASCII authoring sources used to build brushes, curves, terrain patches, and collision maps.

## 1. Source Provenance (Kept Strictly Separate)
1. **Stock `pak*.pk3` Collision Maps (`collmaps/*.map`, 473 files):** Verified directly inside retail archives (`pak*.pk3`); define simplified collision hulls for static props using `common/clip_nosight_*` shaders.
2. **Separately Distributed Radiant Editor Sources:** Full authoring `.map` files demonstrate manual `brush`, `patchDef5`, and `patchTerrainDef3` syntax, plus editor-only grouping entities (`func_group`, `func_cullgroup`).
3. **Additional Verification:** Primitive and entity parsing was also cross-checked against additional custom `.map` samples.

## 2. The 3 CoD1 `.map` Primitives

1. **`brush`** — Convex plane intersection, 3 control points + material + 9 numeric fields (`uOff vOff rot uScale vScale contentFlags surfaceFlags value lmScale`):
```text
{
  ( 344 -88 144 ) ( 328 -88 144 ) ( 328 -96 144 ) common/caulk 0 0 0 0.25 0.25 0 0 0 0
}
```
2. **`patchDef5`** — CoD1 quadratic Bezier patch with 10-field vertices (`x y z u v R G B A flags`):
```text
{
  patchDef5
  {
    industrial/concrete@fctry_concfloor1
    ( 3 3 134217732 0 0 0 4 )
    (
      ( ( 288 -96 136 0 0.125 255 255 255 255 0 ) ... )
    )
  }
}
```
3. **`patchTerrainDef3`** — CoD1 terrain/vertex-blended mesh grid using the same 10-field `( x y z u v R G B A flags )` control points where `A` drives texture blending.

### Editor-Only Entities & Common Tool Shaders
- `func_group` merges into `worldspawn` (`*0`) during BSP compile; `func_cullgroup` compiles into `09_CULLGROUPS` / `10_CULLGROUPINDICES`.
- Common tool shaders: `common/caulk`, `common/clip`, `common/clip_nosight`, `common/clip_nosight_metal`, `common/clip_nosight_wood`, `common/clip_foliage`, `common/clip_missile`, `common/clip_player`, `common/clip_monster` (AI-blocking), `common/portal`, `common/hint`, `common/skip`, `common/nodraw`, `common/origin`, `common/ladder`, `common/mantle`, `common/lightgrid`, `common/shadowcaster`.

## 3. Official `radiant/keys.txt` Type Bridge

Source: `pak4.pk3` -> `radiant/keys.txt` (**113 keys**: **14 `float`**, **56 `int`**, **43 `string`**).

> **Why this matters:** In compiled `.bsp` `29_ENTITIES`, every value is stored as text. The engine converts entity fields into GSC `int`, `float`, or `string` values using `radiant/keys.txt` and runtime conventions (e.g., `script_exploder`, `script_vehiclegroup`, `script_startingposition`, `script_hillgroup` must be integers, whereas `script_namenumber` may be compared as a string). See [`../03-traps/retail-cod1-quirks.md`](../03-traps/retail-cod1-quirks.md).
