# Fordított `.bsp` Formátum (`IBSP v59`)

---

## Áttekintés és Közös (SP ∩ MP)

---

## 1. CoD1 IBSP v59 Bináris Lump Térkép (33 lump)

Fejléc: `magic = "IBSP"`, `version = 59`, majd 33 db `{ uint32 length; uint32 offset; }` (`offset` 272 bájtnál indul). Összesen **49 stock `.bsp`** (33 SP = 465,3 MB; 16 MP = 218,6 MB).

| Index | Lump név | SP (33 BSP) | MP (16 BSP) | Mire való (struktúra) |
|---|---|---:|---:|---|
| `00` | `00_MATERIALS` | 0.42 MB | 0.22 MB | 72B/elem: `char name[64]`, `uint32 surfaceFlags`, `uint32 contentFlags` — anyag/shader tábla. |
| `01` | `01_LIGHTMAPS` | 222.75 MB | 99.00 MB | Statikus fénytérkép (lightmap) atlasz oldalak. |
| `02` | `02_PLANES` | 8.46 MB | 3.14 MB | 16B/elem: `float normal[3]`, `float dist` — BSP és brush sík-egyenletek. |
| `03` | `03_BRUSHSIDES` | 11.87 MB | 5.40 MB | 8B/elem: brush oldalsíkok és anyag-hivatkozásaik. |
| `04` | `04_BRUSHES` | 0.60 MB | 0.30 MB | 4B/elem: konvex ütközési brushok (`numSides`, `materialNum`). |
| `05` | `05_UNUSED_5` | 0.00 MB | 0.00 MB | Használaton kívüli / fenntartott (0 bájt minden stock CoD1 BSP-ben). |
| `06` | `06_TRIANGLESOUPS` | 0.80 MB | 0.40 MB | 16B/elem: renderelhető háromszög-csoportok (`material`, `lightmap`, vertex/index tartomány). |
| `07` | `07_DRAWVERTS` | 99.01 MB | 46.99 MB | 44B/elem: renderelhető csúcspontok (pozíció, normál, RGBA szín, diffuse + lightmap UV). |
| `08` | `08_DRAWINDICES` | 9.68 MB | 4.65 MB | 2B/elem: `uint16` háromszög index-puffer. |
| `09` | `09_CULLGROUPS` | 0.09 MB | 0.04 MB | 32B/elem: `func_cullgroup`-ból fordított láthatósági cull csoportok. |
| `10` | `10_CULLGROUPINDICES` | 0.01 MB | 0.01 MB | 4B/elem: cull csoport indexek. |
| `11` | `11_PORTALVERTS` | 0.15 MB | 0.16 MB | 12B/elem: portál geometria csúcspontjai (`float[3]`). |
| `12` | `12_OCCLUDERS` | 0.00 MB | 0.00 MB | Láthatósági takaró (occluder) definíciók. |
| `13` | `13_OCCLUDERPLANES` | 0.00 MB | 0.00 MB | Occluder síkok. |
| `14` | `14_OCCLUDEREDGES` | 0.00 MB | 0.01 MB | Occluder élek. |
| `15` | `15_OCCLUDERINDICES` | 0.00 MB | 0.00 MB | Occluder indexek. |
| `16` | `16_AABBTREES` | 0.08 MB | 0.04 MB | 12B/elem: AABB gyorsító fák a cellákon belüli felületekhez. |
| `17` | `17_CELLS` | 0.03 MB | 0.02 MB | 52B/elem: portálokkal elválasztott térbeli cellák. |
| `18` | `18_PORTALS` | 0.05 MB | 0.05 MB | 16B/elem: cellák közötti láthatósági portálok. |
| `19` | `19_CLUSTERS` | 0.04 MB | 0.02 MB | PVS klaszter-leírók. |
| `20` | `20_NODES` | 1.97 MB | 1.26 MB | 36B/elem: BSP elválasztó fa belső csomópontjai. |
| `21` | `21_LEAFS` | 2.10 MB | 1.27 MB | 36B/elem: BSP fa levelek (brush és felület tartományokkal). |
| `22` | `22_LEAFBRUSHES` | 1.21 MB | 0.63 MB | 4B/elem: levélhez tartozó brush indexek. |
| `23` | `23_LEAFSURFACES` | 0.34 MB | 0.10 MB | 4B/elem: levélhez tartozó felület indexek. |
| `24` | `24_COLLISIONVERTS` | 0.57 MB | 0.17 MB | Patch/terep háromszög-ütközési (collision) csúcspontok. |
| `25` | `25_COLLISIONINDICES` | 5.70 MB | 2.05 MB | Patch/terep ütközési indexek. |
| `26` | `26_COLLISIONBORDERS` | 1.66 MB | 0.71 MB | Ütközési határoló élek (collision borders). |
| `27` | `27_MODELS` | 0.18 MB | 0.01 MB | 48B/elem: inline brush-modellek (`*0` = világ, `*1..*N` = `script_brushmodel` / `trigger_*`). |
| `28` | `28_VISIBILITY_OR_LGRID` | 7.28 MB | 2.24 MB | Térfogati fényrács / láthatósági segédadat. |
| `29` | `29_ENTITIES` | 8.63 MB | 1.68 MB | ASCII szöveges entitás-lump (`worldspawn` + összes pálya-entitás kulcs-érték párja). |
| `30` | `30_LIGHTS` | 0.10 MB | 0.04 MB | Elsődleges/dinamikus fényforrás definíciók. |
| `31` | `31_VISIBILITY` | 3.50 MB | 0.00 MB | PVS (Potentially Visible Set) láthatósági bitmátrix. |
| `32` | `32_LIGHTGRID` | 78.00 MB | 48.00 MB | Volumetrikus LightGrid minták (dinamikus modellek / karakterek megvilágításához). |

---

## 2. Közös (SP ∩ MP) `worldspawn` Kulcsok (11 db)

> A deduplikáció miatt ez a 11 közös kulcs kizárólag itt szerepel; az SP/MP dokumentumok csak a saját specifikus kulcsaikat részletezik.

| `worldspawn` kulcs | SP / MP pályák | Mire való | Gyári mintaértékek |
|---|---:|---|---|
| `_color` | 24/33 · 16/16 | Környezeti (`ambient`) fény RGB színe (`0..1` vagy `0..255`). | `.75 .84 1`, `1.000000 0.980392 0.925490`, `.94 .94 1` |
| `ambient` | 21/33 · 16/16 | Alap környezeti megvilágítás erőssége (árnyékos területek fényessége). | `0.18`, `.2`, `.1` |
| `diffusefraction` | 25/33 · 15/16 | A napfény diffúz (szórt) komponensének aránya. | `0.6`, `0.45`, `.3` |
| `minlightcolor` | 6/33 · 2/16 | Minimális fény RGB színe. | `.75 .84 1`, `1 1 1`, `.72 .82 .9` |
| `northyaw` | 5/33 · 7/16 | Az északi irány yaw szöge fokban (iránytű tájolásához). | `90`, `270`, `180` |
| `spawnflags` | 10/33 · 1/16 | Bitmaszk opciók a `worldspawn` entitáshoz. | `0`, `16` |
| `suncolor` | 27/33 · 16/16 | A direkt napfény RGB színe. | `1 .73 .42`, `33 43 53`, `1.0 0.82 0.54` |
| `sundiffusecolor` | 26/33 · 14/16 | Az égbolt / szórt napfény RGB színe. | `.75 .84 1`, `14 21 32`, `.90 .90 1` |
| `sundirection` | 27/33 · 16/16 | A nap beesési iránya Euler szögekben `(pitch yaw roll)`. | `-45 330 0`, `-45 210 0`, `-25 20.7541 -14.469` |
| `sunfiffusecolor` | 1/33 · 1/16 | Gyári elírás (`sundiffusecolor` helyett) több retail pályán — a motor/fordító tolerálja. | `0.962963 0.984127 1.000000`, `0.94 0.96 1.000000` |
| `sunlight` | 27/33 · 15/16 | A direkt napfény intenzitása (fényerő szorzó). | `1.3`, `1.5`, `1.9` |

---

## 3. Közös (SP ∩ MP) Entitás `classname`-ek (15 db)

> Ez a 15 közös osztály mind az SP, mind az MP `.bsp` fájlokban szerepel; az SP/MP dokumentumok csak a saját specifikus osztályaikat részletezik.

| `classname` | SP / MP példány | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `corona` | 421 / 264 | Pont | Fényudvar (lens flare / corona) sprite pontfényforrásokhoz. | `origin`, `scale`, `zcutoff`, `zfadeout`, `angles` |
| `info_notnull` | 72 / 1 | Pont | Futásidőben is megmaradó üres célpont-entitás (GSC `getent`-tel lekérdezhető). | `origin`, `targetname` |
| `info_null` | 227 / 62 | Pont | Csak fordítási idejű célpont (pl. reflektor irányához); futásidőben törlődik. | `origin`, `targetname`, `angles` |
| `info_player_start` | 33 / 15 | Pont | Alapértelmezett játékos kezdőpont (SP fő spawn; MP-ben fallback kamera/spawn). | `origin`, `angles` |
| `light` | 1,397 / 626 | Pont | Statikus/dinamikus pontfényforrás (lightmap sütéshez és `L30_LIGHTS` lumpba). | `origin`, `light`, `overbrightshift`, `_color`, `spawnflags` |
| `misc_mg42` | 67 / 23 | Pont | Használható géppuska / turret entitás (játékos és SP AI által is kezelhető; `weaponinfo` + aim-ívek). | `weaponinfo`, `origin`, `angles`, `model`, `export` |
| `misc_model` | 25,411 / 7,770 | Pont | Statikus díszítő XModel (fordításkor a hozzá tartozó `collmaps/*.map` brushai beolvadnak az ütközésbe). | `origin`, `model`, `lightingprecalc`, `angles`, `modelscale_vec` |
| `script_brushmodel` | 1,066 / 38 | Brush (`*N`) | GSC-ből mozgatható, elrejthető vagy ütközésében kapcsolható inline brush-modell (`*N`, pl. ajtó, exploder, barikád). | `model`, `script_gameobjectname`, `targetname`, `script_exploder`, `spawnflags` |
| `script_model` | 1,216 / 313 | Pont | GSC-ből vezérelhető dinamikus XModel entitás (jármű-rész, bomba, zászló, szkriptelt prop). | `origin`, `model`, `angles`, `script_exploder`, `script_gameobjectname` |
| `script_origin` | 1,777 / 60 | Pont | Láthatatlan 3D horgonypont (`origin`/`angles`) GSC FX-ekhez, hangokhoz, mozgás-célpontokhoz és `linkto()` szülőnek. | `origin`, `targetname`, `angles`, `target` |
| `trigger_hurt` | 22 / 30 | Brush (`*N`) | Sebzést okozó brush-zóna (aknamező, tűz, vízbe esés, pálya alatti halálzóna). | `dmg`, `model`, `spawnflags` |
| `trigger_lookat` | 5 / 14 | Brush (`*N`) | Akkor küld `trigger` értesítést, ha a játékos a zónára/pontra néz. | `script_gameobjectname`, `targetname`, `origin`, `model` |
| `trigger_multiple` | 1,883 / 145 | Brush (`*N`) | Többször kiváltható brush-trigger (`waittill("trigger", other)` — zónák, ajtók, események). | `targetname`, `model`, `script_gameobjectname`, `origin`, `target` |
| `trigger_use` | 123 / 19 | Brush (`*N`) | Használat gombbal (`+activate`, F) aktiválható trigger (`setHintString`, bomba, objektum, kapcsoló). | `targetname`, `script_gameobjectname`, `origin`, `model` |
| `worldspawn` | 33 / 16 | Pont | A pálya gyökérentitása (`*0`); tartalmazza a statikus világ-brushokat és a globális fény/iránytű beállításokat. | `sundirection`, `suncolor`, `ambient`, `_color`, `diffusefraction` |

---

## Singleplayer `.bsp` Specifikumok

## 1. Stock SP `.bsp` Kampánypályák (33 db)
| BSP fájl | PAK | Méret (MB) | Materials | Brushes | DrawVerts | Inline `*models` | Entitások (Brush / Pont) |
|---|---|---:|---:|---:|---:|---:|---:|
| `maps/airfield.bsp` | `pak4.pk3` | 18.52 | 169 | 3,340 | 50,186 | 114 | 2,178 (113 / 2064) |
| `maps/allied_start.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |
| `maps/berlin.bsp` | `pak4.pk3` | 23.20 | 237 | 8,269 | 131,907 | 76 | 1,732 (75 / 1656) |
| `maps/brecourt.bsp` | `pak4.pk3` | 14.81 | 164 | 6,697 | 68,951 | 177 | 5,343 (176 / 5166) |
| `maps/burnville.bsp` | `pak4.pk3` | 12.95 | 404 | 5,381 | 82,665 | 428 | 2,958 (427 / 2530) |
| `maps/carride.bsp` | `pak4.pk3` | 20.97 | 266 | 8,008 | 178,790 | 329 | 2,595 (328 / 2266) |
| `maps/chateau.bsp` | `pak4.pk3` | 17.27 | 242 | 8,475 | 102,572 | 144 | 3,972 (143 / 3828) |
| `maps/credits.bsp` | `pak4.pk3` | 9.72 | 218 | 2,058 | 22,571 | 32 | 1,603 (31 / 1571) |
| `maps/dam.bsp` | `pak4.pk3` | 25.54 | 284 | 4,786 | 131,841 | 151 | 2,377 (150 / 2226) |
| `maps/dawnville.bsp` | `pak4.pk3` | 15.13 | 338 | 4,689 | 90,894 | 140 | 2,638 (139 / 2498) |
| `maps/factory.bsp` | `pak4.pk3` | 13.99 | 280 | 7,005 | 113,316 | 124 | 2,070 (123 / 1946) |
| `maps/hurtgen.bsp` | `pak4.pk3` | 13.17 | 124 | 4,213 | 50,336 | 121 | 4,005 (120 / 3884) |
| `maps/pathfinder.bsp` | `pak4.pk3` | 11.96 | 237 | 4,109 | 50,960 | 183 | 4,480 (182 / 4297) |
| `maps/pavlov.bsp` | `pak4.pk3` | 16.20 | 239 | 7,803 | 94,863 | 150 | 2,073 (149 / 1923) |
| `maps/pegasusday.bsp` | `pak4.pk3` | 12.88 | 202 | 3,330 | 36,709 | 58 | 2,619 (57 / 2561) |
| `maps/pegasusnight.bsp` | `pak4.pk3` | 13.95 | 205 | 3,108 | 34,777 | 23 | 1,715 (22 / 1692) |
| `maps/powcamp.bsp` | `pak4.pk3` | 19.87 | 225 | 10,568 | 125,474 | 117 | 2,517 (116 / 2400) |
| `maps/railyard.bsp` | `pak4.pk3` | 13.63 | 274 | 4,786 | 67,011 | 52 | 1,053 (51 / 1001) |
| `maps/redsquare.bsp` | `pak4.pk3` | 20.94 | 301 | 11,789 | 131,586 | 84 | 2,363 (83 / 2279) |
| `maps/rocket.bsp` | `pak4.pk3` | 16.47 | 198 | 6,341 | 104,222 | 145 | 5,064 (144 / 4919) |
| `maps/ru_stalingrad.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |
| `maps/sewer.bsp` | `pak4.pk3` | 13.59 | 283 | 5,572 | 117,476 | 69 | 1,459 (68 / 1390) |
| `maps/ship.bsp` | `pak4.pk3` | 16.89 | 247 | 8,260 | 132,746 | 129 | 1,806 (128 / 1677) |
| `maps/stalingrad.bsp` | `pak4.pk3` | 21.05 | 161 | 2,555 | 39,751 | 129 | 2,586 (128 / 2457) |
| `maps/tankdrivecountry.bsp` | `pak4.pk3` | 21.70 | 131 | 1,879 | 30,225 | 413 | 2,905 (412 / 2492) |
| `maps/tankdrivetown.bsp` | `pak4.pk3` | 24.20 | 176 | 8,812 | 104,296 | 241 | 2,543 (240 / 2302) |
| `maps/training.bsp` | `pak4.pk3` | 17.58 | 129 | 3,891 | 97,114 | 59 | 733 (58 / 674) |
| `maps/trainstation.bsp` | `pak4.pk3` | 18.87 | 243 | 8,811 | 108,659 | 64 | 1,586 (63 / 1522) |
| `maps/truckride.bsp` | `pak4.pk3` | 20.25 | 61 | 2,480 | 59,459 | 193 | 3,949 (192 / 3756) |
| `maps/uk_6ab.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |
| `maps/uk_sas.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |
| `maps/us_intro.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |
| `maps/us_mid.bsp` | `pak4.pk3` | 0.00 | 2 | 12 | 24 | 1 | 2 (0 / 1) |

---

## 2. SP-only `worldspawn` Kulcsok (13 db)
> A 11 közös (SP ∩ MP) `worldspawn` kulcs: fenti áttekintő.

| `worldspawn` kulcs | Pályák | Mire való | Gyári mintaértékek |
|---|---:|---|---|
| `minlight` | 3 / 33 | Minimális fényszint (SP világítási küszöb). | `.20`, `0.2`, `.1` |
| `minlightcolorold` | 1 / 33 | Korábbi világítási verzió visszamaradt `minlightcolor` értéke. | `0.95 0.95 1.000000` |
| `minlightold` | 1 / 33 | Korábbi világítási verzió visszamaradt `minlight` értéke. | `.16` |
| `old_diffusefraction` | 1 / 33 | Korábbi fordításból maradt `diffusefraction` érték. | `.2` |
| `script_fixbasepose` | 1 / 33 | SP szkript flag bizonyos pályák alap-póz javításához. | `1` |
| `script_fxid` | 1 / 33 | Worldspawn-ra kötött alap FX azonosító. | `wall brick` |
| `script_killspawner` | 1 / 33 | SP spawner-leállító azonosító. | `1` |
| `script_noteworthy` | 1 / 33 | Szkript által olvasott speciális jelölő (`worldspawn.script_noteworthy`). | `skidon` |
| `script_scatter` | 1 / 33 | SP szkript szórás/eloszlás paraméter. | `11` |
| `script_startstance` | 1 / 33 | A játékos kezdő testhelyzete a pálya elején (pl. `prone`). | `prone` |
| `suncolor255` | 2 / 33 | Napfény szín 0–255 tartományban (SP segédkulcs). | `255 209 137` |
| `suncolortreepaint` | 1 / 33 | Fák/lombozat színezéséhez használt napfény RGB érték. | `252 250 219` |
| `targetname` | 1 / 33 | Szkriptből hivatkozható név. | `auto787` |

---

## 3. SP-only Entitás `classname`-ek (132 db)
> A 15 közös (SP ∩ MP) `classname`: fenti áttekintő.

### Információs & Spawn Pontok (`info_*`) (1)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `info_grenade_hint` | 541 | Pont | Pálya-entitás (kulcsai a `L29_ENTITIES` lumpból olvashatók). | `origin`, `angles`, `_color` |

### Modellek, Lövegek & Fények (1)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `misc_turret` | 24 | Pont | SP telepített löveg / légvédelmi ágyú entitás. | `weaponinfo`, `model`, `origin`, `angles`, `targetname` |

### SP AI Actor Spawner-ek (`actor_*`) (90)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `actor_axis_wehrmacht_soldier_mp40` | 269 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `spawnflags`, `targetname`, `angles` |
| `actor_axis_wehrmacht_soldier_kar98k` | 225 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `spawnflags`, `targetname`, `export` |
| `actor_ally_russianarmy_recruit_mosin` | 116 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_recruit_mosin.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `origin`, `spawnflags`, `targetname` |
| `actor_axis_fallschirmjager_soldier_kar98k` | 104 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `model`, `spawnflags`, `origin`, `export`, `angles` |
| `actor_axis_wehrmacht_clean_soldier_kar98k` | 100 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `export` |
| `actor_axis_fallschirmjager_soldier_mp40` | 99 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `spawnflags`, `origin`, `export`, `targetname` |
| `actor_axis_snow_waffen_soldier_kar98k` | 98 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `angles` |
| `actor_axis_snow_wehrmacht_soldier_kar98k` | 76 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `angles` |
| `actor_ally_airborne_garand_82nd` | 75 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_garand_82nd.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `model`, `export`, `targetname` |
| `actor_ally_russianarmy_mosin` | 58 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_mosin.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `export`, `spawnflags`, `angles` |
| `actor_axis_snow_waffen_soldier_mp40` | 54 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `spawnflags`, `export`, `target` |
| `actor_axis_snow_wehrmacht_soldier_mp40` | 52 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `export`, `spawnflags`, `targetname` |
| `actor_axis_waffen_soldier_mp40` | 47 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `spawnflags`, `origin`, `export`, `angles` |
| `actor_axis_wehrmacht_nco_mp40` | 45 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_nco_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `model`, `export`, `angles` |
| `actor_ally_russianarmy_snow_mosin` | 39 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_snow_mosin.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `model`, `spawnflags`, `target` |
| `actor_ally_airborne_garand` | 38 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_garand.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `model`, `targetname`, `target` |
| `actor_axis_kriegsmarine_soldier_mp40` | 38 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_kriegsmarine_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `angles`, `model`, `origin`, `export`, `target` |
| `actor_ally_russianarmy_snow_ppsh` | 30 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_snow_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `model`, `export`, `spawnflags` |
| `actor_axis_wehrmacht_clean_soldier_mp40` | 29 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `export`, `targetname`, `spawnflags` |
| `actor_axis_snow_waffen_soldier_panzerfaust` | 27 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_panzerfaust.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `export`, `model`, `targetname` |
| `actor_axis_waffen_soldier_kar98k` | 26 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `model`, `export`, `origin`, `script_moveoverride` |
| `actor_ally_russianarmy_ppsh` | 22 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `targetname`, `export`, `spawnflags` |
| `actor_ally_airborne_thompson_82nd` | 20 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_thompson_82nd.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `spawnflags`, `model`, `targetname` |
| `actor_axis_snow_waffen_soldier_stg44` | 20 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `angles` |
| `actor_ally_britishairborne_sten` | 19 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_britishairborne_sten.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `origin`, `targetname`, `target` |
| `actor_axis_snow_waffen_nco_mp40` | 19 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_nco_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `script_grenades` |
| `actor_axis_waffen_soldier_stg44` | 19 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `spawnflags`, `export`, `targetname` |
| `actor_ally_britishairborne_enfield` | 18 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_britishairborne_enfield.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `angles`, `origin`, `targetname` |
| `actor_axis_snow_wehrmacht_soldier_stg44` | 17 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `model`, `origin`, `export`, `angles`, `spawnflags` |
| `actor_axis_wehrmacht_soldier_stg44` | 17 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `origin`, `spawnflags`, `targetname` |
| `actor_axis_fallschirmjager_soldiergrey_kar98k` | 16 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldiergrey_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `export`, `model`, `angles` |
| `actor_axis_wehrmacht_soldier_mg42` | 16 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `origin`, `angles`, `spawnflags`, `model` |
| `actor_ally_airborne_thompson` | 12 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_thompson.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `angles`, `origin`, `targetname` |
| `actor_axis_fallschirmjager_soldiergrey_mp40` | 12 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldiergrey_mp40.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `origin`, `spawnflags`, `count` |
| `actor_axis_wehrmacht_clean_nco_mp40` | 10 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_nco_mp40.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `origin`, `model`, `export`, `target` |
| `actor_ally_british_commando_bren` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_commando_bren.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `spawnflags`, `origin`, `script_friendname` |
| `actor_axis_kriegsmarine_soldier_kar98k` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_kriegsmarine_soldier_kar98k.gsc` (`precache()`/`main()`) hozza létre. | `count`, `origin`, `spawnflags`, `export`, `model` |
| `actor_axis_snow_wehrmacht_nco_mp40` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_nco_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `export`, `model`, `script_grenades` |
| `actor_axis_waffen_officer_mp40` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `export`, `spawnflags`, `targetname` |
| `actor_axis_wehrmacht_clean_officer_mp40` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `target`, `model`, `angles`, `spawnflags`, `targetname` |
| `actor_axis_wehrmacht_officer_mp40` | 9 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `export`, `origin`, `model`, `targetname`, `spawnflags` |
| `actor_ally_airborne_carbine_82nd` | 8 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_carbine_82nd.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `model`, `export`, `angles` |
| `actor_ally_russianarmy_commissar_ppsh` | 8 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_commissar_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `targetname`, `origin`, `angles`, `export`, `model` |
| `actor_ally_russianarmy_sniper` | 8 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_sniper.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `origin`, `export`, `model`, `spawnflags` |
| `actor_axis_snow_wehrmacht_officer_mp40` | 8 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `target`, `spawnflags`, `targetname`, `origin`, `export`, `model` |
| `actor_axis_waffen_soldier_panzerfaust` | 8 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_panzerfaust.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `angles`, `modelscale`, `spawnflags` |
| `actor_ally_britishairborne_bren` | 7 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_britishairborne_bren.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `export`, `model`, `target` |
| `actor_axis_fallschirmjager_officer_mp40` | 7 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `model`, `targetname`, `export` |
| `actor_axis_snow_waffen_soldier_kar98k_pavlovsniper` | 7 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_kar98k_pavlovsniper.gsc` (`precache()`/`main()`) hozza létre. | `script_namenumber`, `model`, `export`, `angles`, `script_commonname` |
| `actor_axis_snow_wehrmacht_soldier_mg42` | 7 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `targetname`, `model`, `export`, `angles` |
| `actor_axis_waffen_nco_mp40` | 7 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_nco_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `export`, `angles` |
| `actor_ally_airborne_bar_82nd` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_bar_82nd.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `spawnflags`, `model`, `script_moveoverride` |
| `actor_ally_airborne_officer_thompson` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_officer_thompson.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `targetname`, `angles`, `export`, `model` |
| `actor_ally_british_commando_enfield` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_commando_enfield.gsc` (`precache()`/`main()`) hozza létre. | `script_moveoverride`, `script_squadname`, `count`, `angles`, `spawnflags`, `origin` |
| `actor_axis_fallschirmjager_soldier_fg42` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldier_fg42.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `spawnflags`, `model`, `targetname` |
| `actor_axis_fallschirmjager_soldier_mg42` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `spawnflags`, `model`, `target` |
| `actor_axis_fallschirmjager_soldiergrey_stg44` | 6 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldiergrey_stg44.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `angles`, `spawnflags`, `export`, `model` |
| `actor_ally_airborne_bar` | 5 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_bar.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `spawnflags`, `origin`, `angles`, `export`, `model` |
| `actor_ally_british_commando_sten` | 5 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_commando_sten.gsc` (`precache()`/`main()`) hozza létre. | `script_moveoverride`, `script_squadname`, `count`, `angles`, `origin`, `spawnflags` |
| `actor_axis_waffen_clean_soldier_mp40` | 5 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_clean_soldier_mp40.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `targetname`, `origin`, `angles`, `model` |
| `actor_ally_russianarmy_snow_nco_ppsh` | 4 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_snow_nco_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `target`, `export`, `model`, `targetname` |
| `actor_axis_kriegsmarine_officer` | 4 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_kriegsmarine_officer.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `targetname`, `model`, `angles`, `export` |
| `actor_ally_airborne_carbine` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_carbine.gsc` (`precache()`/`main()`) hozza létre. | `angles`, `model`, `export`, `spawnflags`, `origin` |
| `actor_ally_airborne_snow_garand` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_snow_garand.gsc` (`precache()`/`main()`) hozza létre. | `script_followmin`, `script_followmax`, `origin`, `angles`, `export`, `model` |
| `actor_ally_russianarmy_recruit_ppsh` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_recruit_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `target`, `angles`, `export`, `model` |
| `actor_axis_snow_waffen_officer_mp40` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_officer_mp40.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `model`, `spawnflags`, `targetname`, `export` |
| `actor_axis_snow_waffen_soldier_mg42` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_waffen_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `angles`, `model`, `origin`, `script_radius`, `targetname` |
| `actor_axis_waffen_soldier_fg42` | 3 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_fg42.gsc` (`precache()`/`main()`) hozza létre. | `model`, `export`, `origin`, `angles`, `spawnflags` |
| `actor_ally_airborne_snow_bar` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_snow_bar.gsc` (`precache()`/`main()`) hozza létre. | `script_followmin`, `script_followmax`, `model`, `export`, `angles` |
| `actor_ally_airborne_snow_carbine` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_snow_carbine.gsc` (`precache()`/`main()`) hozza létre. | `script_followmax`, `script_followmin`, `origin`, `angles`, `export`, `model` |
| `actor_ally_airborne_snow_thompson` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_snow_thompson.gsc` (`precache()`/`main()`) hozza létre. | `script_followmin`, `script_followmax`, `model`, `export`, `angles` |
| `actor_ally_british_snowcommando_bren` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_snowcommando_bren.gsc` (`precache()`/`main()`) hozza létre. | `script_radius`, `model`, `angles`, `origin`, `script_followmax` |
| `actor_ally_russianarmy_snow_officer_ppsh` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_snow_officer_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `angles`, `export`, `model` |
| `actor_axis_wehrmacht_clean_soldier_mg42` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `targetname`, `target`, `spawnflags`, `script_grenades`, `angles` |
| `actor_axis_wehrmacht_clean_soldier_stg44` | 2 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_clean_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `script_killspawner`, `model`, `export`, `origin`, `angles` |
| `actor_ally_airborne_medic` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_airborne_medic.gsc` (`precache()`/`main()`) hozza létre. | `angles`, `script_nodeathmessage`, `model`, `export`, `targetname` |
| `actor_ally_british_commando_panzerfaust` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_commando_panzerfaust.gsc` (`precache()`/`main()`) hozza létre. | `origin`, `spawnflags`, `modelscale`, `angles`, `export`, `model` |
| `actor_ally_british_officer_sten` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_officer_sten.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `angles`, `origin`, `export`, `model` |
| `actor_ally_british_snowcommando_enfield` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_snowcommando_enfield.gsc` (`precache()`/`main()`) hozza létre. | `script_radius`, `origin`, `angles`, `export`, `model` |
| `actor_ally_british_snowcommando_mp40` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_snowcommando_mp40.gsc` (`precache()`/`main()`) hozza létre. | `script_friendname`, `script_followmin`, `model`, `export`, `angles` |
| `actor_ally_british_snowcommando_sten` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_british_snowcommando_sten.gsc` (`precache()`/`main()`) hozza létre. | `script_radius`, `model`, `export`, `angles`, `origin` |
| `actor_ally_britishairborne_sten_engineer` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_britishairborne_sten_engineer.gsc` (`precache()`/`main()`) hozza létre. | `script_grenades`, `targetname`, `script_friendname`, `script_squadname`, `origin`, `_color` |
| `actor_ally_disguised_mp40` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_disguised_mp40.gsc` (`precache()`/`main()`) hozza létre. | `script_friendname`, `angles`, `origin`, `export`, `model` |
| `actor_ally_russianarmy_nco_ppsh` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/ally_russianarmy_nco_ppsh.gsc` (`precache()`/`main()`) hozza létre. | `script_followmin`, `script_followmax`, `origin`, `targetname`, `target`, `spawnflags` |
| `actor_axis_fallschirmjager_nco_fg42` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_nco_fg42.gsc` (`precache()`/`main()`) hozza létre. | `script_killspawner`, `targetname`, `count`, `angles`, `model` |
| `actor_axis_fallschirmjager_soldiergrey_fg42` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_fallschirmjager_soldiergrey_fg42.gsc` (`precache()`/`main()`) hozza létre. | `script_radius`, `script_balcony`, `origin`, `targetname`, `spawnflags`, `angles` |
| `actor_axis_kriegsmarine_soldier_stg44` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_kriegsmarine_soldier_stg44.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `angles`, `origin`, `model` |
| `actor_axis_snow_wehrmacht_soldier_panzerfaust` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_snow_wehrmacht_soldier_panzerfaust.gsc` (`precache()`/`main()`) hozza létre. | `export`, `spawnflags`, `targetname`, `model`, `origin` |
| `actor_axis_waffen_soldier_mg42` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_waffen_soldier_mg42.gsc` (`precache()`/`main()`) hozza létre. | `targetname`, `target`, `model`, `export`, `origin` |
| `actor_axis_wehrmacht_soldier_panzerfaust` | 1 | Pont | SP AI spawner osztály — futásidőben a `aitype/axis_wehrmacht_soldier_panzerfaust.gsc` (`precache()`/`main()`) hozza létre. | `spawnflags`, `angles`, `origin`, `export`, `model` |

### SP AI Navigációs Node-ok (`node_*`) (16)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `node_pathnode` | 21,315 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `spawnflags`, `targetname`, `target`, `angles` |
| `node_cover_stand` | 1,111 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `target`, `spawnflags` |
| `node_concealment_crouch` | 1,064 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `target`, `spawnflags` |
| `node_cover_left` | 1,009 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `target`, `spawnflags` |
| `node_cover_right` | 989 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `spawnflags`, `target` |
| `node_cover_crouch` | 879 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `spawnflags`, `radius` |
| `node_negotiation_begin` | 343 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `target`, `origin`, `animscript`, `angles`, `spawnflags` |
| `node_negotiation_end` | 343 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `targetname`, `origin`, `angles`, `spawnflags`, `target` |
| `node_concealment_stand` | 306 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `angles`, `origin`, `targetname`, `target`, `radius` |
| `node_concealment_prone` | 144 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `target`, `radius` |
| `node_reacquire` | 143 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `targetname`, `angles`, `radius`, `spawnflags` |
| `node_scripted` | 138 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `targetname`, `angles`, `spawnflags`, `target` |
| `node_cover_prone` | 92 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `target`, `radius` |
| `node_cover_wide_left` | 14 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `radius` |
| `node_cover_wide_right` | 14 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `origin`, `angles`, `targetname`, `radius`, `spawnflags` |
| `node_balcony` | 13 | Pont | SP AI navigációs / fedezék / akadály-átkelési (traverse) pathnode csomópont. | `angles`, `origin`, `targetname`, `spawnflags`, `radius` |

### SP Fegyverek, Lőszer & Tárgyak (16)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `item_health` | 202 | Pont | SP felvehető tárgy (pl. elsősegélycsomag `item_health*`). | `model`, `origin`, `angles`, `modelscale`, `spawnflags` |
| `item_health_large` | 77 | Pont | SP felvehető tárgy (pl. elsősegélycsomag `item_health*`). | `origin`, `model`, `angles`, `spawnflags`, `targetname` |
| `weapon_kar98k` | 12 | Pont | SP felvehető fegyver pickup (`weapons/sp/kar98k`). | `angles`, `model`, `spawnflags`, `origin`, `targetname` |
| `weapon_mp40` | 10 | Pont | SP felvehető fegyver pickup (`weapons/sp/mp40`). | `origin`, `spawnflags`, `model`, `angles`, `targetname` |
| `item_health_small` | 9 | Pont | SP felvehető tárgy (pl. elsősegélycsomag `item_health*`). | `origin`, `model`, `angles`, `spawnflags` |
| `weapon_thompson` | 8 | Pont | SP felvehető fegyver pickup (`weapons/sp/thompson`). | `model`, `angles`, `origin`, `spawnflags`, `targetname` |
| `weapon_panzerfaust` | 7 | Pont | SP felvehető fegyver pickup (`weapons/sp/panzerfaust`). | `origin`, `model`, `angles`, `spawnflags`, `targetname` |
| `weapon_fraggrenade` | 5 | Pont | SP felvehető fegyver pickup (`weapons/sp/fraggrenade`). | `count`, `model`, `angles`, `origin`, `spawnflags` |
| `weapon_mosinnagantsniper` | 3 | Pont | SP felvehető fegyver pickup (`weapons/sp/mosinnagantsniper`). | `origin`, `angles`, `spawnflags`, `model`, `count` |
| `weapon_mp44` | 3 | Pont | SP felvehető fegyver pickup (`weapons/sp/mp44`). | `origin`, `spawnflags`, `angles`, `model` |
| `weapon_kar98k_scoped` | 2 | Pont | SP felvehető fegyver pickup (`weapons/sp/kar98k_scoped`). | `origin`, `angles`, `model`, `spawnflags`, `modelscale` |
| `weapon_m1carbine` | 2 | Pont | SP felvehető fegyver pickup (`weapons/sp/m1carbine`). | `count`, `origin`, `angles`, `model` |
| `weapon_m1garand` | 2 | Pont | SP felvehető fegyver pickup (`weapons/sp/m1garand`). | `angles`, `model`, `origin`, `targetname`, `spawnflags` |
| `weapon_springfield` | 2 | Pont | SP felvehető fegyver pickup (`weapons/sp/springfield`). | `count`, `origin`, `angles`, `model` |
| `weapon_fg42` | 1 | Pont | SP felvehető fegyver pickup (`weapons/sp/fg42`). | `origin`, `model`, `angles` |
| `weapon_ppsh` | 1 | Pont | SP felvehető fegyver pickup (`weapons/sp/ppsh`). | `count`, `origin`, `angles`, `spawnflags`, `model` |

### SP Jármű & Tank Entitások (4)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `info_vehicle_node` | 4,207 | Pont | SP jármű/tank útvonal-csomópont (`attachPath`, `setWaitNode`, `setSwitchNode`). | `targetname`, `origin`, `target`, `_color`, `speed` |
| `info_vehicle_node_rotate` | 1,067 | Pont | SP jármű/tank útvonal-csomópont (`attachPath`, `setWaitNode`, `setSwitchNode`). | `targetname`, `origin`, `angles`, `target`, `_color` |
| `script_vehicle` | 142 | Pont | SP vezérelhető jármű/tank/repülő entitás (`vehicles/*` + `attachPath`/`startPath`). | `vehicletype`, `origin`, `model`, `targetname`, `angles` |
| `script_vehicle_collmap` | 42 | Brush (`*N`) | Pálya-entitás (kulcsai a `L29_ENTITIES` lumpból olvashatók). | `targetname`, `model` |

### Szerkesztői Csoportok (`func_*`) (1)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `func_door_rotating` | 3 | Brush (`*N`) | Pálya-entitás (kulcsai a `L29_ENTITIES` lumpból olvashatók). | `model`, `spawnflags`, `origin` |

### Triggerek (`trigger_*`) (3)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `trigger_damage` | 284 | Brush (`*N`) | Akkor aktiválódik, ha sebzés/lövés/robbanás éri (pl. rombolható falak, `exploder`). | `model`, `targetname`, `target`, `spawnflags`, `script_noteworthy` |
| `trigger_friendlychain` | 246 | Brush (`*N`) | SP barátságos AI osztag előrenyomulását vezérlő `friendlychain` trigger. | `target`, `model`, `script_chain`, `targetname`, `script_noteworthy` |
| `trigger_once` | 245 | Brush + Pont | Egyszer kiváltható SP brush-trigger (aktiválás után törlődik). | `model`, `targetname`, `target`, `spawnflags`, `script_autosave` |

---

## Multiplayer `.bsp` Specifikumok

## 1. Stock MP `.bsp` Pályák (16 db)
| BSP fájl | PAK | Méret (MB) | Materials | Brushes | DrawVerts | Inline `*models` | Entitások (Brush / Pont) |
|---|---|---:|---:|---:|---:|---:|---:|
| `maps/mp/mp_bocage.bsp` | `pak9.pk3` | 14.17 | 134 | 2,004 | 44,872 | 24 | 1,308 (23 / 1284) |
| `maps/mp/mp_brecourt.bsp` | `pak4.pk3` | 15.06 | 141 | 2,363 | 40,790 | 39 | 784 (38 / 745) |
| `maps/mp/mp_carentan.bsp` | `pak4.pk3` | 10.46 | 194 | 4,299 | 47,496 | 11 | 856 (10 / 845) |
| `maps/mp/mp_chateau.bsp` | `pak4.pk3` | 12.12 | 187 | 7,140 | 74,968 | 18 | 1,176 (17 / 1158) |
| `maps/mp/mp_dawnville.bsp` | `pak5.pk3` | 14.00 | 305 | 5,238 | 79,676 | 12 | 530 (11 / 518) |
| `maps/mp/mp_depot.bsp` | `pak5.pk3` | 17.71 | 214 | 7,265 | 88,628 | 9 | 445 (8 / 436) |
| `maps/mp/mp_harbor.bsp` | `pak5.pk3` | 11.63 | 200 | 3,466 | 57,903 | 10 | 298 (9 / 288) |
| `maps/mp/mp_hurtgen.bsp` | `pak5.pk3` | 12.04 | 126 | 3,194 | 41,850 | 21 | 2,005 (20 / 1984) |
| `maps/mp/mp_neuville.bsp` | `pak9.pk3` | 10.70 | 230 | 3,486 | 60,585 | 9 | 526 (8 / 517) |
| `maps/mp/mp_pavlov.bsp` | `pak5.pk3` | 16.63 | 191 | 7,609 | 94,886 | 35 | 345 (34 / 310) |
| `maps/mp/mp_powcamp.bsp` | `pak5.pk3` | 11.96 | 192 | 5,559 | 61,589 | 12 | 1,065 (11 / 1053) |
| `maps/mp/mp_railyard.bsp` | `pak5.pk3` | 15.82 | 312 | 5,939 | 81,013 | 10 | 533 (9 / 523) |
| `maps/mp/mp_rocket.bsp` | `pak5.pk3` | 14.24 | 175 | 4,062 | 81,496 | 22 | 881 (21 / 859) |
| `maps/mp/mp_ship.bsp` | `pak5.pk3` | 14.65 | 164 | 6,841 | 91,677 | 10 | 387 (9 / 377) |
| `maps/mp/mp_stalingrad.bsp` | `paka.pk3` | 11.27 | 230 | 4,417 | 61,598 | 9 | 565 (8 / 556) |
| `maps/mp/mp_tigertown.bsp` | `pakb.pk3` | 16.16 | 267 | 6,774 | 110,740 | 11 | 673 (10 / 662) |

---

## 2. MP-only `worldspawn` Kulcsok (2 db)
> A 11 közös (SP ∩ MP) `worldspawn` kulcs: fenti áttekintő.

| `worldspawn` kulcs | Pályák | Mire való | Gyári mintaértékek |
|---|---:|---|---|
| `script_group` | 1 / 16 | MP pálya-csoport jelző. | `1` |
| `sundiffusefraction` | 1 / 16 | MP pályán használt szórt napfény arány (párja: `diffusefraction`). | `.6` |

---

## 3. MP-only Entitás `classname`-ek (14 db)
> A 15 közös (SP ∩ MP) `classname`: fenti áttekintő.

### MP Fegyverek (3)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `mpweapon_panzerfaust` | 88 | Pont | Pályára helyezett felvehető MP Panzerfaust. | `origin`, `model`, `angles`, `spawnflags` |
| `mpweapon_fg42` | 22 | Pont | Pályára helyezett felvehető MP FG42 fegyver. | `model`, `angles`, `origin`, `count` |
| `mpweapon_mp44` | 5 | Pont | Pályára helyezett felvehető MP MP44 fegyver. | `model`, `angles`, `origin`, `count` |

### MP Spawn, Intermission & Objektumok (11)

| `classname` | Példányok | Típus | Mire való | Fő kulcsok |
|---|---:|---|---|---|
| `mp_teamdeathmatch_spawn` | 545 | Pont | Team Deathmatch (TDM / BEL / HQ) játékos spawnpoint. | `origin`, `angles` |
| `mp_deathmatch_spawn` | 543 | Pont | Deathmatch (DM) játékos spawnpoint (`placeSpawnpoint` igazítja talajra). | `origin`, `angles`, `model` |
| `mp_retrieval_spawn_allied` | 438 | Pont | Retrieval (RE) szövetséges spawnpoint. | `origin`, `angles`, `_color`, `model` |
| `mp_retrieval_spawn_axis` | 430 | Pont | Retrieval (RE) tengelyhatalmi spawnpoint. | `origin`, `angles`, `model`, `_color` |
| `mp_searchanddestroy_spawn_allied` | 388 | Pont | Search & Destroy (SD) szövetséges kezdő spawnpoint. | `origin`, `model`, `angles`, `_color` |
| `mp_searchanddestroy_spawn_axis` | 388 | Pont | Search & Destroy (SD) tengelyhatalmi kezdő spawnpoint. | `model`, `origin`, `angles`, `_color` |
| `mp_deathmatch_intermission` | 31 | Pont | DM meccsvégi / spectator kamera pozíció és szög. | `angles`, `origin`, `spawnflags` |
| `mp_teamdeathmatch_intermission` | 31 | Pont | TDM meccsvégi / spectator kamera pozíció. | `angles`, `origin`, `spawnflags` |
| `mp_searchanddestroy_intermission` | 27 | Pont | SD meccsvégi / spectator kamera pozíció. | `angles`, `origin`, `spawnflags` |
| `mp_retrieval_intermission` | 26 | Pont | RE meccsvégi / spectator kamera pozíció. | `angles`, `origin`, `spawnflags` |
| `mp_retrieval_objective` | 19 | Pont | Retrieval játékmód felvehető/leszállítandó objektuma (dokumentum/kód). | `origin`, `targetname`, `angles`, `script_gameobjectname` |
