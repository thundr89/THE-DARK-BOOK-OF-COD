# Radiant `.map` Forrásformátum és Hivatalos `radiant/keys.txt`

A fordított [`.bsp` fájloktól](bsp.md) elkülönítve, a Radiant `.map` formátum a pályák, prefabok és ütközési modellek ASCII forrása.

## 1. Forrás-eredet (szigorúan elkülönítve)
1. **Gyári `pak*.pk3` ütközési modellek (`collmaps/*.map`, 473 db):** közvetlenül a gyári archívumokból igazolva; statikus propok egyszerűsített ütközési dobozai `common/clip_nosight_*` shaderekkel.
2. **Külön kiadott Radiant szerkesztői `.map` források:** a kézi `brush`, `patchDef5`, `patchTerrainDef3` és szerkesztői entitások (`func_group`, `func_cullgroup`) referenciái.
3. **További ellenőrzés:** a szintaxis és entitás-feldolgozás egyedi/custom `.map` mintákon is ellenőrizve lett.

---

## 2. Primitívek, Szerkesztői Entitások és `common/*` Shaderek

Forrás: `<ARCHIVE_ROOT> of Duty` (**749 egyedi `.map` fájl**: SP/MP Radiant pályák, prefabok, 473 CoD1 + 245 UO `collmaps`, decompiled és CoD:UO minták).


---

## 1. A 3 CoD1 Radiant `.map` Primitív (Szintaxis + Gyári Példák)

1. **`brush`** — konvex sík-metszet, soronként 3 kontrollpont + material + **9 numerikus mező** (`uOff vOff rot uScale vScale contentFlags surfaceFlags value lmScale`):
   ```text
   {
     ( 344 -88 144 ) ( 328 -88 144 ) ( 328 -96 144 ) common/caulk 0 0 0 0.25 0.25 0 0 0 0
   }
   ```
2. **`patchDef5`** — CoD1-specifikus kvadratikus Bezier-görbe (boltívek, oszlopok, csövek), **10 mezős vertex-szel** (`x y z u v R G B A flags`):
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
   *(A `134217732 = 0x08000004` a `CONTENTS_DETAIL` bitet jelzi.)*
3. **`patchTerrainDef3`** — CoD1-specifikus terep- és vertex-blended mesh rács, azonos 10 mezős `( x y z u v R G B A flags )` kontrollpontokkal, ahol az `A` (alfa) csatorna vezérli a textúrakeverést.

---

## 2. Szerkesztői (`.map`-only) Entitások (BSP fordításkor eltűnnek)

| `classname` | Réteg | Mire való | Mi lesz belőle `.bsp`-ben? |
|---|---|---|---|
| `func_group` | Szerkesztői (`.map`-only) | Brushok logikai csoportosítása Radiantban. | Beolvad a `worldspawn` (`*0`) geometriájába. |
| `func_cullgroup` | Szerkesztői (`.map`-only) | Láthatósági cull-csoport kijelölése. | Bináris `L09_CULLGROUPS` / `L10_CULLGROUPINDICES` lumpokká fordul. |

---

## 3. Közös `common/*` Tool és Ütközési Shaderek (SP ∩ MP)

| Tool / Ütközési shader | Mire való |
|---|---|
| `common/caulk` | Nem renderelt, de tömör/záró felület (rejtett oldalak optimalizálása, BSP leak zárás). |
| `common/clip` | Láthatatlan játékos- és AI-ütközés (lövedék átmegy rajta). |
| `common/clip_nosight` | Láthatatlan ütközés, amely az AI látómezejét (LOS) is blokkolja. |
| `common/clip_nosight_metal` | Fém hang- és becsapódási FX-et adó láthatatlan ütközés (`collmaps`). |
| `common/clip_nosight_wood` | Fa hang- és becsapódási FX-et adó láthatatlan ütközés (`collmaps`). |
| `common/clip_foliage` | Lombozat/bokor anyagú ütközés. |
| `common/clip_missile` | Rakétákat/gránátokat blokkoló láthatatlan fal. |
| `common/clip_player` | Csak a játékost blokkoló ütközés. |
| `common/trigger` | `trigger_*` brush entitások kötelező láthatatlan anyaga. |
| `common/portal` | PVS / cella láthatósági portál sík (`L18_PORTALS`). |
| `common/portal_nodraw` | Portál brush nem-portál oldalainak kitöltő anyaga. |
| `common/hint` | BSP fa vágási kényszerítés a PVS optimalizálásához. |
| `common/skip` | `hint` brush nem-vágó oldalai (fordító eldobja). |
| `common/nodraw` | Láthatatlan, nem renderelt felület. |
| `common/origin` | Forgó `script_brushmodel` forgástengelyét kijelölő brush. |
| `common/ladder` | Mászható létra felület. |
| `common/mantle` | Átmászható akadály zóna. |
| `common/lightgrid` | Volumetrikus `L32_LIGHTGRID` mintavételi zóna. |
| `common/shadowcaster` | Csak árnyékot vető, nem látható geometria. |


---

## 3. Hivatalos `radiant/keys.txt` Típushíd

Forrás: **`pak4.pk3` → `radiant/keys.txt`** (**113 kulcs**: 14 `float`, 56 `int`, 43 `string`).

> **Miért kritikus ez a fájl a GSC VM és a BSP betöltő számára?**
> A `.bsp` `L29_ENTITIES` lumpban minden entitás-érték szöveges (`"key" "value"`). A CoD1 motor a `radiant/keys.txt` típusdefiníciói (`float`, `int`, `string`) alapján konvertálja át az entitás-mezőket a megfelelő GSC típussá betöltéskor (pl. `int script_exploder` → `ent.script_exploder` egész szám lesz, nem string!). Ha a motor rossz típussal adja át ezeket, a GSC összehasonlítások (`==`, `<`, `+`) elhasalhatnak.

### Összefoglalás (49 stock BSP-vel összevetve)
- **Összes definiált kulcs:** **113** (`float`: 14, `int`: 56, `string`: 43)
- **Közös (SP ∩ MP BSP):** **12** · **SP-only:** **87** · **MP-only:** **2** · **Nem használt (0 stock BSP):** **12**

---

## 1. `float` Entitás-kulcsok (14 db)
| Kulcs | SP BSP példány | MP BSP példány | Hatáskör | Gyári Infinity Ward megjegyzés (`radiant/keys.txt`) |
|---|---:|---:|---|---|
| `script_wait` | 2 | 0 | SP-only | Used on patrol nodes to make patrollers wait the specified amount before continuing |
| `script_additive_delay` | 41 | 0 | SP-only | Additive delay is the # of seconds extra a flood_spawner will wait for each additional spawning. Defaults to 1 second. |
| `script_delay` | 396 | 0 | SP-only | Used as a substitute for delay_min/max. |
| `script_delay_min` | 144 | 0 | SP-only | Minimum time for a guy to spawn, if this is on an mg42 then its minimum time between bursts |
| `script_delay_max` | 144 | 0 | SP-only | Maximum time for a guy to spawn, if this is on an mg42 then its maximum time between bursts |
| `script_burst_min` | 42 | 0 | SP-only | Put on an mg42, min time of a burst |
| `script_burst_max` | 42 | 0 | SP-only | Put on an mg42, max time of a burst |
| `delay` | 241 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_prespawn_delay` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | A flood spawner will wait this long before the guy spawns |
| `script_accuracy` | 104 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_accuracyStationaryMod` | 68 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_suppression` | 3 | 0 | SP-only | Suppression wait for this AI |
| `script_firefxdelay` | 11 | 0 | SP-only | repetition rate on a firefx for exploders |
| `script_firefxtimeout` | 6 | 0 | SP-only | Amount of time before a looping effect fades out |

---

## 2. `int` Entitás-kulcsok (56 db)
| Kulcs | SP BSP példány | MP BSP példány | Hatáskör | Gyári Infinity Ward megjegyzés (`radiant/keys.txt`) |
|---|---:|---:|---|---|
| `script_health` | 545 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_health_easy` | 2 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_ignoreme` | 4 | 0 | SP-only | If this setting exists on a spawner this guy will have his .ignoreme set to true |
| `script_fxstart` | 21 | 0 | SP-only | Identifies effects so they can be turned on by grouping with a trigger |
| `script_fxstop` | 19 | 0 | SP-only | Identifies effects so they can be turned off by grouping with a trigger |
| `script_delete` | 1 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_increment` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `script_patroller` | 16 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_offtime` | 2 | 0 | SP-only | Number of milliseconds before guys get off a flak when you hit the off-trigger, defaults to 20000 |
| `script_offradius` | 2 | 0 | SP-only | Guys get off a flak if a player gets this close to a flak after hitting the off-trigger, default 350 |
| `script_autosave` | 54 | 0 | SP-only | *(nincs megjegyzés)* |
| `count` | 752 | 20 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `script_timer` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | Timeout for friendly_chat |
| `script_delayed_playerseek` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `script_playerseek` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `script_seekgoal` | 29 | 0 | SP-only | *(nincs megjegyzés)* |
| `radius` | 2,061 | 64 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `script_start` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `script_radius` | 228 | 2 | **Közös (SP+MP)** | Sets an AI's starting goal radius. On an exploder this sets the radius damage's radius. |
| `script_followmin` | 116 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_followmax` | 116 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_startinghealth` | 13 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_fallback` | 40 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_grenades` | 524 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_moveoverride` | 347 | 0 | SP-only | Spawners with this will go to their (targetted) node before fighting. |
| `script_killspawner` | 196 | 0 | SP-only | When you go through a trigger with this on it, any spawners that have the same # will be deleted. |
| `script_mg42auto` | 9 | 0 | SP-only | When you hit this trigger any grouped mg42s will go into auto mode and clear target. |
| `script_turret` | 25 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_min_friendlies` | 1 | 0 | SP-only | The minimum # of friendlies required to be at a friendly_Chat trigger for the sequence to play. |
| `script_requires_player` | 6 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_sightrange` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `spawnflags` | 15,291 | 1,056 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `script_fallback_group` | 20 | 0 | SP-only | Makes stray spawned guys part of bigger falling back movements. |
| `script_vehiclegroup` | 200 | 0 | SP-only | links a vehicle to its spawners |
| `script_exploder` | 875 | 209 | **Közös (SP+MP)** | Grouping things that explode |
| `script_balcony` | 29 | 0 | SP-only | current mechanism for flagging an actor to test for balcony death |
| `export` | 1,912 | 21 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `script_mg42` | 83 | 0 | SP-only | Group AI with a node that targets an mg42 and the AI will keep the gun in use. |
| `script_plane` | 150 | 0 | SP-only | Specifies which plane set this is, so they can all be started together. |
| `script_explode` | 8 | 0 | SP-only | Tells a plane to explode with this exploder. |
| `script_speed` | 11 | 0 | SP-only | tank speed to go when battling an enemy tank |
| `dontdropweapon` | 1 | 0 | SP-only | If set, the AI will not drop a weapon when he dies |
| `dontdrawoncompass` | 43 | 0 | SP-only | If set, the AI will not be drawn on the player's compass. Only matters for friendlies |
| `script_noDeathMessage` | 47 | 0 | SP-only | If set, this AI won't play a death message. |
| `script_order` | 7 | 0 | SP-only | Preston: Used in ship to set suggested order bombs should be planted and radars destroyed. Determines next objective pointed to. |
| `script_usemg42` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | If set to false, a friendly will not use be told by friendly_mg42 triggers to use an mg42. |
| `script_pacifist` | 4 | 0 | SP-only | Set ai to pacifist |
| `script_parachutegroup` | 41 | 0 | SP-only | Pathfinder parachuters |
| `script_damage` | 29 | 0 | SP-only | Damage of radius damage on an exploder |
| `script_idnumber` | 36 | 0 | SP-only | Generic identifier |
| `script_dawnville_fast` | 25 | 0 | SP-only | Remove guys for dawnville on min spec |
| `script_fixbasepose` | 7 | 0 | SP-only | Certain guys are being base pose for some reason so this triggers a script fix for them. |
| `script_scatter` | 33 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_linked` | 35 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_hillgroup` | 36 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_chaintarget` | 8 | 0 | SP-only | *(nincs megjegyzés)* |

---

## 3. `string` Entitás-kulcsok (43 db)
| Kulcs | SP BSP példány | MP BSP példány | Hatáskör | Gyári Infinity Ward megjegyzés (`radiant/keys.txt`) |
|---|---:|---:|---|---|
| `script_tree` | 23 | 0 | SP-only | Additional variable for Stalingrad hill charge |
| `target` | 13,036 | 149 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `targetname` | 19,240 | 420 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `groupname` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `name` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | *(nincs megjegyzés)* |
| `script_objective` | 8 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_friendname` | 69 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_noteworthy` | 1,629 | 28 | **Közös (SP+MP)** | Used to get a string for scripted sequences mainly. |
| `script_path` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | Z: probably not used currently |
| `script_uniquename` | 22 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_chain` | 55 | 0 | SP-only | Identifies a friendly chain so you can turn it off with chain_on/chain_off. |
| `script_triggername` | 10 | 0 | SP-only | Z: used for elevators in the dam |
| `script_kill_chain` | 2 | 0 | SP-only | On triggering, this trigger will disable chains with a script_chain value equal to the trigger's script_kill_chain value |
| `script_hint` | 1 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_fxcommand` | 57 | 0 | SP-only | What to do with the effect |
| `script_fxid` | 616 | 31 | **Közös (SP+MP)** | The id of the effect to do |
| `weaponinfo` | 91 | 23 | **Közös (SP+MP)** | *(nincs megjegyzés)* |
| `script_hidden` | 39 | 0 | SP-only | the thing which is hidden and appears later (mortars) |
| `vehicletype` | 174 | 0 | SP-only | *(nincs megjegyzés)* |
| `script_personality` | 2 | 0 | SP-only | This guy will use this personality type |
| `script_squadname` | 326 | 0 | SP-only | squad (spawner cluster) identifier |
| `script_namenumber` | 128 | 0 | SP-only | generic identifier |
| `script_commonname` | 217 | 0 | SP-only | additional generic identifier |
| `script_nodestate` | 22 | 0 | SP-only | generic identifier for nodes |
| `script_assaultnode` | 15 | 0 | SP-only | generic identifier for nodes |
| `script_team` | 102 | 0 | SP-only | how to know which team a tank is on (needed to free up target/targetname for radiant linkability) |
| `script_mortargroup` | 81 | 0 | SP-only | to group mortars with their triggers |
| `ambient` | 233 | 16 | **Közös (SP+MP)** | String index of the level.ambient_track to play on this trigger. |
| `script_flaktype` | 21 | 0 | SP-only | set to tank or air to tell the scripts which set of animations to play |
| `script_waittill` | 0 | 0 | Csak `keys.txt` (0 stock BSP) | set on a friendly_chat trigger to make it wait for an event before waitting for other requirements |
| `script_animation` | 40 | 0 | SP-only | If defined, patrollers will play a random pause animation at this node. |
| `script_favoriteenemy` | 61 | 0 | SP-only | used in burnville to set the second floor grenade throwing guy to have the player has his favorite enemy |
| `script_gameobjectname` | 0 | 212 | MP-only | Preston: Used in multiplayer to identify entities which are deleted if not allowed by the gametype. |
| `script_objective_name` | 0 | 19 | MP-only | Used in Retrieval multiplayer gamemode to specify an optional name for an objective. |
| `script_topfloor` | 2 | 0 | SP-only | z: used for elevators in the dam |
| `script_bottomfloor` | 2 | 0 | SP-only | z:used for elevators in the dam |
| `script_sound` | 30 | 0 | SP-only | Plays level.scr_sound ["string"] |
| `script_animname` | 4 | 0 | SP-only | Animname for a friendly to do a friendly chat thing |
| `script_firefx` | 11 | 0 | SP-only | Fx to play infinitely from a used exploder |
| `script_earthquake` | 9 | 0 | SP-only | References level.earthquake variables to do an earthquake |
| `script_presound` | 10 | 0 | SP-only | To play sounds on exploders before the explosion, for pathfinder only |
| `script_ender` | 1 | 0 | SP-only | Stop a looping effect |
| `script_firefxsound` | 6 | 0 | SP-only | Looping sound for an exploder firefx |
