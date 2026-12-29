# `.csv` Táblák és Soundaliases

Vesszővel tagolt táblák hang-alias leképezéshez (`soundaliases/*.csv`), általános AI dialógushoz (`dialog_generic.csv`), lövedék-/gránát-becsapódási effektekhez (`fx/iw_impacts.csv`), OpenGL workaroundokhoz (`gl.csv`) és hardver-presetekhez (`configure*.csv`).

> **Feldolgozási szabály:** Minden olyan sor, amelynek első oszlopa üres vagy `#` karakterrel kezdődik (akkor is, ha idézőjelben van, pl. `"# ..."`), kommentnek számít és a motor figyelmen kívül hagyja. A soundalias CSV-kben az oszlopokat fejlécnév alapján párosítja a motor, ezért az oszlopsorrend fájlonként eltérhet.

---

## 1. Soundalias Oszlopséma (`soundaliases/*.csv`)

| Oszlop | Típus | Kötelező | Leírás |
|---|---|---|---|
| `name` | string | **Igen** | Logikai hang-alias név GSC-ből (`playSound`, `playLoopSound`, `ambientPlay`) és fegyverekből. |
| `sequence` | int | Nem | Sorszámozott/súlyozott variáns-index (`1`, `2`, `3`, ...) több WAV egy aliashoz rendelésekor. |
| `file` | path | **Igen** | Relatív hangfájl-útvonal a `sound/` mappán belül (`.wav` vagy `.mp3`). |
| `vol_min` / `vol_max` | float | Nem | Véletlen hangerő-tartomány (jellemzően `0.0`–`1.5`). |
| `pitch_min` / `pitch_max` | float | Nem | Véletlen hangmagasság-szorzó tartomány (pl. `0.8`–`1.1`). |
| `dist_min` / `dist_max` | float | Nem | 3D távolsági csillapítás kezdő és maximális hallhatósági sugara világ-egységben. |
| `channel` | enum | Nem | Keverési csatorna (`music`, `voice`, `announcer`, `weapon`, `local`, `auto`, `body`, `item`). |
| `type` | enum | Nem | Lejátszási mód (`streamed` lemezről vs. memóriába töltött). |
| `probability` | float | Nem | Relatív kiválasztási valószínűség variánsok között. |
| `loop` | enum | Nem | `looping` ismétlődő sávokhoz; üres egyszeri hangoknál. |
| `masterslave` | enum | Nem | Hangerő-prioritás (`master` lehalkítja a slave csatornákat beszéd közben). |

---

## 2. Közös (SP ∩ MP) `.csv` Fájlok (5 db)

### `soundaliases/iw_sound.csv` (`pak1.pk3`)
- **Mire való:** Fő hang-alias tábla (fegyverek, lépések, robbanások, UI, környezet).
- **Érvényes adatsorok:** 1 936 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
null,,null.wav,,,,,,,,,,,
music_mainmenu,,music/mainmenu1.mp3,1.25,,,,,,music,streamed,,looping,
music_mainmenu_mp,,music/mainmenu1.mp3,1.25,,,,,,music,streamed,,looping,
```

### `soundaliases/iw_sound2.csv` (`pak9.pk3`)
- **Mire való:** Patch/kiegészítő hang-alias tábla.
- **Érvényes adatsorok:** 5 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
hq_explo_radio,1,explosions/explo_radio01.wav,0.85,1.1,0.8,1.1,750,6000,voice,,,,
hq_explo_radio,2,explosions/explo_radio02.wav,0.85,1.1,0.8,1.1,750,6000,voice,,,,
```

### `soundaliases/iw_music.csv` (`pak1.pk3`)
- **Mire való:** Menü- és pályazene aliasok.
- **Érvényes adatsorok:** 33 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
airfield_escape,,music/airfield_escape.mp3,1.25,,,,,,music,streamed,,,
airfield_loop,,music/airfield_loop.wav,1.25,,,,,,music,streamed,,looping,
airfield_main,,music/airfield_main.mp3,1.25,,,,,,music,streamed,,,
```

### `fx/iw_impacts.csv` (`pak5.pk3`)
- **Mire való:** `(becsapódás_típus, felület_típus)` → `.efx` becsapódási effekt mátrix.
- **Érvényes adatsorok:** 219
- **Oszlopok:** `impact_type`, `surface_type`, `effect_path`
- **Valós gyári példák:**
```csv
bullet_small_normal,default,fx/impacts/default_hit.efx
bullet_small_normal,bark,fx/impacts/default_hit.efx
bullet_small_normal,brick,fx/impacts/small_brick.efx
```

### `gl.csv` (`pak0.pk3`)
- **Mire való:** OpenGL GPU / driver kompatibilitási és VBO workaround tábla.
- **Érvényes adatsorok:** 11 · **Oszlopok (13):** `renderer`, `r_arb_vertex_buffer_object`, `r_vbo_stream_draw`, `r_vbo_interleave`, `r_vbo_smc_static_draw`, `r_vbo_paranoia`, `r_mem_video`, `r_mem_agp`, `r_mem_backend`, `r_ext_draw_range_elements`, `r_arb_texture_cube_map`, `r_swapDelay`, `r_ati_vertex_array_object`
- **Minta kulcsok:** `GeForce`, `GeForce256`, `GeForce 256`, `Radeon`, `Radeon 70`

---

## 3. Singleplayer-Only `.csv` Fájlok (3 db)

### `soundaliases/dialog_generic.csv` (`pak1.pk3`)
- **Mire való:** SP AI harci kiáltások és általános dialógus aliasok.
- **Érvényes adatsorok:** 2 067 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,probability,file,vol_min,,pitch_min,pitch_max,dist_min,dist_max,channel,type,loop,masterslave
generic_enemysighted_german_1vrussian,1,,voiceovers/generic/axis/a/ES_Ger_A_004alt_Russen.wav,0.85,1.14,,,100,3000,voice,streamed,,
generic_enemysighted_german_1vrussian,2,,voiceovers/generic/axis/a/ES_Ger_A_005alt_ThereTheyAre.wav,0.85,1.14,,,100,2500,voice,streamed,,
generic_enemysighted_german_1vrussian,3,,voiceovers/generic/axis/a/ES_Ger_A_006alt_ItsThem.wav,0.85,1.14,,,100,2500,voice,streamed,,
```

### `soundaliases/iw_voiceovers.csv` (`pak1.pk3`)
- **Mire való:** SP kampány szinkron és briefing dialógus aliasok.
- **Érvényes adatsorok:** 960 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
artilleryspotter_line66,,voiceovers/stalingrad/ArtillerySpotter_Line_66.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
artilleryspotter_line68,,voiceovers/stalingrad/ArtillerySpotter_Line_68.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
artilleryspotter_line69,,voiceovers/stalingrad/ArtillerySpotter_Line_69.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
```

### `configure.csv` (`pak0.pk3`)
- **Mire való:** SP automatikus hardver-detektálás és grafikai cvar preset tábla.
- **Érvényes adatsorok:** 64 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
cpu mhz,sys mb,vid mb,r_picmip,r_picmip2,r_mode,r_texturebits,r_dynamiclight,r_dlightQuality,r_lodscale,r_lodbias,r_swapInterval,r_texturemode,cg_brass
0,128,32,2,2,3,16,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,64,2,2,4,0,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,128,2,2,6,0,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
```

---

## 4. Multiplayer-Only `.csv` Fájlok (2 db)

### `soundaliases/dialog_mp.csv` (`pak1.pk3`)
- **Mire való:** MP gyorsüzenetek (quickchat) és csapat-bemondó hang-aliasok.
- **Érvényes adatsorok:** 114 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
MP_announcer_allies_win,,voiceovers/mp/announcer/MP_Narr_AlliesWin.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
MP_announcer_axis_win,,voiceovers/mp/announcer/MP_Narr_AxisWin.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
MP_announcer_round_draw,,voiceovers/mp/announcer/MP_Narr_Draw.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
```

### `configure_mp.csv` (`pak0.pk3`)
- **Mire való:** MP automatikus hardver-detektálás és grafikai cvar preset tábla.
- **Érvényes adatsorok:** 48 (+ fejléc)
- **Fejléc és valós gyári példák:**
```csv
cpu mhz,sys mb,vid mb,r_picmip,r_picmip2,r_mode,r_texturebits,r_dynamiclight,r_dlightQuality,r_lodscale,r_lodbias,r_swapInterval,r_textureMode,cg_brass
0,128,32,2,2,3,16,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,64,2,2,4,0,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,128,1,1,6,0,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
```
