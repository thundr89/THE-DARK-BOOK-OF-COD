# Material `.shader` Format

Call of Duty 1 ships **35 stock `.shader` files** (`scripts/`: 31, `fxshaders/`: 4) containing **587 shader definitions** (142 used in SP BSPs, 83 in MP BSPs, 61 shared SP ∩ MP, and 423 used by FX, 2D HUD, UI, and models).

## 1. Syntax & Stock Example
```text
gfx/hud/hud@health_bar
{
    nomipmaps
    nopicmip
    {
        map gfx/hud/hud@health_bar.tga
        blendFunc blend
        rgbGen vertex
    }
}
```

## 2. Top-Level & Stage Directives

| Directive | Scope | Parameters / Purpose |
|---|---|---|
| `surfaceparm` | Top-level | Collision/material/compile flags (`nodraw`, `nonsolid`, `playerclip`, `monsterclip`, `trans`, `sky`, `metal`, `wood`, `foliage`, etc.). |
| `cull` | Top-level | Face culling: `none`/`disable` (two-sided), `front`, or default `back`. |
| `sort` | Top-level | Transparency draw order (`portal`, `sky`, `opaque`, `banner`, `underwater`, `additive`, `nearest`). |
| `polygonoffset` | Top-level | Depth bias for wall decals (`decals.shader`). |
| `nomipmaps` / `nopicmip` | Top-level | Disables mipmaps / ignores `r_picmip` downscaling (2D HUD/UI sharpness). |
| `skyparms` | Top-level | Skybox texture prefix and cloud height (`sky.shader`). |
| `q3map_surfacelight` / `q3map_globaltexture` | Top-level | Lightmap emission intensity / global UV projection. |
| `deformvertexes` | Top-level | Vertex deformation (`wave`, `autosprite`, `bulge`). |
| `map` / `clampmap` / `animmap` | Stage | Base texture (`$lightmap`, `$whiteimage`, path), clamped texture, or frame-animated texture list `<fps> <tex1> ...`. |
| `blendfunc` | Stage | Blend mode (`blend`, `add`, `filter`, or explicit `GL_*` factors). |
| `rgbgen` / `alphagen` | Stage | Vertex color/alpha generation (`identity`, `identityLighting`, `vertex`, `exactVertex`, `entity`, `wave`, `portal`). |
| `alphafunc` | Stage | Alpha-test cutoff (`GT0`, `LT128`, `GE128`). |
| `tcmod` / `tcgen` | Stage | UV transforms (`scroll`, `scale`, `rotate`, `turb`, `stretch`) and sources (`base`, `lightmap`, `environment`). |
| `depthwrite` / `depthfunc` | Stage | Forces Z-write on alpha-tested surfaces / sets Z-test (`equal`, `lequal`). |
