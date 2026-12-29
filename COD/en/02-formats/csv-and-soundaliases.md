# `.csv` Tables & Soundaliases

Comma-separated tables driving sound alias mapping (`soundaliases/*.csv`), generic AI dialogue (`dialog_generic.csv`), bullet/grenade surface impacts (`fx/iw_impacts.csv`), OpenGL workarounds (`gl.csv`), and hardware presets (`configure*.csv`).

> **Parsing Rule:** Any row whose first column is empty or starts with `#` (even when quoted, e.g. `"# ..."`) is treated as a comment and ignored by the engine. Columns are matched by header name in soundalias CSVs, so column order can vary across files.

---

## 1. Soundalias Column Schema (`soundaliases/*.csv`)

| Column | Type | Required | Description |
|---|---|---|---|
| `name` | string | **Yes** | Logical sound alias referenced from GSC (`playSound`, `playLoopSound`, `ambientPlay`) and weapons. |
| `sequence` | int | No | Sequential/weighted variant index (`1`, `2`, `3`, ...) when multiple WAVs share one alias. |
| `file` | path | **Yes** | Relative audio path under `sound/` (`.wav` or `.mp3`). |
| `vol_min` / `vol_max` | float | No | Random playback volume range (typically `0.0`–`1.5`). |
| `pitch_min` / `pitch_max` | float | No | Random pitch multiplier range (e.g. `0.8`–`1.1`). |
| `dist_min` / `dist_max` | float | No | 3D attenuation start and max audibility radius in world units. |
| `channel` | enum | No | Mixing channel (`music`, `voice`, `announcer`, `weapon`, `local`, `auto`, `body`, `item`). |
| `type` | enum | No | Playback mode (`streamed` from disk vs. loaded in memory). |
| `probability` | float | No | Relative selection weight across variants. |
| `loop` | enum | No | `looping` for continuous tracks; blank for one-shot sounds. |
| `masterslave` | enum | No | Ducking priority (`master` lowers slave channels during speech). |

---

## 2. Shared (SP ∩ MP) `.csv` Files (5 Files)

### `soundaliases/iw_sound.csv` (`pak1.pk3`)
- **Purpose:** Core sound alias table (weapons, footsteps, explosions, UI, ambient).
- **Valid Data Rows:** 1,936 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
null,,null.wav,,,,,,,,,,,
music_mainmenu,,music/mainmenu1.mp3,1.25,,,,,,music,streamed,,looping,
music_mainmenu_mp,,music/mainmenu1.mp3,1.25,,,,,,music,streamed,,looping,
```

### `soundaliases/iw_sound2.csv` (`pak9.pk3`)
- **Purpose:** Patch/supplemental sound alias overrides.
- **Valid Data Rows:** 5 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
hq_explo_radio,1,explosions/explo_radio01.wav,0.85,1.1,0.8,1.1,750,6000,voice,,,,
hq_explo_radio,2,explosions/explo_radio02.wav,0.85,1.1,0.8,1.1,750,6000,voice,,,,
```

### `soundaliases/iw_music.csv` (`pak1.pk3`)
- **Purpose:** Menu and mission music tracks.
- **Valid Data Rows:** 33 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
airfield_escape,,music/airfield_escape.mp3,1.25,,,,,,music,streamed,,,
airfield_loop,,music/airfield_loop.wav,1.25,,,,,,music,streamed,,looping,
airfield_main,,music/airfield_main.mp3,1.25,,,,,,music,streamed,,,
```

### `fx/iw_impacts.csv` (`pak5.pk3`)
- **Purpose:** Maps `(impact_type, surface_type)` → `.efx` particle effect.
- **Valid Data Rows:** 219
- **Columns:** `impact_type`, `surface_type`, `effect_path`
- **Real Stock Examples:**
```csv
bullet_small_normal,default,fx/impacts/default_hit.efx
bullet_small_normal,bark,fx/impacts/default_hit.efx
bullet_small_normal,brick,fx/impacts/small_brick.efx
```

### `gl.csv` (`pak0.pk3`)
- **Purpose:** OpenGL GPU/driver compatibility and VBO workaround table.
- **Valid Data Rows:** 11 · **Columns (13):** `renderer`, `r_arb_vertex_buffer_object`, `r_vbo_stream_draw`, `r_vbo_interleave`, `r_vbo_smc_static_draw`, `r_vbo_paranoia`, `r_mem_video`, `r_mem_agp`, `r_mem_backend`, `r_ext_draw_range_elements`, `r_arb_texture_cube_map`, `r_swapDelay`, `r_ati_vertex_array_object`
- **Sample Keys:** `GeForce`, `GeForce256`, `GeForce 256`, `Radeon`, `Radeon 70`

---

## 3. Singleplayer-Only `.csv` Files (3 Files)

### `soundaliases/dialog_generic.csv` (`pak1.pk3`)
- **Purpose:** SP AI combat barks and generic tactical voiceovers.
- **Valid Data Rows:** 2,067 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,probability,file,vol_min,,pitch_min,pitch_max,dist_min,dist_max,channel,type,loop,masterslave
generic_enemysighted_german_1vrussian,1,,voiceovers/generic/axis/a/ES_Ger_A_004alt_Russen.wav,0.85,1.14,,,100,3000,voice,streamed,,
generic_enemysighted_german_1vrussian,2,,voiceovers/generic/axis/a/ES_Ger_A_005alt_ThereTheyAre.wav,0.85,1.14,,,100,2500,voice,streamed,,
generic_enemysighted_german_1vrussian,3,,voiceovers/generic/axis/a/ES_Ger_A_006alt_ItsThem.wav,0.85,1.14,,,100,2500,voice,streamed,,
```

### `soundaliases/iw_voiceovers.csv` (`pak1.pk3`)
- **Purpose:** SP scripted campaign dialogue and mission briefing voiceovers.
- **Valid Data Rows:** 960 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
artilleryspotter_line66,,voiceovers/stalingrad/ArtillerySpotter_Line_66.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
artilleryspotter_line68,,voiceovers/stalingrad/ArtillerySpotter_Line_68.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
artilleryspotter_line69,,voiceovers/stalingrad/ArtillerySpotter_Line_69.wav,1.14,1.14,,,80,2500,voice,streamed,,,master
```

### `configure.csv` (`pak0.pk3`)
- **Purpose:** SP hardware auto-detection and graphics cvar preset matrix.
- **Valid Data Rows:** 64 (+ header)
- **Header & Real Stock Examples:**
```csv
cpu mhz,sys mb,vid mb,r_picmip,r_picmip2,r_mode,r_texturebits,r_dynamiclight,r_dlightQuality,r_lodscale,r_lodbias,r_swapInterval,r_texturemode,cg_brass
0,128,32,2,2,3,16,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,64,2,2,4,0,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,128,2,2,6,0,2,0,2,-100,0,GL_LINEAR_MIPMAP_NEAREST,0
```

---

## 4. Multiplayer-Only `.csv` Files (2 Files)

### `soundaliases/dialog_mp.csv` (`pak1.pk3`)
- **Purpose:** MP quickchat voice commands and team announcer lines.
- **Valid Data Rows:** 114 (+ header)
- **Header & Real Stock Examples:**
```csv
name,sequence,file,vol_min,vol_max,pitch_min,pitch_max,dist_min,dist_max,channel,type,probability,loop,masterslave
MP_announcer_allies_win,,voiceovers/mp/announcer/MP_Narr_AlliesWin.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
MP_announcer_axis_win,,voiceovers/mp/announcer/MP_Narr_AxisWin.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
MP_announcer_round_draw,,voiceovers/mp/announcer/MP_Narr_Draw.wav,1.5,1.5,,,1000000,,announcer,streamed,,,
```

### `configure_mp.csv` (`pak0.pk3`)
- **Purpose:** MP hardware auto-detection and graphics cvar preset matrix.
- **Valid Data Rows:** 48 (+ header)
- **Header & Real Stock Examples:**
```csv
cpu mhz,sys mb,vid mb,r_picmip,r_picmip2,r_mode,r_texturebits,r_dynamiclight,r_dlightQuality,r_lodscale,r_lodbias,r_swapInterval,r_textureMode,cg_brass
0,128,32,2,2,3,16,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,64,2,2,4,0,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
0,128,128,1,1,6,0,2,0,4,-200,0,GL_LINEAR_MIPMAP_NEAREST,0
```
