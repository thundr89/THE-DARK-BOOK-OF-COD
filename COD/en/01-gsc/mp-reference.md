# Multiplayer GSC Reference (120 Scripts · 9 Helper Groups · 54 MP-Only Engine Calls)

> Shared SP ∩ MP calls (74) are documented once in [`shared-api.md`](shared-api.md).

## 1. MP Entry Channels
1. **Map Script:** `maps/mp/mp_<map>.gsc::main()` (16 stock MP maps)
2. **Gametype Script:** `maps/mp/gametypes/<mode>.gsc::main()` (`dm`, `tdm`, `sd`, `re`, `bel`, `hq`)
3. **Engine Callbacks:** `maps/mp/gametypes/_callbacksetup.gsc::CodeCallback_*` (`StartGameType`, `PlayerConnect`, `PlayerDisconnect`, `PlayerDamage`, `PlayerKilled`)

## 2. Primary MP Helper Calls (9 Modules)

| Helper Call | Classification | Purpose | Key Underlying Engine Calls | Example Call |
|---|---|---|---|---|
| `maps\mp\_load::main()` | **Helper call** | MP map bootstrapper (minefields + hiding initial exploder brushes). | `getentarray`, `hide`, `notsolid` | `maps\mp\_load::main();` |
| `maps\mp\_utility::exploder()` | **Helper call** | Activates `script_exploder` destructible groups (e.g. S&D bomb targets). | `show`, `hide`, `solid`, `notsolid`, `playfx` | `maps\mp\_utility::exploder(level.bombexploder);` |
| `maps\mp\_fx::loopfx()` | **Helper call** | Looping MP ambient particle coroutine. | `playfx` (+ `wait`) | `maps\mp\_fx::loopfx("smoke1", (174, 6973, 21), 0.4);` |
| `maps\mp\gametypes\_callbacksetup::SetupCallbacks()` | **Helper call** | Binds `level.callback*` pointers and `level.iDFLAGS_*` damage flags. | *(pure GSC)* | `maps\mp\gametypes\_callbacksetup::SetupCallbacks();` |
| `maps\mp\gametypes\_callbacksetup::AbortLevel()` | **Helper call** | Disables callbacks (`::callbackVoid`), falls back to DM, and exits the level. *(Note: present in patched retail `pak` versions, absent in earlier stock `_callbacksetup.gsc` — archive load order matters!)* | `println`, `setcvar`, `exitLevel` | `maps\mp\gametypes\_callbacksetup::AbortLevel();` |
| `maps\mp\gametypes\_spawnlogic::placeSpawnPoints()` | **Helper call** | Grounds all spawn points of a classname. | `getentarray`, `placeSpawnpoint` | `maps\mp\gametypes\_spawnlogic::placeSpawnPoints("mp_deathmatch_spawn");` |
| `maps\mp\gametypes\_spawnlogic::getSpawnpoint_*()` | **Helper call** | Selects safe spawn points avoiding telefrags. | `positionWouldTelefrag`, `distance`, `randomint` | `sp = maps\mp\gametypes\_spawnlogic::getSpawnpoint_Random(pts);` |
| `maps\mp\gametypes\_teams::modeltype()` | **Helper call** | Precaches and loads `mptype/*` team character models. | `precacheModel`, `setModel`, `attach` | `maps\mp\gametypes\_teams::modeltype();` |
| `maps\mp\gametypes\_gameobjects::main()` | **Helper call** | Removes entities whose `script_gameobjectname` does not match the active mode. | `getentarray`, `delete` | `maps\mp\gametypes\_gameobjects::main(allowed);` |

## 3. MP-Only Engine Calls (54 Calls)

### Animation, XAnim & Model Attachment (1)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `getAttachIgnoreCollision` | **Engine call** (entity · query) | `argc: 1` | `<ENGINE_ENTITY_ATTACH>` | Queries `get Attach Ignore Collision` state or computed value on the target receiver/world. | `info["attach"][i]["ignoreCollision"] = self getAttachIgnoreCollision(i);` *(source: `maps/mp/_utility.gsc:159`)* |

### Player, Client, Team & Menu (23)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `addtestclient` | **Engine call** (Global · mutator) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Executes `addtestclient` state mutation or action on the target receiver/world. | `ent[i] = addtestclient();` *(source: `maps/mp/gametypes/dm.gsc:1129`)* |
| `allowSpectateTeam` | **Engine call** (player · mutator) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Executes `allow Spectate Team` state mutation or action on the target receiver/world. | `self allowSpectateTeam("allies", true);` *(source: `maps/mp/gametypes/_teams.gsc:2404`)* |
| `announcement` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `announcement` state mutation or action on the target receiver/world. | `announcement(&"RE_OBJ_PICKED_UP", level.obj[self.script_objective_name]);` *(source: `maps/mp/gametypes/re.gsc:2095`)* |
| `clientAnnouncement` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `client Announcement` state mutation or action on the target receiver/world. | `clientAnnouncement(attacker, &"MPSCRIPT_FRIENDLY_FIRE_WILL_NOT");` *(source: `maps/mp/gametypes/bel.gsc:751`)* |
| `cloneplayer` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Executes `cloneplayer` state mutation or action on the target receiver/world. | `body = self cloneplayer();` *(source: `maps/mp/gametypes/bel.gsc:729`)* |
| `closeMenu` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_UI_HUD>` | Executes `close Menu` state mutation or action on the target receiver/world. | `player closeMenu();` *(source: `maps/mp/gametypes/bel.gsc:1206`)* |
| `getGuid` | **Engine call** (player · query) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Queries `get Guid` state or computed value on the target receiver/world. | `lpGuid = self getGuid();` *(source: `maps/mp/gametypes/bel.gsc:254`)* |
| `getTeamScore` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Queries `get Team Score` state or computed value on the target receiver/world. | `alliedscore = getTeamScore("allies");` *(source: `maps/mp/gametypes/hq.gsc:1322`)* |
| `getViewModel` | **Engine call** (player · query) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Queries `get View Model` state or computed value on the target receiver/world. | `info["viewmodel"] = self getViewModel();` *(source: `maps/mp/_utility.gsc:152`)* |
| `islookingat` | **Engine call** (player · query) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Queries `islookingat` state or computed value on the target receiver/world. | `if (self isLookingAt(trigger))` *(source: `maps/mp/gametypes/sd.gsc:890`)* |
| `isOnGround` | **Engine call** (player · query) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Queries `is On Ground` state or computed value on the target receiver/world. | `if(player isOnGround())` *(source: `maps/mp/gametypes/re.gsc:2296`)* |
| `isPlayer` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Queries `is Player` state or computed value on the target receiver/world. | `if((isPlayer(self)) && (self.sessionstate == "spectator"))` *(source: `maps/mp/gametypes/bel.gsc:1781`)* |
| `obituary` | **Engine call** (Global · mutator) | `argc: 4` | `<ENGINE_NATIVE_CALL>` | Executes `obituary` state mutation or action on the target receiver/world. | `obituary(self, attacker, sWeapon, sMeansOfDeath);` *(source: `maps/mp/gametypes/bel.gsc:722`)* |
| `openMenu` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `open Menu` state mutation or action on the target receiver/world. | `self openMenu(game["menu_weapon_allies"]);` *(source: `maps/mp/gametypes/_teams.gsc:2347`)* |
| `pingPlayer` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Executes `ping Player` state mutation or action on the target receiver/world. | `self pingPlayer();` *(source: `maps/mp/gametypes/_teams.gsc:2021`)* |
| `placeSpawnpoint` | **Engine call** (entity · mutator) | `argc: 0` | `<ENGINE_SPAWN_QUERY>` | Executes `place Spawnpoint` state mutation or action on the target receiver/world. | `spawnpoints[i] placeSpawnpoint();` *(source: `maps/mp/gametypes/bel.gsc:75`)* |
| `positionWouldTelefrag` | **Engine call** (Global · query) | `argc: 1` | `<ENGINE_SPAWN_QUERY>` | Queries `position Would Telefrag` state or computed value on the target receiver/world. | `if(!positionWouldTelefrag(spawnpoint.origin))` *(source: `maps/mp/gametypes/_spawnlogic.gsc:25`)* |
| `sayAll` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Executes `say All` state mutation or action on the target receiver/world. | `self sayAll(saytext);` *(source: `maps/mp/gametypes/_teams.gsc:2008`)* |
| `sayTeam` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Executes `say Team` state mutation or action on the target receiver/world. | `self sayTeam(saytext);` *(source: `maps/mp/gametypes/_teams.gsc:2020`)* |
| `setClientCvar` | **Engine call** (player · mutator) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Executes `set Client Cvar` state mutation or action on the target receiver/world. | `self setClientCvar("ui_weapontab", "1");` *(source: `maps/mp/gametypes/_teams.gsc:2342`)* |
| `setClientNameMode` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Executes `set Client Name Mode` state mutation or action on the target receiver/world. | `setClientNameMode("auto_change");` *(source: `maps/mp/gametypes/bel.gsc:236`)* |
| `setTeamScore` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Executes `set Team Score` state mutation or action on the target receiver/world. | `setTeamScore(team, level.scorelimit);` *(source: `maps/mp/gametypes/hq.gsc:1660`)* |
| `suicide` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Executes `suicide` state mutation or action on the target receiver/world. | `self suicide();` *(source: `maps/mp/gametypes/_teams.gsc:2322`)* |

### Weapons, Projectiles & Damage (7)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `disableWeapon` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_COMBAT_PHYSICS>` | Executes `disable Weapon` state mutation or action on the target receiver/world. | `other disableWeapon();` *(source: `maps/mp/gametypes/sd.gsc:2029`)* |
| `dropItem` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Executes `drop Item` state mutation or action on the target receiver/world. | `self dropItem(self getcurrentweapon());` *(source: `maps/mp/gametypes/bel.gsc:730`)* |
| `enableWeapon` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_COMBAT_PHYSICS>` | Executes `enable Weapon` state mutation or action on the target receiver/world. | `player enableWeapon();` *(source: `maps/mp/gametypes/sd.gsc:1483`)* |
| `finishPlayerDamage` | **Engine call** (player · mutator) | `argc: 9` | `<ENGINE_COMBAT_PHYSICS>` | Executes `finish Player Damage` state mutation or action on the target receiver/world. | `self finishPlayerDamage(eInflictor, eAttacker, iDamage, iDFlags, sMeansOfDeath, sWeapon, vPoint, vDir, sHitLoc);` *(source: `maps/mp/gametypes/dm.gsc:277`)* |
| `setSpawnWeapon` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_COMBAT_PHYSICS>` | Executes `set Spawn Weapon` state mutation or action on the target receiver/world. | `self setSpawnWeapon(self.pers["weapon"]);` *(source: `maps/mp/gametypes/bel.gsc:911`)* |
| `setWeaponSlotAmmo` | **Engine call** (player · mutator) | `argc: 2` | `<ENGINE_COMBAT_PHYSICS>` | Executes `set Weapon Slot Ammo` state mutation or action on the target receiver/world. | `self setWeaponSlotAmmo("primary", 999);` *(source: `maps/mp/gametypes/re.gsc:699`)* |
| `setWeaponSlotClipAmmo` | **Engine call** (player · mutator) | `argc: 2` | `<ENGINE_COMBAT_PHYSICS>` | Executes `set Weapon Slot Clip Ammo` state mutation or action on the target receiver/world. | `self setWeaponSlotClipAmmo("grenade", getWeaponBasedGrenadeCount(spawnweapon));` *(source: `maps/mp/gametypes/_teams.gsc:913`)* |

### HUD, HudElem & Objectives (10)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `newClientHudElem` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `new Client Hud Elem` state mutation or action on the target receiver/world. | `self.autobalance_notify = newClientHudElem(self);` *(source: `maps/mp/gametypes/_teams.gsc:2360`)* |
| `newTeamHudElem` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `new Team Hud Elem` state mutation or action on the target receiver/world. | `level.progressbar_axis_neutralize = newTeamHudElem("allies");` *(source: `maps/mp/gametypes/hq.gsc:1789`)* |
| `objective_icon` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `objective icon` state mutation or action on the target receiver/world. | `objective_icon(objnum,"gfx/hud/hud@objective_bel.tga");` *(source: `maps/mp/gametypes/bel.gsc:1720`)* |
| `objective_onEntity` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `objective on Entity` state mutation or action on the target receiver/world. | `objective_onEntity(self.objnum, other);` *(source: `maps/mp/gametypes/re.gsc:2111`)* |
| `objective_team` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_UI_HUD>` | Executes `objective team` state mutation or action on the target receiver/world. | `objective_team(objnum,"axis");` *(source: `maps/mp/gametypes/bel.gsc:1721`)* |
| `scaleOverTime` | **Engine call** (hud · mutator) | `argc: 3` | `<ENGINE_UI_HUD>` | Executes `scale Over Time` state mutation or action on the target receiver/world. | `other.progressbar scaleOverTime(level.planttime, level.barsize, 8);` *(source: `maps/mp/gametypes/sd.gsc:2025`)* |
| `setarchive` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Executes `setarchive` state mutation or action on the target receiver/world. | `setarchive(false);` *(source: `maps/mp/gametypes/bel.gsc:1353`)* |
| `setTenthsTimer` | **Engine call** (hud · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `set Tenths Timer` state mutation or action on the target receiver/world. | `self.kc_timer setTenthsTimer(self.archivetime - delay);` *(source: `maps/mp/gametypes/bel.gsc:2060`)* |
| `setTimerUp` | **Engine call** (hud · mutator) | `argc: 1` | `<ENGINE_UI_HUD>` | Executes `set Timer Up` state mutation or action on the target receiver/world. | `self.hud_clock setTimerUp(0);` *(source: `maps/mp/gametypes/bel.gsc:1672`)* |
| `setValue` | **Engine call** (hud · mutator) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Executes `set Value` state mutation or action on the target receiver/world. | `level.reinforcement_hud setValue(0);` *(source: `maps/mp/gametypes/hq.gsc:2264`)* |

### FX, Audio, Fog & Camera (1)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `playLocalSound` | **Engine call** (player · mutator) | `argc: 1` | `<ENGINE_AV_FX>` | Executes `play Local Sound` state mutation or action on the target receiver/world. | `player playLocalSound(alliedsoundalias);` *(source: `maps/mp/gametypes/_teams.gsc:2056`)* |

### Precache (Asset Registration) (3)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `precacheHeadIcon` | **Engine call** (Global · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | Precaches `precache Head Icon` asset at map initialization so runtime lookups resolve without stalls. | `precacheHeadIcon("gfx/hud/headicon@quickmessage");` *(source: `maps/mp/gametypes/_teams.gsc:358`)* |
| `precacheMenu` | **Engine call** (Global · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | Precaches `precache Menu` asset at map initialization so runtime lookups resolve without stalls. | `precacheMenu(game["menu_serverinfo"]);` *(source: `maps/mp/gametypes/bel.gsc:206`)* |
| `precacheStatusIcon` | **Engine call** (Global · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | Precaches `precache Status Icon` asset at map initialization so runtime lookups resolve without stalls. | `precacheStatusIcon("gfx/hud/hud@status_dead.tga");` *(source: `maps/mp/gametypes/bel.gsc:224`)* |

### Server, Level Flow, Cvar, System & Debug (9)

| Call | Classification | Parameters | Engine Placeholder | Description | Example Call |
|---|---|---|---|---|---|
| `autoDemoStart` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Executes `auto Demo Start` state mutation or action on the target receiver/world. | `self autoDemoStart();` *(source: `maps/mp/gametypes/sd.gsc:368`)* |
| `autoDemoStop` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Executes `auto Demo Stop` state mutation or action on the target receiver/world. | `player autoDemoStop();` *(source: `maps/mp/gametypes/sd.gsc:1468`)* |
| `autoScreenshot` | **Engine call** (player · mutator) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Executes `auto Screenshot` state mutation or action on the target receiver/world. | `player autoScreenshot();` *(source: `maps/mp/gametypes/sd.gsc:1670`)* |
| `exitLevel` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_SYSTEM_RUNTIME>` | Executes `exit Level` state mutation or action on the target receiver/world. | `exitLevel(false);` *(source: `maps/mp/gametypes/_callbacksetup.gsc:114`)* |
| `getCvarFloat` | **Engine call** (Global · query) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Queries `get Cvar Float` state or computed value on the target receiver/world. | `level.timelimit = getCvarFloat("scr_bel_timelimit");` *(source: `maps/mp/gametypes/bel.gsc:91`)* |
| `logPrint` | **Engine call** (Global · mutator) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Executes `log Print` state mutation or action on the target receiver/world. | `logPrint("J;" + lpGuid + ";" + lpselfnum + ";" + self.name + "\n");` *(source: `maps/mp/gametypes/bel.gsc:255`)* |
| `makeCvarServerInfo` | **Engine call** (Global · mutator) | `argc: 2` | `<ENGINE_SYSTEM_RUNTIME>` | Executes `make Cvar Server Info` state mutation or action on the target receiver/world. | `makeCvarServerInfo("ui_hostname", "CoDHost");` *(source: `maps/mp/gametypes/_teams.gsc:468`)* |
| `map_restart` | **Engine call** (Global · mutator) | `argc: 1` | `<ENGINE_SYSTEM_RUNTIME>` | Executes `map restart` state mutation or action on the target receiver/world. | `map_restart(true);` *(source: `maps/mp/gametypes/re.gsc:1722`)* |
| `resettimeout` | **Engine call** (Global · mutator) | `argc: 0` | `<ENGINE_SYSTEM_RUNTIME>` | Executes `resettimeout` state mutation or action on the target receiver/world. | `resettimeout();` *(source: `maps/mp/gametypes/bel.gsc:847`)* |
