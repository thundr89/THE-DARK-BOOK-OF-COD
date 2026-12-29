# Közös GSC API (SP ∩ MP)

## 1. Közös Helper Scriptek (SP ∩ MP, 4 fájl)

| Helper Call | Besorolás | SP / MP hívók | Leírás | Gyári példa |
|---|---|---:|---|---|
| `character/_utility.gsc` | **Helper call** | 345 / 55 | XModel tömb precache és véletlenszerű test/fej/sisak csatolás (`attachFromArray`, `precacheModelArray`, `setModelFromArray`). | `info = foley character\_utility::save();` |
| `xmodelalias/head_allied.gsc` | **Helper call** | 184 / 30 | Szövetséges katona fej-XModel tömböt ad vissza (`main()`). | `xmodelalias\head_allied::main()` |
| `xmodelalias/head_axis.gsc` | **Helper call** | 64 / 24 | Tengelyhatalmi katona fej-XModel tömböt ad vissza (`main()`). | `xmodelalias\head_axis::main()` |
| `xmodelalias/headwear_brit_airborne.gsc` | **Helper call** | 2 / 1 | Brit ejtőernyős sisak/fejfedő XModel tömb (`main()`). | `xmodelalias\headwear_brit_airborne::main()` |

## 2. Közös Engine Call-ok (SP ∩ MP, 74 hívás)

### Animáció, XAnim & Modell-csatolás (6)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `attach` | **Engine call** (ent · módosító) | `argc: 1/2/3` (method, 1410 SP hely) | `<ENGINE_ENTITY_ATTACH>` | XModel csatolása az entitás megadott tag/bone pontjára (pl. fej, sisak, fegyver). Lásd: [Entitás vs. AI állapot](../03-traps/engine-reimplementation-traps.md#cod-sp-generic-entity-vs-ai-state). | `self attach(weaponModel, "tag_weapon_left");` *(forrás: `animscripts/shared.gsc:53`)* |
| `detachAll` | **Engine call** (ent · módosító) | `argc: 0` (method, 2 SP hely) | `<ENGINE_ENTITY_ATTACH>` | Leválaszt minden csatolt XModel-t az entitásról. | `self detachAll();` *(forrás: `character/_utility.gsc:29`)* |
| `getAttachModelName` | **Engine call** (ent · lekérdező) | `argc: 1` (method, 1 SP hely) | `<ENGINE_ENTITY_ATTACH>` | Visszaadja az `i`-edik csatolt XModel nevét. | `info["attach"][i]["model"] = self getAttachModelName(i);` *(forrás: `character/_utility.gsc:54`)* |
| `getAttachSize` | **Engine call** (ent · lekérdező) | `argc: 0` (method, 1 SP hely) | `<ENGINE_ENTITY_ATTACH>` | Visszaadja az entitásra jelenleg csatolt XModel-ek számát. | `attachSize = self getAttachSize();` *(forrás: `character/_utility.gsc:51`)* |
| `getAttachTagName` | **Engine call** (ent · lekérdező) | `argc: 1` (method, 1 SP hely) | `<ENGINE_ENTITY_ATTACH>` | Visszaadja az `i`-edik csatolt XModel tag/csont nevét. | `info["attach"][i]["tag"] = self getAttachTagName(i);` *(forrás: `character/_utility.gsc:55`)* |
| `setModel` | **Engine call** (ent · módosító) | `argc: 1` (method, 319 SP hely) | `<ENGINE_ENTITY_SET_MODEL>` | Az entitás fő XModel-jének cseréje (előzetes `precacheModel` szükséges). | `self setModel(a[randomint(a.size)]);` *(forrás: `character/_utility.gsc:3`)* |

### Játékos, Kliens, Csapat & Menü (3)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `attackButtonPressed` | **Engine call** (player · lekérdező) | `argc: 0` (method, 1 SP hely) | `<ENGINE_PLAYER_STATE>` | Igazat ad vissza, ha a játékos épp nyomva tartja a tűz (attack) gombot. | `if(player attackButtonPressed())` *(forrás: `maps/_briefing.gsc:98`)* |
| `setViewmodel` | **Engine call** (player · módosító) | `argc: 1` (method, 58 SP hely) | `<ENGINE_PLAYER_STATE>` | A játékos első személyű kéz/kar modelljének (`viewmodel`) beállítása. | `self setViewmodel("xmodel/viewmodel_hands_us");` *(forrás: `character/mp_allies_default.gsc:6`)* |
| `useButtonPressed` | **Engine call** (player · lekérdező) | `argc: 0` (method, 2 SP hely) | `<ENGINE_PLAYER_STATE>` | Igazat ad vissza, ha a játékos épp nyomva tartja a használat (`+activate`, F) gombot. | `while(self useButtonPressed() != true)` *(forrás: `maps/mp/gametypes/bel.gsc:1136`)* |

### Fegyverek, Lövedékek & Sebzés (9)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `bulletTrace` | **Engine call** (Globális · lekérdező) | `argc: 4` | `<ENGINE_COMBAT_PHYSICS>` | Sugárkövetés (raycast) két 3D pont között; structot ad vissza (`fraction`, `position`, `entity`, `surfacetype`). | `nClearPlayer = bullettrace(nGunPos, nPlayerPos, 1, eMG42);` *(forrás: `maps/_tankmg42.gsc:161`)* |
| `getCurrentWeapon` | **Engine call** (player · lekérdező) | `argc: 0` (method, 7 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Visszaadja a játékos kezében lévő aktív fegyver azonosítóját. | `weapon = genWeaponType (level.player getcurrentweapon());` *(forrás: `maps/_load.gsc:1599`)* |
| `getweaponslotweapon` | **Engine call** (player · lekérdező) | `argc: 1` (method, 7 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Visszaadja a játékos adott fegyver-slotjában (`primary`, `primaryb`, `pistol`, `grenade`) lévő fegyver nevét. | `primary = genWeaponType (level.player getweaponslotweapon("primary"));` *(forrás: `maps/_load.gsc:1600`)* |
| `giveMaxAmmo` | **Engine call** (player · módosító) | `argc: 1` (method, 4 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Feltölti a megadott fegyver tartalék lőszerét a maximumra. | `level.player giveMaxAmmo(weapons[i]);` *(forrás: `maps/_loadout.gsc:629`)* |
| `giveWeapon` | **Engine call** (player · módosító) | `argc: 1` (method, 108 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Hozzáad egy fegyvert a játékos inventory-jához. | `level.player giveWeapon("panzerfaust");` *(forrás: `maps/_load.gsc:1641`)* |
| `radiusDamage` | **Engine call** (Globális · módosító) | `argc: 4` | `<ENGINE_COMBAT_PHYSICS>` | Gömb alakú robbanás-sebzést alkalmaz `(origin, radius, maxDmg, minDmg)` paraméterekkel. | `radiusDamage (self gettagorigin("tag_player"), 245, 200, 100);` *(forrás: `maps/_truck.gsc:475`)* |
| `setWeaponSlotWeapon` | **Engine call** (player · módosító) | `argc: 2` (method, 2 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Közvetlenül beállítja a játékos megadott fegyver-slotjának fegyverét. | `level.player setWeaponSlotWeapon("primaryb", "thompson");` *(forrás: `maps/carride.gsc:628`)* |
| `switchToWeapon` | **Engine call** (player · módosító) | `argc: 1` (method, 32 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Fegyverváltás kezdeményezése a megadott fegyverre. | `level.player switchToWeapon("panzerfaust");` *(forrás: `maps/_load.gsc:1642`)* |
| `takeweapon` | **Engine call** (player · módosító) | `argc: 1` (method, 14 SP hely) | `<ENGINE_COMBAT_PHYSICS>` | Eltávolít egy adott fegyvert a játékos inventory-jából. | `level.player takeWeapon(playerWeapon[0]);` *(forrás: `maps/_load.gsc:1639`)* |

### Entitások, Geometria & Mozgatás (19)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `delete` | **Engine call** (ent · módosító) | `argc: 0` (method, 377 SP hely) | `<ENGINE_ENTITY_WORLD>` | Azonnal törli az entitást a világból (GSC referenciák `undefined`-dá válnak). | `level._health_queue[level._health_queue_num] delete();` *(forrás: `maps/_spawner.gsc:506`)* |
| `getent` | **Engine call** (Globális · lekérdező) | `argc: 1/2` (builtin, 1005 SP hely) | `<ENGINE_ENTITY_WORLD>` | Egyetlen entitás keresése `(érték, kulcs)` alapján (pl. `targetname`); több találatnál hiba. | `anim.player = getent("player", "classname" );` *(forrás: `animscripts/utility.gsc:570`)* |
| `getentarray` | **Engine call** (Globális · lekérdező) | `argc: 2` (builtin, 587 SP hely) | `<ENGINE_ENTITY_WORLD>` | Az összes egyező entitás tömbjét adja vissza `(érték, kulcs)` alapján. | `target = getentarray (level.player_covertrigger.target, "targetname");` *(forrás: `maps/_mg42.gsc:507`)* |
| `getEntityNumber` | **Engine call** (ent · lekérdező) | `argc: 0` (method, 15 SP hely) | `<ENGINE_ENTITY_WORLD>` | Visszaadja az entitás motorbeli numerikus indexét (`entnum`). | `myNum = self getEntityNumber();` *(forrás: `animscripts/combat.gsc:332`)* |
| `getorigin` | **Engine call** (ent · lekérdező) | `argc: 0` (method, 123 SP hely) | `<ENGINE_ENTITY_WORLD>` | Visszaadja az entitás aktuális 3D világpozícióját `(x, y, z)`. | `newrange = distance (level.player getorigin(), array[i].bomb.origin);` *(forrás: `maps/_bombs.gsc:152`)* |
| `hide` | **Engine call** (ent · módosító) | `argc: 0` (method, 69 SP hely) | `<ENGINE_ENTITY_WORLD>` | Elrejti az entitás renderelt modelljét (az ütközést önmagában nem kapcsolja ki). | `level.panzerfaustthing hide();` *(forrás: `maps/_truckridewaters.gsc:410`)* |
| `isalive` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_PLAYER_STATE>` | Igazat ad vissza, ha a megadott entitás definiált és életben van (`health > 0`). | `while ( (isalive (level.moody)) && (level.flags["GetLoc"] == true) )` *(forrás: `maps/brecourt.gsc:941`)* |
| `istouching` | **Engine call** (ent · lekérdező) | `argc: 1` (method, 103 SP hely) | `<ENGINE_ENTITY_WORLD>` | Igazat ad vissza, ha az entitás bounding box-a átfed a megadott másik entitással (pl. triggerrel). | `if(level.player istouching(nBiastrigger) && t==0)` *(forrás: `maps/pegasusnight.gsc:493`)* |
| `linkto` | **Engine call** (ent · módosító) | `argc: 1/2/4` (method, 115 SP hely) | `<ENGINE_ENTITY_WORLD>` | Az entitást egy szülő entitáshoz (opcionálisan adott tag-hez és eltoláshoz) rögzíti. | `self linkto (group, self.tag, (0,0,0), (0,0,0));` *(forrás: `maps/_drones.gsc:120`)* |
| `moveGravity` | **Engine call** (ent · módosító) | `argc: 2` (method, 7 SP hely) | `<ENGINE_ENTITY_WORLD>` | Parabolikus, gravitációval gyorsuló mozgást indít az entitáson kezdősebességgel és időtartammal. | `self moveGravity ((x, y, z), 12);` *(forrás: `maps/_utility.gsc:810`)* |
| `moveto` | **Engine call** (ent · módosító) | `argc: 2/3/4` (method, 31 SP hely) | `<ENGINE_ENTITY_WORLD>` | Lineáris/gyorsított mozgást indít célpozícióra adott idő alatt (befejezéskor `movedone` notify). | `self moveto (org, 0.15);` *(forrás: `maps/_drones.gsc:137`)* |
| `notsolid` | **Engine call** (ent · módosító) | `argc: 0` (method, 21 SP hely) | `<ENGINE_ENTITY_WORLD>` | Kikapcsolja az entitás ütközését (átjárhatóvá teszi). | `ents[i] notsolid();` *(forrás: `maps/_load.gsc:215`)* |
| `rotateVelocity` | **Engine call** (ent · módosító) | `argc: 2/4` (method, 3 SP hely) | `<ENGINE_ENTITY_WORLD>` | Folyamatos szögsebességű forgatást indít `(pitch, yaw, roll)` sebességgel és időtartammal. | `self rotateVelocity ((x,y,z), 12);` *(forrás: `maps/_utility.gsc:802`)* |
| `setHintString` | **Engine call** (ent · módosító) | `argc: 1` (method, 24 SP hely) | `<ENGINE_ENTITY_WORLD>` | A `trigger_use` fölött megjelenő lokalizált használati tipp szövegének beállítása. | `self setHintString (&"SCRIPT_HINTSTR_PLANTEXPLOSIVES");` *(forrás: `maps/_bombs.gsc:171`)* |
| `show` | **Engine call** (ent · módosító) | `argc: 0` (method, 35 SP hely) | `<ENGINE_ENTITY_WORLD>` | Újra láthatóvá teszi a korábban `hide()`-dal elrejtett entitást. | `self.pfmodel[level.pfmodelcycle] show();` *(forrás: `maps/_truckridewaters.gsc:473`)* |
| `solid` | **Engine call** (ent · módosító) | `argc: 0` (method, 11 SP hely) | `<ENGINE_ENTITY_WORLD>` | Visszakapcsolja az entitás ütközését (`notsolid()` párja). | `blocker[i] solid();` *(forrás: `maps/airfield.gsc:300`)* |
| `spawn` | **Engine call** (Globális · módosító) | `argc: 2/3 (SP: 2..5 trigger_radius esetén)` | `<ENGINE_ENTITY_SPAWN>` | Új futásidejű entitás létrehozása `(classname, origin)` paraméterekkel (pl. `script_model`, `script_origin`). | `model = spawn ("script_model", self . origin + (0,0,64) );` *(forrás: `animscripts/death.gsc:480`)* |
| `spawnstruct` | **Engine call** (Globális · módosító) | `argc: 0` (builtin, 31 SP hely) | `<VM_STRUCT_ALLOC>` | Könnyűsúlyú, nem-világbeli GSC adatstruktúra (struct) létrehozása. | `level.vehicle[level.vehiclecount] = spawnstruct();` *(forrás: `maps/_vehiclespawn.gsc:10`)* |
| `unlink` | **Engine call** (ent · módosító) | `argc: 0` (method, 48 SP hely) | `<ENGINE_ENTITY_WORLD>` | Leválasztja az entitást a szülőjéről (`linkto()` párja). | `level.player unlink();` *(forrás: `maps/_load.gsc:1259`)* |

### HUD, HudElem & Küldetéscélok (Objectives) (11)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `destroy` | **Engine call** (hud · módosító) | `argc: 0` (method, 18 SP hely) | `<ENGINE_NATIVE_CALL>` | Megszünteti a `HudElem` objektumot és felszabadítja a HUD slotot. | `level.bombstopwatch destroy();` *(forrás: `maps/_bombs.gsc:202`)* |
| `fadeOverTime` | **Engine call** (hud · módosító) | `argc: 1` (method, 19 SP hely) | `<ENGINE_UI_HUD>` | Időzített áttűnést indít a HUD elem `alpha` és `color` értékeire. | `level.imageA fadeOverTime(level.briefing_fadeInTime);` *(forrás: `maps/_briefing.gsc:117`)* |
| `iprintln` | **Engine call** (Globális / player · módosító) | `argc: 1/2/3 (SP-ben változó formátum-paraméterek)` | `<ENGINE_UI_HUD>` | Üzenetet ír a képernyő bal oldali/alsó értesítési sávjára. | `self iprintln(&"MPSCRIPT_M1A1_CARBINE_IS_A_RESTRICTED");` *(forrás: `maps/mp/gametypes/_teams.gsc:969`)* |
| `iprintlnbold` | **Engine call** (Globális / player · módosító) | `argc: 1/2 (SP-ben változó formátum-paraméterek)` | `<ENGINE_UI_HUD>` | Kiemelt, középre igazított üzenetet jelenít meg a képernyőn. | `self iprintlnbold(&"PATCH_1_3_CANTJOINTEAM_ALLIED",&"PATCH_1_3_AMERICAN");` *(forrás: `maps/mp/gametypes/hq.gsc:452`)* |
| `newHudElem` | **Engine call** (Globális · módosító) | `argc: 0` | `<ENGINE_UI_HUD>` | Új globális (mindenki által látott) `HudElem` objektumot hoz létre. | `level.bombstopwatch = newHudElem();` *(forrás: `maps/_bombs.gsc:203`)* |
| `objective_add` | **Engine call** (Globális · módosító) | `argc: 3/4` | `<ENGINE_UI_HUD>` | Új küldetéscél (iránytű-jelölő) regisztrálása indexszel, állapottal, pozícióval/ikonnal. | `objective_add(4, "active", "", level.objectiveorigin);` *(forrás: `maps/pavlov.gsc:2393`)* |
| `objective_delete` | **Engine call** (Globális · módosító) | `argc: 1` | `<ENGINE_UI_HUD>` | Törli a megadott indexű küldetéscélt az iránytűről és a listából. | `objective_delete(self.objnum);` *(forrás: `maps/mp/gametypes/bel.gsc:1700`)* |
| `objective_position` | **Engine call** (Globális · módosító) | `argc: 2` | `<ENGINE_UI_HUD>` | Frissíti egy létező küldetéscél 3D világpozícióját. | `objective_position(3,level.moody.origin);` *(forrás: `maps/brecourt.gsc:747`)* |
| `setShader` | **Engine call** (hud · módosító) | `argc: 3` (method, 15 SP hely) | `<ENGINE_UI_HUD>` | Kép/shader, szélesség és magasság beállítása egy `HudElem`-en. | `level.blackscreen setShader("black", 640, 480);` *(forrás: `maps/_briefing.gsc:50`)* |
| `setText` | **Engine call** (hud · módosító) | `argc: 1` (method, 6 SP hely) | `<ENGINE_UI_HUD>` | Lokalizált szöveg megjelenítése egy `HudElem`-en. | `level.FiretoSkip settext (&"SCRIPT_FIRE_TO_SKIP");` *(forrás: `maps/_briefing.gsc:60`)* |
| `setTimer` | **Engine call** (hud · módosító) | `argc: 1` (method, 3 SP hely) | `<ENGINE_UI_HUD>` | Visszaszámláló óra indítása egy `HudElem`-en (másodpercben). | `level.clock setTimer(level.timelimit * 60);` *(forrás: `maps/mp/gametypes/bel.gsc:1153`)* |

### FX, Hang, Köd & Kamera (9)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `ambientPlay` | **Engine call** (Globális · módosító) | `argc: 1/2` (builtin, 8 SP hely) | `<ENGINE_AV_FX>` | Környezeti háttérhang (ambient track) lejátszása opcionális fade-in idővel. | `ambientPlay (level.ambient_track[trigger.ambient], 1);` *(forrás: `maps/_load.gsc:530`)* |
| `loadfx` | **Engine call** (Globális · precache) | `argc: 1` (builtin, 357 SP hely) | `<ENGINE_AV_FX>` | Betölt egy `.efx` effektfájlt és visszaadja a numerikus FX handle-t (`playfx`-hez). | `level.drone_mortar[0] = loadfx ("fx/impacts/beach_mortar.efx");` *(forrás: `maps/_drones.gsc:4`)* |
| `playfx` | **Engine call** (Globális · módosító) | `argc: 2/3` | `<ENGINE_AV_FX>` | Egyszeri részecskeeffekt lejátszása adott FX handle-lel, pozícióban és irányban. | `playfx ( level._effect[array["explosion"]], guy.scriptModel[i].origin);` *(forrás: `maps/_anim.gsc:516`)* |
| `playfxOnTag` | **Engine call** (Globális · módosító) | `argc: 3` | `<ENGINE_AV_FX>` | Részecskeeffekt lejátszása egy entitás megadott tag/csont pontjához kötve. | `playfxOnTag ( level._effect[tag["effect"]], tag_owner, tag["tag"]);` *(forrás: `maps/_anim.gsc:467`)* |
| `playloopsound` | **Engine call** (ent · módosító) | `argc: 1/2` (method, 26 SP hely) | `<ENGINE_AV_FX>` | Folyamatosan ismétlődő (looping) hang-alias indítása az entitáson. | `self playloopsound ("flakpanzer_loop");` *(forrás: `maps/_scripted_turrets.gsc:758`)* |
| `playsound` | **Engine call** (ent · módosító) | `argc: 1/2/3` (method, 453 SP hely) | `<ENGINE_AV_FX>` | Egyszeri hang-alias lejátszása az entitás pozíciójából (opcionális `sounddone` értesítéssel). | `self playsound ("weap_kar98k_rechamber");` *(forrás: `animscripts/combat.gsc:450`)* |
| `setCullFog` | **Engine call** (Globális · módosító) | `argc: 6` | `<ENGINE_AV_FX>` | Lineáris távolsági köd és cull-távolság beállítása `(near, far, r, g, b, transitionTime)`. | `setCullFog(0, 15000, .64, .64, .6, 0);` *(forrás: `maps/berlin.gsc:16`)* |
| `setExpFog` | **Engine call** (Globális · módosító) | `argc: 5` | `<ENGINE_AV_FX>` | Exponenciális távolsági köd beállítása `(density, r, g, b, transitionTime)`. | `setExpFog(.0000144, 0.5, 0.52, 0.70, 0);` *(forrás: `maps/airfield.gsc:121`)* |
| `stoploopsound` | **Engine call** (ent · módosító) | `argc: 0/1` (method, 16 SP hely) | `<ENGINE_AV_FX>` | Leállítja az entitáson futó `playLoopSound()` hangot. | `self stoploopsound();` *(forrás: `maps/_scripted_turrets.gsc:486`)* |

### Precache (Erőforrás-regisztráció) (4)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `precacheItem` | **Engine call** (Globális · precache) | `argc: 1` (builtin, 245 SP hely) | `<ENGINE_PRECACHE_ASSET>` | Fegyver vagy tárgy előzetes betöltése pályainduláskor (`main()` alatt kötelező). | `precacheItem("30cal");` *(forrás: `aitype/ally_airborne_30cal.gsc:83`)* |
| `precacheModel` | **Engine call** (Globális · precache) | `argc: 1` (builtin, 1532 SP hely) | `<ENGINE_PRECACHE_ASSET>` | XModel előzetes regisztrálása a modell-táblában (`setModel`/`attach` előtt). | `precacheModel(a[i]);` *(forrás: `character/_utility.gsc:9`)* |
| `precacheShader` | **Engine call** (Globális · precache) | `argc: 1` (builtin, 84 SP hely) | `<ENGINE_UI_HUD>` | 2D/HUD shader előzetes betöltése (`setShader` előtt). | `precacheShader("hudStopwatch");` *(forrás: `maps/_bombs.gsc:20`)* |
| `precacheString` | **Engine call** (Globális · precache) | `argc: 1` | `<ENGINE_PRECACHE_ASSET>` | Lokalizált `&"..."` string előzetes regisztrálása (`setText` / `iprintln` előtt). | `precacheString (&"SCRIPT_FIRE_TO_SKIP");` *(forrás: `maps/_briefing.gsc:8`)* |

### Matematika, Vektorok & Véletlenszám (7)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `anglesToForward` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_ENTITY_WORLD>` | Euler szögekből `(pitch, yaw, roll)` egységnyi előre mutató irányvektort számít. | `forward = anglesToForward(guy.scriptModel[i].angles);` *(forrás: `maps/_anim.gsc:513`)* |
| `distance` | **Engine call** (Globális · lekérdező) | `argc: 2` | `<ENGINE_AI_SUBSYSTEM>` | Két 3D vektor euklideszi távolságát adja vissza. | `newrange = distance (level.player getorigin(), array[i].bomb.origin);` *(forrás: `maps/_bombs.gsc:152`)* |
| `length` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Egy 3D vektor hosszát (normáját) számítja ki. | `nPlayerProx = length(level.nRabbit.origin - level.player.origin);` *(forrás: `maps/pavlov.gsc:319`)* |
| `randomfloat` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Véletlen lebegőpontos szám generálása `[0, max)` tartományban. | `org.origin = level.player.origin + (0,0,randomfloat(100) - 50);` *(forrás: `maps/stalingrad.gsc:2217`)* |
| `randomint` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Véletlen egész szám generálása `[0, max-1]` tartományban. | `self.run_index = randomint (level.scr_anim[animname]["run"].size);` *(forrás: `maps/_drones.gsc:106`)* |
| `vectornormalize` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<VM_MATH_INTRINSIC>` | Egy 3D vektort egység hosszúságúra (1.0) normál. | `ang = vectornormalize ( self.origin - level.player.origin );` *(forrás: `maps/stalingrad.gsc:2418`)* |
| `vectorToAngles` | **Engine call** (Globális · lekérdező) | `argc: 1` | `<ENGINE_ENTITY_WORLD>` | Irányvektorból Euler szögeket `(pitch, yaw, 0)` számít. | `myYawFromPlayer = VectorToAngles(myPos - playerPos);` *(forrás: `animscripts/look.gsc:109`)* |

### Szerver, Pályaváltás, Cvar, Rendszer & Debug (6)

| Hívás | Besorolás | Paraméterek | Engine Placeholder | Leírás | Gyári példa |
|---|---|---|---|---|---|
| `getcvar` | **Engine call** (Globális · lekérdező) | `argc: 1` (builtin, 205 SP hely) | `<ENGINE_SYSTEM_RUNTIME>` | Konzolváltozó (cvar) szöveges értékének kiolvasása. | `level.script = getcvar ("mapname");` *(forrás: `maps/_load.gsc:59`)* |
| `getCvarInt` | **Engine call** (Globális · lekérdező) | `argc: 1` (builtin, 28 SP hely) | `<VM_MATH_INTRINSIC>` | Konzolváltozó egész számként (int) történő kiolvasása. | `level.scorelimit = getCvarInt("scr_bel_scorelimit");` *(forrás: `maps/mp/gametypes/bel.gsc:97`)* |
| `gettime` | **Engine call** (Globális · lekérdező) | `argc: 0` | `<ENGINE_SYSTEM_RUNTIME>` | Visszaadja a pálya indulása óta eltelt időt milliszekundumban. | `self . coverIdleSelectTime = GetTime ();` *(forrás: `animscripts/cover_left.gsc:33`)* |
| `isdefined` | **Engine call** (Globális · lekérdező) | `argc: 1` (builtin, 2205 SP hely) | `<ENGINE_SYSTEM_RUNTIME>` | Igazat ad vissza, ha a változó/mező nem `undefined` (kötelező ellenőrzés feltételek előtt!). | `if (!isDefined(person))							homemade_error = crap_out_now + please;` *(forrás: `animscripts/utility.gsc:496`)* |
| `println` | **Engine call** (Globális · módosító) | `argc: 1..14 (változó számú)` | `<VM_MATH_INTRINSIC>` | Diagnosztikai szöveg kiírása a szerver konzolra és logfájlba. | `println("nPOP = ",level.nEnemyPop);` *(forrás: `maps/pegasusday.gsc:3130`)* |
| `setCvar` | **Engine call** (Globális · módosító) | `argc: 2` (builtin, 190 SP hely) | `<ENGINE_SYSTEM_RUNTIME>` | Konzolváltozó (cvar) értékének beállítása futásidőben. | `setCvar("sv_hostname", level.hostname);` *(forrás: `maps/mp/gametypes/_teams.gsc:466`)* |
