# Multiplayer GSC Referencia (120 szkript · 9 Helper csoport · 54 MP-only Engine Call)

> A 74 közös (SP ∩ MP) hívás deduplikálva a [`shared-api.md`](shared-api.md) dokumentumban található.

## 1. MP Belépési Csatornák
1. **Pálya szkript:** `maps/mp/mp_<pálya>.gsc::main()` (16 gyári MP pálya)
2. **Játékmód szkript:** `maps/mp/gametypes/<mód>.gsc::main()` (`dm`, `tdm`, `sd`, `re`, `bel`, `hq`)
3. **Engine callbackek:** `maps/mp/gametypes/_callbacksetup.gsc::CodeCallback_*` (`StartGameType`, `PlayerConnect`, `PlayerDisconnect`, `PlayerDamage`, `PlayerKilled`)

## 2. Fő MP Helper Call-ok (9 modul)

| Helper Call | Besorolás | Leírás | Alatta lévő fő Engine Call-ok | Gyári példa |
|---|---|---|---|---|
| `maps\mp\_load::main()` | **Helper call** | MP pálya bootstrapper (aknamezők + exploder brushok elrejtése). | `getentarray`, `hide`, `notsolid` | `maps\mp\_load::main();` |
| `maps\mp\_utility::exploder()` | **Helper call** | `script_exploder` rombolható elemek aktiválása (pl. S&D bomba). | `show`, `hide`, `solid`, `notsolid`, `playfx` | `maps\mp\_utility::exploder(level.bombexploder);` |
| `maps\mp\_fx::loopfx()` | **Helper call** | Ismétlődő MP környezeti FX korutin. | `playfx` (+ `wait`) | `maps\mp\_fx::loopfx("smoke1", (174, 6973, 21), 0.4);` |
| `maps\mp\gametypes\_callbacksetup::SetupCallbacks()` | **Helper call** | Beköti a `level.callback*` pointereket és `level.iDFLAGS_*` flageket. | *(tiszta GSC)* | `maps\mp\gametypes\_callbacksetup::SetupCallbacks();` |
| `maps\mp\gametypes\_callbacksetup::AbortLevel()` | **Helper call** | Tiltja a callbackeket (`::callbackVoid`), DM-re vált és kilép a pályáról. *(Megjegyzés: a későbbi/patchelt retail `pak` változatban szerepel, a korábbiban nem — az archívum-betöltési sorrend számít!)* | `println`, `setcvar`, `exitLevel` | `maps\mp\gametypes\_callbacksetup::AbortLevel();` |
| `maps\mp\gametypes\_spawnlogic::placeSpawnPoints()` | **Helper call** | Talajra igazítja az adott `classname`-ű spawnpointokat. | `getentarray`, `placeSpawnpoint` | `maps\mp\gametypes\_spawnlogic::placeSpawnPoints("mp_deathmatch_spawn");` |
| `maps\mp\gametypes\_spawnlogic::getSpawnpoint_*()` | **Helper call** | Telefrag-mentes spawnpoint választás. | `positionWouldTelefrag`, `distance`, `randomint` | `sp = maps\mp\gametypes\_spawnlogic::getSpawnpoint_Random(pts);` |
| `maps\mp\gametypes\_teams::modeltype()` | **Helper call** | `mptype/*` csapat-karaktermodellek precache és betöltése. | `precacheModel`, `setModel`, `attach` | `maps\mp\gametypes\_teams::modeltype();` |
| `maps\mp\gametypes\_gameobjects::main()` | **Helper call** | Törli az aktív játékmódhoz nem tartozó `script_gameobjectname` entitásokat. | `getentarray`, `delete` | `maps\mp\gametypes\_gameobjects::main(allowed);` |

## 3. MP-only Engine Call-ok (54 hívás)

### Animáció, XAnim & Modell-csatolás (1)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `getAttachIgnoreCollision` | **Engine call** (ent · lekérdező) | `argc: 1` | `<ENGINE_ENTITY_ATTACH>` | Lekérdezi, hogy az `i`-edik csatolt XModel figyelmen kívül hagyja-e az ütközést. | `info["attach"][i]["ignoreCollision"] = self getAttachIgnoreCollision(i);` *(forrás: `maps/mp/_utility.gsc:159`)* |

### Játékos, Kliens, Csapat & Menü (23)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `addtestclient` | **Engine call** (Globális · módosító) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Teszt bot/kliens entitás létrehozása MP szerveren (teszteléshez). | `ent[i] = addtestclient();` *(forrás: `maps/mp/gametypes/dm.gsc:1129`)* |
| `allowSpectateTeam` | **Engine call** (player · módosító) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Engedélyezi vagy tiltja, hogy a néző (spectator) az adott csapatot (`allies`, `axis`, `freelook`, `none`) figyelje. | `self allowSpectateTeam("allies", true);` *(forrás: `maps/mp/gametypes/_teams.gsc:2404`)* |
| `announcement` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | Központi szerver-bejelentés küldése minden kliensnek. | `announcement(&"RE_OBJ_PICKED_UP", level.obj[self.script_objective_name]);` *(forrás: `maps/mp/gametypes/re.gsc:2095`)* |
| `clientAnnouncement` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | Célzott bejelentés küldése egyetlen megadott kliensnek. | `clientAnnouncement(attacker, &"MPSCRIPT_FRIENDLY_FIRE_WILL_NOT");` *(forrás: `maps/mp/gametypes/bel.gsc:751`)* |
| `cloneplayer` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Holttest (corpse) entitás klónozása a halott játékos aktuális pózával és modelljével. | `body = self cloneplayer();` *(forrás: `maps/mp/gametypes/bel.gsc:729`)* |
| `closeMenu` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_UI_HUD>` | Bezárja a játékos képernyőjén nyitott `.menu` ablakot. | `player closeMenu();` *(forrás: `maps/mp/gametypes/bel.gsc:1206`)* |
| `getGuid` | **Engine call** (player · lekérdező) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Visszaadja a kliens egyedi PunkBuster/CD-key GUID azonosítóját. | `lpGuid = self getGuid();` *(forrás: `maps/mp/gametypes/bel.gsc:254`)* |
| `getTeamScore` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Visszaadja a megadott csapat (`allies` / `axis`) aktuális pontszámát. | `alliedscore = getTeamScore("allies");` *(forrás: `maps/mp/gametypes/hq.gsc:1322`)* |
| `getViewModel` | **Engine call** (player · lekérdező) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Visszaadja a játékos aktuális első személyű `viewmodel` nevét. | `info["viewmodel"] = self getViewModel();` *(forrás: `maps/mp/_utility.gsc:152`)* |
| `islookingat` | **Engine call** (player · lekérdező) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Igazat ad vissza, ha a játékos célkeresztje a megadott entitásra néz. | `if (self isLookingAt(trigger))` *(forrás: `maps/mp/gametypes/sd.gsc:890`)* |
| `isOnGround` | **Engine call** (player · lekérdező) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Igazat ad vissza, ha a játékos talajon áll (nem ugrás/esés közben van). | `if(player isOnGround())` *(forrás: `maps/mp/gametypes/re.gsc:2296`)* |
| `isPlayer` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Igazat ad vissza, ha az entitás játékos kliens. | `if((isPlayer(self)) && (self.sessionstate == "spectator"))` *(forrás: `maps/mp/gametypes/bel.gsc:1781`)* |
| `obituary` | **Engine call** (Globális · módosító) | `argc: 4` | `<ENGINE_NATIVE_CALL>` | Killfeed bejegyzés küldése minden kliensnek `(áldozat, támadó, fegyver, halálnem)`. | `obituary(self, attacker, sWeapon, sMeansOfDeath);` *(forrás: `maps/mp/gametypes/bel.gsc:722`)* |
| `openMenu` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Megnyit egy `.menu` ablakot a kliensen (pl. csapat- vagy fegyverválasztó; válasz: `menuresponse` notify). | `self openMenu(game["menu_weapon_allies"]);` *(forrás: `maps/mp/gametypes/_teams.gsc:2347`)* |
| `pingPlayer` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_PLAYER_STATE>` | Rövid iránytű-villanást (ping) küld a játékos pozícióján a csapattársaknak. | `self pingPlayer();` *(forrás: `maps/mp/gametypes/_teams.gsc:2021`)* |
| `placeSpawnpoint` | **Engine call** (ent · módosító) | `argc: 0` | `<ENGINE_SPAWN_QUERY>` | A talajra igazítja a spawnpoint entitást doboz-sweeppel (megelőzve a lebegést/beszorulást). | `spawnpoints[i] placeSpawnpoint();` *(forrás: `maps/mp/gametypes/bel.gsc:75`)* |
| `positionWouldTelefrag` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_SPAWN_QUERY>` | Igazat ad vissza, ha egy játékos adott pozícióba spawnolása átfedne egy másik élő játékossal. | `if(!positionWouldTelefrag(spawnpoint.origin))` *(forrás: `maps/mp/gametypes/_spawnlogic.gsc:25`)* |
| `sayAll` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Globális chat üzenet küldése a játékos nevében mindenki számára. | `self sayAll(saytext);` *(forrás: `maps/mp/gametypes/_teams.gsc:2008`)* |
| `sayTeam` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Csapatszintű chat üzenet küldése a játékos nevében. | `self sayTeam(saytext);` *(forrás: `maps/mp/gametypes/_teams.gsc:2020`)* |
| `setClientCvar` | **Engine call** (player · módosító) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Kliensoldali cvar értékének beállítása a szerverről (pl. UI menü állapotokhoz). | `self setClientCvar("ui_weapontab", "1");` *(forrás: `maps/mp/gametypes/_teams.gsc:2342`)* |
| `setClientNameMode` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Beállítja a kliensnevek megjelenítési módját (`auto_change`, `manual_change`). | `setClientNameMode("auto_change");` *(forrás: `maps/mp/gametypes/bel.gsc:236`)* |
| `setTeamScore` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_PLAYER_STATE>` | Beállítja egy csapat (`allies`/`axis`) pontszámát a scoreboardon. | `setTeamScore(team, level.scorelimit);` *(forrás: `maps/mp/gametypes/hq.gsc:1660`)* |
| `suicide` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Azonnali öngyilkosságot hajt végre a játékoson (kiváltja a `PlayerKilled` callbacket). | `self suicide();` *(forrás: `maps/mp/gametypes/_teams.gsc:2322`)* |

### Fegyverek, Lövedékek & Sebzés (7)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `disableWeapon` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_COMBAT_PHYSICS>` | Letiltja a játékos fegyverhasználatát (pl. bomba élesítése közben). | `other disableWeapon();` *(forrás: `maps/mp/gametypes/sd.gsc:2029`)* |
| `dropItem` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Eldobja a játékos megadott fegyverét/tárgyát felvehető pickupként a pályára. | `self dropItem(self getcurrentweapon());` *(forrás: `maps/mp/gametypes/bel.gsc:730`)* |
| `enableWeapon` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_COMBAT_PHYSICS>` | Visszakapcsolja a játékos fegyverhasználatát (`disableWeapon()` párja). | `player enableWeapon();` *(forrás: `maps/mp/gametypes/sd.gsc:1483`)* |
| `finishPlayerDamage` | **Engine call** (player · módosító) | `argc: 9` | `<ENGINE_COMBAT_PHYSICS>` | Végrehajtja a tényleges sebzést, knockback-et és életerő-levonást a `Callback_PlayerDamage`-ből. | `self finishPlayerDamage(eInflictor, eAttacker, iDamage, iDFlags, sMeansOfDeath, sWeapon, vPoint, vDir, sHitLoc);` *(forrás: `maps/mp/gametypes/dm.gsc:277`)* |
| `setSpawnWeapon` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_COMBAT_PHYSICS>` | Beállítja, melyik fegyver legyen azonnal a játékos kezében spawnoláskor. | `self setSpawnWeapon(self.pers["weapon"]);` *(forrás: `maps/mp/gametypes/bel.gsc:911`)* |
| `setWeaponSlotAmmo` | **Engine call** (player · módosító) | `argc: 2` | `<ENGINE_COMBAT_PHYSICS>` | Beállítja a megadott fegyver-slot tartalék lőszer mennyiségét. | `self setWeaponSlotAmmo("primary", 999);` *(forrás: `maps/mp/gametypes/re.gsc:699`)* |
| `setWeaponSlotClipAmmo` | **Engine call** (player · módosító) | `argc: 2` | `<ENGINE_COMBAT_PHYSICS>` | Beállítja a megadott fegyver-slot tárban lévő lőszer mennyiségét. | `self setWeaponSlotClipAmmo("grenade", getWeaponBasedGrenadeCount(spawnweapon));` *(forrás: `maps/mp/gametypes/_teams.gsc:913`)* |

### HUD, HudElem & Küldetéscélok (Objectives) (10)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `newClientHudElem` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Csak egyetlen játékos számára látható `HudElem` létrehozása. | `self.autobalance_notify = newClientHudElem(self);` *(forrás: `maps/mp/gametypes/_teams.gsc:2360`)* |
| `newTeamHudElem` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Csak egy adott csapat (`allies`/`axis`) számára látható `HudElem` létrehozása. | `level.progressbar_axis_neutralize = newTeamHudElem("allies");` *(forrás: `maps/mp/gametypes/hq.gsc:1789`)* |
| `objective_icon` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | Iránytű-ikon shader beállítása egy MP küldetéscélhoz. | `objective_icon(objnum,"gfx/hud/hud@objective_bel.tga");` *(forrás: `maps/mp/gametypes/bel.gsc:1720`)* |
| `objective_onEntity` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | A küldetéscél jelölőjét egy mozgó entitáshoz (pl. hordozott objektumhoz) köti. | `objective_onEntity(self.objnum, other);` *(forrás: `maps/mp/gametypes/re.gsc:2111`)* |
| `objective_team` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | Csapatra szűri egy küldetéscél láthatóságát (`allies` / `axis` / `none`). | `objective_team(objnum,"axis");` *(forrás: `maps/mp/gametypes/bel.gsc:1721`)* |
| `scaleOverTime` | **Engine call** (hud · módosító) | `argc: 3` | `<ENGINE_UI_HUD>` | Időzített méret-animációt indít a `HudElem` szélességére/magasságára (pl. bomba progress bar). | `other.progressbar scaleOverTime(level.planttime, level.barsize, 8);` *(forrás: `maps/mp/gametypes/sd.gsc:2025`)* |
| `setarchive` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Engedélyezi/tiltja a killcam archiválást egy `HudElem` vagy állapot számára. | `setarchive(false);` *(forrás: `maps/mp/gametypes/bel.gsc:1353`)* |
| `setTenthsTimer` | **Engine call** (hud · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Tizedmásodperces pontosságú visszaszámláló indítása egy `HudElem`-en. | `self.kc_timer setTenthsTimer(self.archivetime - delay);` *(forrás: `maps/mp/gametypes/bel.gsc:2060`)* |
| `setTimerUp` | **Engine call** (hud · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Felfelé számoló stopperóra indítása egy `HudElem`-en. | `self.hud_clock setTimerUp(0);` *(forrás: `maps/mp/gametypes/bel.gsc:1672`)* |
| `setValue` | **Engine call** (hud · módosító) | `argc: 1` | `<ENGINE_NATIVE_CALL>` | Numerikus érték megjelenítése egy `HudElem`-en (pl. pontszám, hátralévő játékosok). | `level.reinforcement_hud setValue(0);` *(forrás: `maps/mp/gametypes/hq.gsc:2264`)* |

### FX, Hang, Köd & Kamera (1)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `playLocalSound` | **Engine call** (player · módosító) | `argc: 1` | `<ENGINE_AV_FX>` | Csak az adott kliens számára hallható 2D hang-alias lejátszása. | `player playLocalSound(alliedsoundalias);` *(forrás: `maps/mp/gametypes/_teams.gsc:2056`)* |

### Precache (Erőforrás-regisztráció) (3)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `precacheHeadIcon` | **Engine call** (Globális · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | Fej feletti csapat/státusz ikon shader előzetes betöltése. | `precacheHeadIcon("gfx/hud/headicon@quickmessage");` *(forrás: `maps/mp/gametypes/_teams.gsc:358`)* |
| `precacheMenu` | **Engine call** (Globális · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | GSC `scriptmenus/*.menu` fájl előzetes betöltése (`openMenu` előtt kötelező). | `precacheMenu(game["menu_serverinfo"]);` *(forrás: `maps/mp/gametypes/bel.gsc:206`)* |
| `precacheStatusIcon` | **Engine call** (Globális · precache) | `argc: 1` | `<ENGINE_UI_HUD>` | Scoreboard státuszikon shader előzetes betöltése (halott, bomba, stb.). | `precacheStatusIcon("gfx/hud/hud@status_dead.tga");` *(forrás: `maps/mp/gametypes/bel.gsc:224`)* |

### Szerver, Pályaváltás, Cvar, Rendszer & Debug (9)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `autoDemoStart` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Automatikus kliensoldali demófelvétel indítása (pl. SD meccsen). | `self autoDemoStart();` *(forrás: `maps/mp/gametypes/sd.gsc:368`)* |
| `autoDemoStop` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Automatikus kliensoldali demófelvétel leállítása. | `player autoDemoStop();` *(forrás: `maps/mp/gametypes/sd.gsc:1468`)* |
| `autoScreenshot` | **Engine call** (player · módosító) | `argc: 0` | `<ENGINE_NATIVE_CALL>` | Automatikus kliensoldali képernyőkép készítése (meccs/kör végén). | `player autoScreenshot();` *(forrás: `maps/mp/gametypes/sd.gsc:1670`)* |
| `exitLevel` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_SYSTEM_RUNTIME>` | Lezárja az aktuális MP meccset és továbblép a map rotáció következő pályájára. | `exitLevel(false);` *(forrás: `maps/mp/gametypes/_callbacksetup.gsc:114`)* |
| `getCvarFloat` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Konzolváltozó lebegőpontos (float) értékének kiolvasása. | `level.timelimit = getCvarFloat("scr_bel_timelimit");` *(forrás: `maps/mp/gametypes/bel.gsc:91`)* |
| `logPrint` | **Engine call** (Globális · módosító) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Strukturált meccsesemény írása a `games_mp.log` naplóba (kill/join/win statisztikákhoz). | `logPrint("J;" + lpGuid + ";" + lpselfnum + ";" + self.name + "\n");` *(forrás: `maps/mp/gametypes/bel.gsc:255`)* |
| `makeCvarServerInfo` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_SYSTEM_RUNTIME>` | Beállít egy cvart `CVAR_SERVERINFO` flagekkel, így megjelenik a szerverkeresőben. | `makeCvarServerInfo("ui_hostname", "CoDHost");` *(forrás: `maps/mp/gametypes/_teams.gsc:468`)* |
| `map_restart` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_SYSTEM_RUNTIME>` | Újraindítja az aktuális MP pályát (opcionálisan megtartva a `game[]` tömböt körváltáshoz). | `map_restart(true);` *(forrás: `maps/mp/gametypes/re.gsc:1722`)* |
| `resettimeout` | **Engine call** (Globális · módosító) | `argc: 0` | `<ENGINE_SYSTEM_RUNTIME>` | Nullázza a GSC VM végtelen-ciklus védelmi (instruction limit) számlálóját hosszú betöltő ciklusban. | `resettimeout();` *(forrás: `maps/mp/gametypes/bel.gsc:847`)* |
