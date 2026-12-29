# Retail CoD1 (2003) Korpusz Sajátosságok

A 23 éves gyári CoD1 pályákba és szkriptekbe égetett nem triviális viselkedések, amelyeket minden kompatibilis motornak pontosan követnie kell.

Összes bejegyzés: **6**

---

## `cod-sp-spawner-default-count-one` — A `count` kulcs nélküli `actor_*` spawnerek alapértelmezett `count` értéke `1`

- **Kiváltó feltétel és megfigyelés:** A 33 gyári SP BSP-ben az 1 918 `actor_*` spawner sablon (`spawnflags & 1`) közül 1 214-nél hiányzik a `count` kulcs. A `maps/_spawner.gsc` már a `doSpawn()` előtt ellenőrzi a `while (self.count > 0)` feltételt.
- **Megelőző ellenőrzés és ellenpróba:** Mind a `<VM_FIELD_GET>`, mind az `<ENGINE_SPAWNER_EXEC>` adjon `1` alapértéket hiányzó `count` esetén az `actor_*` spawnerekre, megőrizve az explicit `0` és a 0-ra fogyasztott esetet.

---

## `cod-sp-animscripts-init-per-actor` — Az `animscripts/init.gsc::main()` globális `anim.*` táblákat és per-actor `self.*` mezőket is beállít

- **Kiváltó feltétel és megfigyelés:** Az `animscripts/init.gsc::main()` egyszeri `level` futtatása feltölti az `anim.*` táblát, de a per-actor mezők (`self.anim_pose`, `self.anim_gunHand`, `self.anim_StopCowering`) `undefined`-ok maradnak.
- **Megelőző ellenőrzés és ellenpróba:** Minden élő és dinamikusan spawnolt `actor_*` entitáson le kell futtatni az `animscripts/init.gsc::main()`-t az `aitype/*.gsc::main()` után.

---

## `cod-sp-numeric-vs-string-script-keys` — A BSP `script_*` kulcsok pontos `radiant/keys.txt` szerinti int/float/string típuskonverziót igényelnek

- **Kiváltó feltétel és megfigyelés:** A `29_ENTITIES` lumpban minden érték ASCII szöveg. Ha a `script_exploder`, `script_vehiclegroup`, `script_startingposition` vagy `script_hillgroup` stringként érkezik, elbuknak az egész összehasonlítások (`"7" != 7`) és a `0..size-1` tömbindexelések. Ezzel szemben a `script_namenumber` számjegyes értékei is lehetnek szöveges azonosítók.
- **Megelőző ellenőrzés és ellenpróba:** A `radiant/keys.txt` (`pak4.pk3`) és a teljes GSC korpusz alapján kell meghatározni minden `script_*` kulcs pontos típusát.

---

## `cod-sp-friendlychain-branching-starts` — A `trigger_friendlychain` targetname több kezdő node-ra is illeszkedhet (zsákutca + aktív ág)

- **Kiváltó feltétel és megfigyelés:** Több gyári SP pályán a friendlychain `target`-jére illeszkedő első BSP-találat egy `target` nélküli zsákutca `node_pathnode`, míg a második azonos `targetname`-ű node vezeti tovább a valódi láncot.
- **Megelőző ellenőrzés és ellenpróba:** A `trigger_friendlychain`-hez az összes illeszkedő kezdő node-ot el kell tárolni, és a lánckeresést mindegyikből el kell indítani BSP-sorrendtől függetlenül.

---

## `cod-sp-kar98k-scoped-weapon-class` — A gyári SP BSP-k `weapon_kar98k_scoped` és `weapon_kar98ksniper` osztálynevet is használnak

- **Kiváltó feltétel és megfigyelés:** Ha a fegyvernév-leképezés csak a `kar98ksniper` -> `kar98k_sniper` párt ismeri, a `weapon_kar98k_scoped` felvehető fegyverek hibás névvel fordulnak.
- **Megelőző ellenőrzés és ellenpróba:** A fegyver-classname táblát mind a 49 gyári BSP teljes `weapon_*` készlete ellen kell validálni.

---

## `cod-sp-case-insensitive-asset-paths` — A gyári szkriptek vegyes kis- és nagybetűt használnak az `xmodel/` és `xanim/` útvonalakban

- **Kiváltó feltétel és megfigyelés:** A szkriptek vegyes kis-/nagybetűs neveket adnak át (pl. `xmodel/Airborne`, `xmodel/weapon_kAr98`), miközben az archívum-bejegyzések kisbetűsek lehetnek.
- **Megelőző ellenőrzés és ellenpróba:** Kis-/nagybetű-független keresés vagy kisbetűs fallback szükséges az `<ENGINE_ENTITY_SET_MODEL>`, `<ENGINE_ENTITY_ATTACH>` és az archívum-olvasók szintjén.
