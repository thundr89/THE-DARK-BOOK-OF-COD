# Anyag `.shader` Formátum

---

## Szintaxis, Direktívák és Gyári Fájlok

**35 stock `.shader` fájl** (`scripts/`: 31, `fxshaders/`: 4), **587 shader definíció**. BSP korreláció: **142 SP BSP**, **83 MP BSP**, **61 közös (SP ∩ MP)**, 423 nem-BSP (FX, 2D HUD, UI, modellek).


## 1. CoD1 `.shader` Szintaxis és Gyári Példa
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

## 2. Shader & Stage Direktívák (Mire valók?)
| Direktíva | Réteg | Mire való |
|---|---|---|
| `surfaceparm` | Shader (top-level) | Ütközési, anyag- és fordítási flagek (`nodraw`, `nonsolid`, `playerclip`, `trans`, `sky`, `metal`, `wood`, `foliage`, stb.). |
| `cull` | Shader (top-level) | Hátsó oldal eldobása: `none`/`disable` (kétoldalas, pl. lombozat/rács), `front` vagy alapértelmezett `back`. |
| `sort` | Shader (top-level) | Átlátszó felületek rajzolási sorrendje (`portal`, `sky`, `opaque`, `banner`, `underwater`, `additive`, `nearest`). |
| `polygonoffset` | Shader (top-level) | Z-fighting megelőzése falra tett matricáknál (`decals.shader`). |
| `nomipmaps` | Shader (top-level) | Mipmap generálás tiltása (éles 2D HUD / UI textúrákhoz). |
| `nopicmip` | Shader (top-level) | `r_picmip` textúra-felbontás csökkentés figyelmen kívül hagyása (HUD/ikonok). |
| `skyparms` | Shader (top-level) | Égbolt (skybox) textúra-előtag és felhőmagasság megadása (`sky.shader`). |
| `q3map_surfacelight` | Shader (top-level) | Fényt kibocsátó felület erőssége lightmap sütéskor (`surfacelight.shader`). |
| `q3map_globaltexture` | Shader (top-level) | Globális UV vetítés (terep/égbolt). |
| `qer_editorimage` | Shader (top-level) | Csak Radiant szerkesztőben megjelenő előnézeti textúra. |
| `deformvertexes` | Shader (top-level) | Dinamikus csúcspont-deformáció (`wave`, `autosprite`, `bulge`). |
| `map` | Stage | Stage textúra-réteg (`$lightmap`, `$whiteimage` vagy textúra útvonal). |
| `clampmap` | Stage | Ismétlődés nélküli (clamped) textúra-réteg (2D/FX/decal). |
| `animmap` | Stage | Képkocka-alapú textúra-animáció `<fps> <tex1> <tex2> ...`. |
| `blendfunc` | Stage | Keverési mód (`blend` = alfa, `add` = additív fény, `filter` = szorzó lightmap, vagy explicit `GL_*`). |
| `rgbgen` | Stage | Vertex szín generálás (`identity`, `identityLighting`, `vertex`, `exactVertex`, `entity`, `wave`). |
| `alphagen` | Stage | Alfa csatorna generálás (`identity`, `vertex`, `entity`, `lightingSpecular`, `portal`, `wave`). |
| `alphafunc` | Stage | Alfa-teszt küszöb (`GT0`, `LT128`, `GE128` — éles kivágás pl. kerítés/levél). |
| `tcmod` | Stage | UV koordináta-transzformáció (`scroll`, `scale`, `rotate`, `turb`, `stretch`). |
| `tcgen` | Stage | UV koordináta-forrás (`base`, `lightmap`, `environment` tükröződés). |
| `depthwrite` | Stage | Z-puffer írás kényszerítése átlátszó/alfa-tesztelt felületnél. |
| `depthfunc` | Stage | Z-teszt függvény (`equal` második pass-nál, alapértelmezett `lequal`). |

## 3. Stock `.shader` Fájlok (35 db)
| `.shader` fájl | PAK | Definíciók | SP BSP | MP BSP |
|---|---|---:|---:|---:|
| `fxshaders/jh_fx.shader` | `pak5.pk3` | 3 | 0 | 0 |
| `fxshaders/pj_fx.shader` | `pak5.pk3` | 136 | 0 | 0 |
| `fxshaders/pj_impact.shader` | `pak5.pk3` | 27 | 0 | 0 |
| `fxshaders/weaponfx.shader` | `pak5.pk3` | 2 | 0 | 0 |
| `scripts/brad.shader` | `pak4.pk3` | 10 | 0 | 0 |
| `scripts/carride.shader` | `pak4.pk3` | 10 | 5 | 2 |
| `scripts/cloudshadow.shader` | `pak4.pk3` | 1 | 0 | 0 |
| `scripts/common.shader` | `pak4.pk3` | 45 | 33 | 24 |
| `scripts/decals.shader` | `pak9.pk3` | 9 | 0 | 6 |
| `scripts/effects.shader` | `pak4.pk3` | 4 | 1 | 0 |
| `scripts/gfx.shader` | `pak4.pk3` | 28 | 0 | 0 |
| `scripts/hood.shader` | `pak9.pk3` | 2 | 1 | 1 |
| `scripts/hud.shader` | `pak8.pk3` | 42 | 0 | 0 |
| `scripts/jeff.shader` | `pak4.pk3` | 47 | 19 | 12 |
| `scripts/nodlight.shader` | `pak4.pk3` | 8 | 7 | 1 |
| `scripts/paulj.shader` | `pak4.pk3` | 37 | 24 | 9 |
| `scripts/river_pj.shader` | `pak4.pk3` | 1 | 0 | 0 |
| `scripts/sfx.shader` | `pak4.pk3` | 23 | 2 | 0 |
| `scripts/sky.shader` | `pak9.pk3` | 51 | 24 | 15 |
| `scripts/sun.shader` | `pak4.pk3` | 8 | 0 | 0 |
| `scripts/surfacelight.shader` | `pak4.pk3` | 5 | 3 | 2 |
| `scripts/talon.shader` | `pak4.pk3` | 8 | 4 | 0 |
| `scripts/tankcountry.shader` | `pak4.pk3` | 8 | 5 | 0 |
| `scripts/tankhud.shader` | `pak4.pk3` | 3 | 0 | 0 |
| `scripts/terrain.shader` | `pak4.pk3` | 14 | 10 | 10 |
| `scripts/test.shader` | `pak4.pk3` | 4 | 1 | 0 |
| `scripts/transparents.shader` | `pak4.pk3` | 0 | 0 | 0 |
| `scripts/treeshadowtest.shader` | `pak4.pk3` | 1 | 0 | 0 |
| `scripts/truckride.shader` | `pak4.pk3` | 6 | 3 | 0 |
| `scripts/ui_hud.shader` | `pak4.pk3` | 11 | 0 | 0 |
| `scripts/ui_menus.shader` | `pak4.pk3` | 9 | 0 | 0 |
| `scripts/ui_menus_mp.shader` | `pak8.pk3` | 22 | 0 | 0 |
| `scripts/water.shader` | `pak9.pk3` | 0 | 0 | 0 |
| `scripts/weapons.shader` | `pak4.pk3` | 2 | 0 | 0 |
| `scripts/window.shader` | `pak9.pk3` | 1 | 0 | 1 |

---

## Singleplayer Shaderek

Az SP kampánypályák (`33 stock SP .bsp`) összesen **142** `.shader` definíciót hivatkoznak meg közvetlenül (`L00_MATERIALS`), amelyből **61 közös az MP-vel** és **81 kizárólag SP BSP-ben** jelenik meg. Emellett az SP használja a megosztott `fxshaders/*.shader`, UI és karakter/fegyver shadereket.

## SP-ben érintett `.shader` fájlok

| `.shader` fájl | PAK | Össz. definíció | SP BSP találat | MP BSP átfedés |
|---|---|---:|---:|---:|
| `fxshaders/jh_fx.shader` | `pak5.pk3` | 3 | 0 | 0 |
| `fxshaders/pj_fx.shader` | `pak5.pk3` | 136 | 0 | 0 |
| `fxshaders/pj_impact.shader` | `pak5.pk3` | 27 | 0 | 0 |
| `fxshaders/weaponfx.shader` | `pak5.pk3` | 2 | 0 | 0 |
| `scripts/carride.shader` | `pak4.pk3` | 10 | 5 | 2 |
| `scripts/common.shader` | `pak4.pk3` | 45 | 33 | 24 |
| `scripts/effects.shader` | `pak4.pk3` | 4 | 1 | 0 |
| `scripts/gfx.shader` | `pak4.pk3` | 28 | 0 | 0 |
| `scripts/hood.shader` | `pak9.pk3` | 2 | 1 | 1 |
| `scripts/hud.shader` | `pak8.pk3` | 42 | 0 | 0 |
| `scripts/jeff.shader` | `pak4.pk3` | 47 | 19 | 12 |
| `scripts/nodlight.shader` | `pak4.pk3` | 8 | 7 | 1 |
| `scripts/paulj.shader` | `pak4.pk3` | 37 | 24 | 9 |
| `scripts/sfx.shader` | `pak4.pk3` | 23 | 2 | 0 |
| `scripts/sky.shader` | `pak9.pk3` | 51 | 24 | 15 |
| `scripts/surfacelight.shader` | `pak4.pk3` | 5 | 3 | 2 |
| `scripts/talon.shader` | `pak4.pk3` | 8 | 4 | 0 |
| `scripts/tankcountry.shader` | `pak4.pk3` | 8 | 5 | 0 |
| `scripts/tankhud.shader` | `pak4.pk3` | 3 | 0 | 0 |
| `scripts/terrain.shader` | `pak4.pk3` | 14 | 10 | 10 |
| `scripts/test.shader` | `pak4.pk3` | 4 | 1 | 0 |
| `scripts/truckride.shader` | `pak4.pk3` | 6 | 3 | 0 |
| `scripts/ui_hud.shader` | `pak4.pk3` | 11 | 0 | 0 |
| `scripts/ui_menus.shader` | `pak4.pk3` | 9 | 0 | 0 |
| `scripts/ui_menus_mp.shader` | `pak8.pk3` | 22 | 0 | 0 |

---

## Multiplayer Shaderek

Az MP pályák (`16 stock MP .bsp`) összesen **83** `.shader` definíciót hivatkoznak meg közvetlenül (`L00_MATERIALS`), amelyből **61 közös az SP-vel** és **22 kizárólag MP BSP-ben** jelenik meg. Emellett az MP is használja a megosztott `fxshaders/*.shader`, UI és HUD shadereket.

## MP-ben érintett `.shader` fájlok

| `.shader` fájl | PAK | Össz. definíció | MP BSP találat | SP BSP átfedés |
|---|---|---:|---:|---:|
| `fxshaders/jh_fx.shader` | `pak5.pk3` | 3 | 0 | 0 |
| `fxshaders/pj_fx.shader` | `pak5.pk3` | 136 | 0 | 0 |
| `fxshaders/pj_impact.shader` | `pak5.pk3` | 27 | 0 | 0 |
| `fxshaders/weaponfx.shader` | `pak5.pk3` | 2 | 0 | 0 |
| `scripts/carride.shader` | `pak4.pk3` | 10 | 2 | 5 |
| `scripts/common.shader` | `pak4.pk3` | 45 | 24 | 33 |
| `scripts/decals.shader` | `pak9.pk3` | 9 | 6 | 0 |
| `scripts/gfx.shader` | `pak4.pk3` | 28 | 0 | 0 |
| `scripts/hood.shader` | `pak9.pk3` | 2 | 1 | 1 |
| `scripts/hud.shader` | `pak8.pk3` | 42 | 0 | 0 |
| `scripts/jeff.shader` | `pak4.pk3` | 47 | 12 | 19 |
| `scripts/nodlight.shader` | `pak4.pk3` | 8 | 1 | 7 |
| `scripts/paulj.shader` | `pak4.pk3` | 37 | 9 | 24 |
| `scripts/sky.shader` | `pak9.pk3` | 51 | 15 | 24 |
| `scripts/surfacelight.shader` | `pak4.pk3` | 5 | 2 | 3 |
| `scripts/tankhud.shader` | `pak4.pk3` | 3 | 0 | 0 |
| `scripts/terrain.shader` | `pak4.pk3` | 14 | 10 | 10 |
| `scripts/ui_hud.shader` | `pak4.pk3` | 11 | 0 | 0 |
| `scripts/ui_menus.shader` | `pak4.pk3` | 9 | 0 | 0 |
| `scripts/ui_menus_mp.shader` | `pak8.pk3` | 22 | 0 | 0 |
| `scripts/window.shader` | `pak9.pk3` | 1 | 1 | 0 |
