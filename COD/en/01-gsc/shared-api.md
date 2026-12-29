# Shared GSC API (SP ∩ MP)

## 1. Shared Helper Scripts (SP ∩ MP, 4 Files)

| Helper Call | Classification | SP / MP Callers | Purpose | Example Call |
|---|---|---:|---|---|
| `character/_utility.gsc` | **Helper call** | 345 / 55 | Model array precaching and randomized body/head/helmet attachment (`attachFromArray`, `precacheModelArray`, `setModelFromArray`). | `info = foley character\_utility::save();` |
| `xmodelalias/head_allied.gsc` | **Helper call** | 184 / 30 | Returns Allied soldier head XModel array (`main()`). | `xmodelalias\head_allied::main()` |
| `xmodelalias/head_axis.gsc` | **Helper call** | 64 / 24 | Returns Axis soldier head XModel array (`main()`). | `xmodelalias\head_axis::main()` |
| `xmodelalias/headwear_brit_airborne.gsc` | **Helper call** | 2 / 1 | Returns British Airborne helmet/beret XModel array (`main()`). | `xmodelalias\headwear_brit_airborne::main()` |

## 2. Shared Engine Calls (SP ∩ MP, 74 Calls)

### Animation, XAnim & Model Attachment (6)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `attach` | **Engine call** (entity · mutator) | `argc: 1/2/3` (method, 1410 SP sites) | `<ENGINE_ENTITY_ATTACH>` | Attaches a sub-model to an entity tag (e.g., head, helmet, weapon) inside `<HOST_ENTITY_STATE>` without allocating an AI actor slot. See [Entity vs AI State Trap](../03-traps/engine-reimplementation-traps.md#cod-sp-generic-entity-vs-ai-state). | `self attach(weaponModel, "tag_weapon_left");` *(source: `animscripts/shared.gsc:53`)* |
| `detachAll` | **Engine call** (entity · mutator) | `argc: 0` (method, 2 SP sites) | `<ENGINE_ENTITY_ATTACH>` | Executes `detach All` state mutation or action on the target receiver/world. | `self detachAll();` *(source: `character/_utility.gsc:29`)* |
| `getAttachModelName` | **Engine call** (entity · query) | `argc: 1` (method, 1 SP sites) | `<ENGINE_ENTITY_ATTACH>` | Queries `get Attach Model Name` state or computed value on the target receiver/world. | `info["attach"][i]["model"] = self getAttachModelName(i);` *(source: `character/_utility.gsc:54`)* |
| `getAttachSize` | **Engine call** (entity · query) | `argc: 0` (method, 1 SP sites) | `<ENGINE_ENTITY_ATTACH>` | Queries `get Attach Size` state or computed value on the target receiver/world. | `attachSize = self getAttachSize();` *(source: `character/_utility.gsc:51`)* |
| `getAttachTagName` | **Engine call** (entity · query) | `argc: 1` (method, 1 SP sites) | `<ENGINE_ENTITY_ATTACH>` | Queries `get Attach Tag Name` state or computed value on the target receiver/world. | `info["attach"][i]["tag"] = self getAttachTagName(i);` *(source: `character/_utility.gsc:55`)* |
| `setModel` | **Engine call** (entity · mutator) | `argc: 1` (method, 319 SP sites) | `<ENGINE_ENTITY_SET_MODEL>` | Executes `set Model` state mutation or action on the target receiver/world. | `self setModel(a[randomint(a.size)]);` *(source: `character/_utility.gsc:3`)* |

### Player, Client, Team & Menu (3)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `attackButtonPressed` | **Engine call** (player · query) | `argc: 0` (method, 1 SP sites) | `<ENGINE_PLAYER_STATE>` | Queries `attack Button Pressed` state or computed value on the target receiver/world. | `if(player attackButtonPressed())` *(source: `maps/_briefing.gsc:98`)* |
| `setViewmodel` | **Engine call** (player · mutator) | `argc: 1` (method, 58 SP sites) | `<ENGINE_PLAYER_STATE>` | Executes `set Viewmodel` state mutation or action on the target receiver/world. | `self setViewmodel("xmodel/viewmodel_hands_us");` *(source: `character/mp_allies_default.gsc:6`)* |
| `useButtonPressed` | **Engine call** (player · query) | `argc: 0` (method, 2 SP sites) | `<ENGINE_PLAYER_STATE>` | Queries `use Button Pressed` state or computed value on the target receiver/world. | `while(self useButtonPressed() != true)` *(source: `maps/mp/gametypes/bel.gsc:1136`)* |

### Weapons, Projectiles & Damage (9)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `bulletTrace` | **Engine call** (Global · query) | `argc: 4` | `<ENGINE_COMBAT_PHYSICS>` | Performs a raycast `(start, end, hitCharacters, ignoreEntity)` and returns a struct (`fraction`, `position`, `entity`, `surfacetype`, `normal`). | `nClearPlayer = bullettrace(nGunPos, nPlayerPos, 1, eMG42);` *(source: `maps/_tankmg42.gsc:161`)* |
| `getCurrentWeapon` | **Engine call** (player · query) | `argc: 0` (method, 7 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Queries `get Current Weapon` state or computed value on the target receiver/world. | `weapon = genWeaponType (level.player getcurrentweapon());` *(source: `maps/_load.gsc:1599`)* |
| `getweaponslotweapon` | **Engine call** (player · query) | `argc: 1` (method, 7 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Queries `getweaponslotweapon` state or computed value on the target receiver/world. | `primary = genWeaponType (level.player getweaponslotweapon("primary"));` *(source: `maps/_load.gsc:1600`)* |
| `giveMaxAmmo` | **Engine call** (player · mutator) | `argc: 1` (method, 4 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Executes `give Max Ammo` state mutation or action on the target receiver/world. | `level.player giveMaxAmmo(weapons[i]);` *(source: `maps/_loadout.gsc:629`)* |
| `giveWeapon` | **Engine call** (player · mutator) | `argc: 1` (method, 108 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Executes `give Weapon` state mutation or action on the target receiver/world. | `level.player giveWeapon("panzerfaust");` *(source: `maps/_load.gsc:1641`)* |
| `radiusDamage` | **Engine call** (Global · mutator) | `argc: 4` | `<ENGINE_COMBAT_PHYSICS>` | Applies spherical explosive damage `(origin, radius, maxDamage, minDamage)` to players, AI, and `trigger_damage` brush volumes. | `radiusDamage (self gettagorigin("tag_player"), 245, 200, 100);` *(source: `maps/_truck.gsc:475`)* |
| `setWeaponSlotWeapon` | **Engine call** (player · mutator) | `argc: 2` (method, 2 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Executes `set Weapon Slot Weapon` state mutation or action on the target receiver/world. | `level.player setWeaponSlotWeapon("primaryb", "thompson");` *(source: `maps/carride.gsc:628`)* |
| `switchToWeapon` | **Engine call** (player · mutator) | `argc: 1` (method, 32 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Executes `switch To Weapon` state mutation or action on the target receiver/world. | `level.player switchToWeapon("panzerfaust");` *(source: `maps/_load.gsc:1642`)* |
| `takeweapon` | **Engine call** (player · mutator) | `argc: 1` (method, 14 SP sites) | `<ENGINE_COMBAT_PHYSICS>` | Executes `takeweapon` state mutation or action on the target receiver/world. | `level.player takeWeapon(playerWeapon[0]);` *(source: `maps/_load.gsc:1639`)* |

### Entities, Geometry & Motion (19)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `delete` | **Engine call** (entity · mutator) | `argc: 0` (method, 377 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `delete` state mutation or action on the target receiver/world. | `level._health_queue[level._health_queue_num] delete();` *(source: `maps/_spawner.gsc:506`)* |
| `getent` | **Engine call** (Global · query) | `argc: 1/2` (builtin, 1005 SP sites) | `<ENGINE_ENTITY_WORLD>` | Finds a single entity matching `(value, key)` (e.g. `targetname`); errors if multiple entities match. | `anim.player = getent("player", "classname" );` *(source: `animscripts/utility.gsc:570`)* |
| `getentarray` | **Engine call** (Global · query) | `argc: 2` (builtin, 587 SP sites) | `<ENGINE_ENTITY_WORLD>` | Returns an array of all entities matching `(value, key)`. | `target = getentarray (level.player_covertrigger.target, "targetname");` *(source: `maps/_mg42.gsc:507`)* |
| `getEntityNumber` | **Engine call** (entity · query) | `argc: 0` (method, 15 SP sites) | `<ENGINE_ENTITY_WORLD>` | Queries `get Entity Number` state or computed value on the target receiver/world. | `myNum = self getEntityNumber();` *(source: `animscripts/combat.gsc:332`)* |
| `getorigin` | **Engine call** (entity · query) | `argc: 0` (method, 123 SP sites) | `<ENGINE_ENTITY_WORLD>` | Queries `getorigin` state or computed value on the target receiver/world. | `newrange = distance (level.player getorigin(), array[i].bomb.origin);` *(source: `maps/_bombs.gsc:152`)* |
| `hide` | **Engine call** (entity · mutator) | `argc: 0` (method, 69 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `hide` state mutation or action on the target receiver/world. | `level.panzerfaustthing hide();` *(source: `maps/_truckridewaters.gsc:410`)* |
| `isalive` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Returns `1` if the entity is a living player or active non-dead AI; returns `0` (never kills the script thread) on deleted or non-AI entities. | `while ( (isalive (level.moody)) && (level.flags["GetLoc"] == true) )` *(source: `maps/brecourt.gsc:941`)* |
| `istouching` | **Engine call** (entity · query) | `argc: 1` (method, 103 SP sites) | `<ENGINE_ENTITY_WORLD>` | Queries `istouching` state or computed value on the target receiver/world. | `if(level.player istouching(nBiastrigger) && t==0)` *(source: `maps/pegasusnight.gsc:493`)* |
| `linkto` | **Engine call** (entity · mutator) | `argc: 1/2/4` (method, 115 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `linkto` state mutation or action on the target receiver/world. | `self linkto (group, self.tag, (0,0,0), (0,0,0));` *(source: `maps/_drones.gsc:120`)* |
| `moveGravity` | **Engine call** (entity · mutator) | `argc: 2` (method, 7 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `move Gravity` state mutation or action on the target receiver/world. | `self moveGravity ((x, y, z), 12);` *(source: `maps/_utility.gsc:810`)* |
| `moveto` | **Engine call** (entity · mutator) | `argc: 2/3/4` (method, 31 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `moveto` state mutation or action on the target receiver/world. | `self moveto (org, 0.15);` *(source: `maps/_drones.gsc:137`)* |
| `notsolid` | **Engine call** (entity · mutator) | `argc: 0` (method, 21 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `notsolid` state mutation or action on the target receiver/world. | `ents[i] notsolid();` *(source: `maps/_load.gsc:215`)* |
| `rotateVelocity` | **Engine call** (entity · mutator) | `argc: 2/4` (method, 3 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `rotate Velocity` state mutation or action on the target receiver/world. | `self rotateVelocity ((x,y,z), 12);` *(source: `maps/_utility.gsc:802`)* |
| `setHintString` | **Engine call** (entity · mutator) | `argc: 1` (method, 24 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `set Hint String` state mutation or action on the target receiver/world. | `self setHintString (&"SCRIPT_HINTSTR_PLANTEXPLOSIVES");` *(source: `maps/_bombs.gsc:171`)* |
| `show` | **Engine call** (entity · mutator) | `argc: 0` (method, 35 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `show` state mutation or action on the target receiver/world. | `self.pfmodel[level.pfmodelcycle] show();` *(source: `maps/_truckridewaters.gsc:473`)* |
| `solid` | **Engine call** (entity · mutator) | `argc: 0` (method, 11 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `solid` state mutation or action on the target receiver/world. | `blocker[i] solid();` *(source: `maps/airfield.gsc:300`)* |
| `spawn` | **Engine call** (Global · mutator) | `argc: 2/3 (SP: 2..5 for trigger_radius)` | `<ENGINE_ENTITY_SPAWN>` | Spawns a runtime entity (`script_model`, `script_origin`, `trigger_radius`, item/weapon) at `origin` with optional spawnflags/radius/height. | `model = spawn ("script_model", self . origin + (0,0,64) );` *(source: `animscripts/death.gsc:480`)* |
| `spawnstruct` | **Engine call** (Global · mutator) | `argc: 0` (builtin, 31 SP sites) | `<VM_STRUCT_ALLOC>` | Executes `spawnstruct` state mutation or action on the target receiver/world. | `level.vehicle[level.vehiclecount] = spawnstruct();` *(source: `maps/_vehiclespawn.gsc:10`)* |
| `unlink` | **Engine call** (entity · mutator) | `argc: 0` (method, 48 SP sites) | `<ENGINE_ENTITY_WORLD>` | Executes `unlink` state mutation or action on the target receiver/world. | `level.player unlink();` *(source: `maps/_load.gsc:1259`)* |

### HUD, HudElem & Objectives (11)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `destroy` | **Engine call** (hud · mutator) | `argc: 0` (method, 18 SP sites) | `<ENGINE_NATIVE_CALL>` | Executes `destroy` state mutation or action on the target receiver/world. | `level.bombstopwatch destroy();` *(source: `maps/_bombs.gsc:202`)* |
| `fadeOverTime` | **Engine call** (hud · mutator) | `argc: 1` (method, 19 SP sites) | `<ENGINE_UI_HUD>` | Executes `fade Over Time` state mutation or action on the target receiver/world. | `level.imageA fadeOverTime(level.briefing_fadeInTime);` *(source: `maps/_briefing.gsc:117`)* |
| `iprintln` | **Engine call** (Global / player · mutator) | `argc: 1/2/3 (variadic format args in SP)` | `<ENGINE_UI_HUD>` | Executes `iprintln` state mutation or action on the target receiver/world. | `self iprintln(&"MPSCRIPT_M1A1_CARBINE_IS_A_RESTRICTED");` *(source: `maps/mp/gametypes/_teams.gsc:969`)* |
| `iprintlnbold` | **Engine call** (Global / player · mutator) | `argc: 1/2 (variadic format args in SP)` | `<ENGINE_UI_HUD>` | Executes `iprintlnbold` state mutation or action on the target receiver/world. | `self iprintlnbold(&"PATCH_1_3_CANTJOINTEAM_ALLIED",&"PATCH_1_3_AMERICAN");` *(source: `maps/mp/gametypes/hq.gsc:452`)* |
| `newHudElem` | **Engine call** (Global · mutator) | `argc: 0` | `<ENGINE_UI_HUD>` | Executes `new Hud Elem` state mutation or action on the target receiver/world. | `level.bombstopwatch = newHudElem();` *(source: `maps/_bombs.gsc:203`)* |
| `objective_add` | **Engine call** (Global · mutator) | `argc: 3/4` | `<ENGINE_UI_HUD>` | Executes `objective add` state mutation or action on the target receiver/world. | `objective_add(4, "active", "", level.objectiveorigin);` *(source: `maps/pavlov.gsc:2393`)* |
| `objective_delete` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `objective delete` state mutation or action on the target receiver/world. | `objective_delete(self.objnum);` *(source: `maps/mp/gametypes/bel.gsc:1700`)* |
| `objective_position` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `objective position` state mutation or action on the target receiver/world. | `objective_position(3,level.moody.origin);` *(source: `maps/brecourt.gsc:747`)* |
| `setShader` | **Engine call** (hud · mutator) | `argc: 3` (method, 15 SP sites) | `<ENGINE_UI_HUD>` | Executes `set Shader` state mutation or action on the target receiver/world. | `level.blackscreen setShader("black", 640, 480);` *(source: `maps/_briefing.gsc:50`)* |
| `setText` | **Engine call** (hud · mutator) | `argc: 1` (method, 6 SP sites) | `<ENGINE_UI_HUD>` | Executes `set Text` state mutation or action on the target receiver/world. | `level.FiretoSkip settext (&"SCRIPT_FIRE_TO_SKIP");` *(source: `maps/_briefing.gsc:60`)* |
| `setTimer` | **Engine call** (hud · mutator) | `argc: 1` (method, 3 SP sites) | `<ENGINE_UI_HUD>` | Executes `set Timer` state mutation or action on the target receiver/world. | `level.clock setTimer(level.timelimit * 60);` *(source: `maps/mp/gametypes/bel.gsc:1153`)* |

### FX, Audio, Fog & Camera (9)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `ambientPlay` | **Engine call** (Global · mutator) | `argc: 1/2` (builtin, 8 SP sites) | `<ENGINE_AV_FX>` | Executes `ambient Play` state mutation or action on the target receiver/world. | `ambientPlay (level.ambient_track[trigger.ambient], 1);` *(source: `maps/_load.gsc:530`)* |
| `loadfx` | **Engine call** (Global · precache) | `argc: 1` (builtin, 357 SP sites) | `<ENGINE_AV_FX>` | Precaches `loadfx` asset at map initialization so runtime lookups resolve without stalls. | `level.drone_mortar[0] = loadfx ("fx/impacts/beach_mortar.efx");` *(source: `maps/_drones.gsc:4`)* |
| `playfx` | **Engine call** (Global · mutator) | `argc: 2/3` | `<ENGINE_AV_FX>` | Spawns a one-shot `.efx` particle effect at `(fxId, origin, forward, up)`. | `playfx ( level._effect[array["explosion"]], guy.scriptModel[i].origin);` *(source: `maps/_anim.gsc:516`)* |
| `playfxOnTag` | **Engine call** (Global · mutator) | `argc: 3` | `<ENGINE_AV_FX>` | Executes `playfx On Tag` state mutation or action on the target receiver/world. | `playfxOnTag ( level._effect[tag["effect"]], tag_owner, tag["tag"]);` *(source: `maps/_anim.gsc:467`)* |
| `playloopsound` | **Engine call** (entity · mutator) | `argc: 1/2` (method, 26 SP sites) | `<ENGINE_AV_FX>` | Executes `playloopsound` state mutation or action on the target receiver/world. | `self playloopsound ("flakpanzer_loop");` *(source: `maps/_scripted_turrets.gsc:758`)* |
| `playsound` | **Engine call** (entity · mutator) | `argc: 1/2/3` (method, 453 SP sites) | `<ENGINE_AV_FX>` | Executes `playsound` state mutation or action on the target receiver/world. | `self playsound ("weap_kar98k_rechamber");` *(source: `animscripts/combat.gsc:450`)* |
| `setCullFog` | **Engine call** (Global · mutator) | `argc: 6` | `<ENGINE_AV_FX>` | Executes `set Cull Fog` state mutation or action on the target receiver/world. | `setCullFog(0, 15000, .64, .64, .6, 0);` *(source: `maps/berlin.gsc:16`)* |
| `setExpFog` | **Engine call** (Global · mutator) | `argc: 5` | `<ENGINE_AV_FX>` | Executes `set Exp Fog` state mutation or action on the target receiver/world. | `setExpFog(.0000144, 0.5, 0.52, 0.70, 0);` *(source: `maps/airfield.gsc:121`)* |
| `stoploopsound` | **Engine call** (entity · mutator) | `argc: 0/1` (method, 16 SP sites) | `<ENGINE_AV_FX>` | Executes `stoploopsound` state mutation or action on the target receiver/world. | `self stoploopsound();` *(source: `maps/_scripted_turrets.gsc:486`)* |

### Precache (Asset Registration) (4)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `precacheItem` | **Engine call** (Global · precache) | `argc: 1` (builtin, 245 SP sites) | `<ENGINE_PRECACHE_ASSET>` | Precaches `precache Item` asset at map initialization so runtime lookups resolve without stalls. | `precacheItem("30cal");` *(source: `aitype/ally_airborne_30cal.gsc:83`)* |
| `precacheModel` | **Engine call** (Global · precache) | `argc: 1` (builtin, 1532 SP sites) | `<ENGINE_PRECACHE_ASSET>` | Precaches `precache Model` asset at map initialization so runtime lookups resolve without stalls. | `precacheModel(a[i]);` *(source: `character/_utility.gsc:9`)* |
| `precacheShader` | **Engine call** (Global · precache) | `argc: 1` (builtin, 84 SP sites) | `<ENGINE_UI_HUD>` | Precaches `precache Shader` asset at map initialization so runtime lookups resolve without stalls. | `precacheShader("hudStopwatch");` *(source: `maps/_bombs.gsc:20`)* |
| `precacheString` | **Engine call** (Global · precache) | `argc: 1` | `<ENGINE_PRECACHE_ASSET>` | Precaches `precache String` asset at map initialization so runtime lookups resolve without stalls. | `precacheString (&"SCRIPT_FIRE_TO_SKIP");` *(source: `maps/_briefing.gsc:8`)* |

### Math, Vectors & RNG (7)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `anglesToForward` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_ENTITY_WORLD>` | Queries `angles To Forward` state or computed value on the target receiver/world. | `forward = anglesToForward(guy.scriptModel[i].angles);` *(source: `maps/_anim.gsc:513`)* |
| `distance` | **Engine call** (Global · query) | `argc: 2` | `<ENGINE_AI_SUBSYSTEM>` | Returns the Euclidean distance between two 3D vectors `(v1, v2)`. | `newrange = distance (level.player getorigin(), array[i].bomb.origin);` *(source: `maps/_bombs.gsc:152`)* |
| `length` | **Engine call** (Global · query) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Queries `length` state or computed value on the target receiver/world. | `nPlayerProx = length(level.nRabbit.origin - level.player.origin);` *(source: `maps/pavlov.gsc:319`)* |
| `randomfloat` | **Engine call** (Global · query) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Queries `randomfloat` state or computed value on the target receiver/world. | `org.origin = level.player.origin + (0,0,randomfloat(100) - 50);` *(source: `maps/stalingrad.gsc:2217`)* |
| `randomint` | **Engine call** (Global · query) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Queries `randomint` state or computed value on the target receiver/world. | `self.run_index = randomint (level.scr_anim[animname]["run"].size);` *(source: `maps/_drones.gsc:106`)* |
| `vectornormalize` | **Engine call** (Global · query) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Queries `vectornormalize` state or computed value on the target receiver/world. | `ang = vectornormalize ( self.origin - level.player.origin );` *(source: `maps/stalingrad.gsc:2418`)* |
| `vectorToAngles` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_ENTITY_WORLD>` | Queries `vector To Angles` state or computed value on the target receiver/world. | `myYawFromPlayer = VectorToAngles(myPos - playerPos);` *(source: `animscripts/look.gsc:109`)* |

### Server, Level Flow, Cvar, System & Debug (6)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `getcvar` | **Engine call** (Global · query) | `argc: 1` (builtin, 205 SP sites) | `<ENGINE_SYSTEM_RUNTIME>` | Queries `getcvar` state or computed value on the target receiver/world. | `level.script = getcvar ("mapname");` *(source: `maps/_load.gsc:59`)* |
| `getCvarInt` | **Engine call** (Global · query) | `argc: 1` (builtin, 28 SP sites) | `<VM_MATH_INTRINSIC>` | Queries `get Cvar Int` state or computed value on the target receiver/world. | `level.scorelimit = getCvarInt("scr_bel_scorelimit");` *(source: `maps/mp/gametypes/bel.gsc:97`)* |
| `gettime` | **Engine call** (Global · query) | `argc: 0` | `<ENGINE_SYSTEM_RUNTIME>` | Queries `gettime` state or computed value on the target receiver/world. | `self . coverIdleSelectTime = GetTime ();` *(source: `animscripts/cover_left.gsc:33`)* |
| `isdefined` | **Engine call** (Global · query) | `argc: 1` (builtin, 2205 SP sites) | `<ENGINE_SYSTEM_RUNTIME>` | Queries `isdefined` state or computed value on the target receiver/world. | `if (!isDefined(person))							homemade_error = crap_out_now + please;` *(source: `animscripts/utility.gsc:496`)* |
| `println` | **Engine call** (Global · mutator) | `argc: 1..14 (variadic)` | `<VM_MATH_INTRINSIC>` | Writes 1 to 14 concatenated values (strings, numbers, vectors) to the server console and log. | `println("nPOP = ",level.nEnemyPop);` *(source: `maps/pegasusday.gsc:3130`)* |
| `setCvar` | **Engine call** (Global · mutator) | `argc: 2` (builtin, 190 SP sites) | `<ENGINE_SYSTEM_RUNTIME>` | Executes `set Cvar` state mutation or action on the target receiver/world. | `setCvar("sv_hostname", level.hostname);` *(source: `maps/mp/gametypes/_teams.gsc:466`)* |
