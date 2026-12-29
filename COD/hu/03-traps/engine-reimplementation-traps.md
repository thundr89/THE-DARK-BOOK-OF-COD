# Engine és Reimplementációs Trapek

[SP események és elakadások nyomkövetése](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

Igazolt motor- és reimplementációs csapdák a VM, AI, animáció, mentés, UI és ütközés alrendszerekben. Minden belső végpont `<ENGINE_*>`, `<VM_*>`, `<HOST_*>` placeholderrel szerepel.

Összes bejegyzés: **11**

---

## `cod-sp-generic-entity-vs-ai-state` — A generikus entitásállapot (csatolások, animációk, fakeAI) nem keveredhet az AI-állapottal

- **Kiváltó feltétel és megfigyelés:** Nem-AI `script_model` vagy `script_vehicle` entitásokon az `attach()`, `setAnimKnob()` vagy `makeFakeAI()` hívás nem foglalhat `<HOST_AI_STATE>` slotot. Különben sűrű jelenetekben (pl. Stalingrad 118 csónakos `script_model`) kimerül a 128-as AI-pool, `isAI()`/`isSentient()`/`isAlive()`/`team` hamisan szövetséges AI-ra vált, és katonai idle indul tárgyakon/járműveken.
- **Megelőző ellenőrzés és ellenpróba:** A csatolásokat, párhuzamos test/arc animációs rétegeket, `anim_tree`-t és `fake_ai`-t külön dinamikus `<HOST_ENTITY_STATE>` táblában kell tárolni (256 -> 512+ bővítéssel). Olvasó natívok (`getAttachSize`, `getAnimTime`) soha ne allokáljanak; az AI-foglalás csak `actor_*` osztályokra engedélyezett.

---

## `cod-sp-savegame-v2-to-v3-actor-migration` — Régi mentésformátumok hibás nem-AI aktorrekordjait betöltéskor migrálni kell

- **Kiváltó feltétel és megfigyelés:** Régi mentés visszatöltésekor, ha egy `script_model` korábban az AI aktorok szekciójába került, aktív AI-slot marad rajta (`isAlive(script_model) == 1`) és katonai idle indul rajta, ha a betöltő nem migrálja át.
- **Megelőző ellenőrzés és ellenpróba:** A régi aktorrekordokat ideiglenes struktúrába kell olvasni; nem-AI entitásnál (`script_model`, `script_vehicle`, vagy `team == 0` `actor_*` classname nélkül) a csatolásokat és `anim_tree`-t `<HOST_ENTITY_STATE>`-be kell migrálni, aktív AI-slot, földelés és katonai idle nélkül.

---

## `cod-sp-dynamic-pending-notify-pool` — A fix 128-as függő animációs notify pool túlcsordul sűrű szkriptelt jelenetekben

- **Kiváltó feltétel és megfigyelés:** Sűrű SP jelenetekben egyszerre 128-nál több animációs notetrack-értesítés fut. Fix méretű táblánál az értesítések csendben elvesznek vagy az animáció elutasítódik hibátlan szkript mellett.
- **Megelőző ellenőrzés és ellenpróba:** Dinamikusan bővülő `<HOST_NOTIFY_QUEUE>` (pl. 256 -> 4096) szükséges, különválasztva az abszolút kapacitás és a szabad helyek foglalását; mentés/visszatöltést 2048+ aktív értesítéssel és negatív kontrollal kell igazolni.

---

## `cod-sp-geteye-tag-pose-order` — A getEye() megköveteli a modell, a fejcsatolás és a póz inicializálását a TAG_EYE feloldása előtt

- **Kiváltó feltétel és megfigyelés:** Ha a `getEye()` a testmodell, a csatolt fejmodell és a kezdeti csontváz-póz kiértékelése előtt fut le, a `TAG_EYE` feloldása sikertelen lesz és hibás szemmagasságot ad vissza.
- **Megelőző ellenőrzés és ellenpróba:** Az `<ENGINE_ENTITY_SET_MODEL>` és `<ENGINE_ENTITY_ATTACH>` azonnal frissítse a csontváz/tag táblát, és a `TAG_EYE` világkoordinátáját fix magasság-korrekció nélkül oldja fel.

---

## `cod-sp-isalive-deleted-entity` — A törölt entitásra hívott isAlive() 0-t adjon vissza, ne ölje meg a GSC szálat

- **Kiváltó feltétel és megfigyelés:** A gyári szkriptek rutinszerűen hívnak `while (isAlive(ent))` ciklust olyan entitásokra, amelyek közben törlődhetnek. A natív elutasítása megöli a hívó korutint.
- **Megelőző ellenőrzés és ellenpróba:** Törölt, halott vagy `undefined` entitásnál `0` visszatérési értéket kell adni, végzetes VM hiba nélkül.

---

## `cod-sp-val-eq-int-float-parity` — Az eseményegyezésnek és diagnosztikának a VM pontos érték-egyenlőségét kell használnia (1 == 1.0)

- **Kiváltó feltétel és megfigyelés:** Formázott szövegek (`"1"` vs `"1.0"`) összehasonlítása hamis eltérést okoz, miközben a `<VM_RUNTIME>` az `1` és `1.0` értékeket egyenlőnek tekinti.
- **Megelőző ellenőrzés és ellenpróba:** A futásidejű ébresztés és a diagnosztika is a VM pontos numerikus/string összehasonlítóját használja, azonos időbélyegen belüli sorrendkövetéssel.

---

## `cod-sp-start-during-native-dispatch` — Új GSC szál indítása natív hívás közben, futó VM állapotban

- **Kiváltó feltétel és megfigyelés:** Dinamikus AI spawn (`doSpawn`, `stalingradSpawn`) közben az `aitype/*.gsc::main()` és `animscripts/init.gsc::main()` azonnal le kell fusson az új entitáson. Ha a `<VM_THREAD_START>` futó VM közben elutasítja az indítást, az aktorok fej/test vagy inicializálás nélkül maradnak.
- **Megelőző ellenőrzés és ellenpróba:** Natív diszpécselés közben is támogatni kell az azonnali vagy azonos tick-beli szálindítást, hogy minden spawnolt AI lefuttassa az archetípus- és init-szkriptjét.

---

## `cod-sp-flagged-restart-real-notetracks` — A flagged animáció-újraindítás valódi klip-notetrackeket küldjön, ne szintetikus payloadot

- **Kiváltó feltétel és megfigyelés:** Egy fix időzítő, amely visszamásolja a várakozó által kért `waittillmatch` stringet, elfedi a hibás időzítést és rossz ágakat ébreszt fel több különböző notetracknél.
- **Megelőző ellenőrzés és ellenpróba:** A valódi notetrack neveket és időpontokat az animációs assetből kell kiolvasni és a skálázott hosszal ütemezni; csak az egyező várakozó ébredhet.

---

## `cod-sp-notify-before-frameend` — A notify() által felébresztett szálaknak még a waittillframeend előtt le kell futniuk

- **Kiváltó feltétel és megfigyelés:** Egyetlen lineáris szál-bejárás esetén a későbbi slot `notify()` hívása által felébresztett korábbi slot csak a következő tickben futna, megsértve a `waittillframeend` sorrendjét.
- **Megelőző ellenőrzés és ellenpróba:** A normál fázisban felébresztett szálakat még a `waittillframeend` fázis előtt futtatni kell az utasításkereten belül; a `wait 0` maradjon a következő tickre.

---

## `cod-sp-outdoor-wall-autovault-and-monsterclip` — Az AI navigációnak tiszteletben kell tartania a monsterclip brushokat és a negotiation node-okat

- **Kiváltó feltétel és megfigyelés:** A `CONTENTS_MONSTERCLIP` figyelmen kívül hagyása vagy tetszőleges falak automatikus átmászása miatt az AI-k kimásznak a külső kerítéseken a `node_negotiation_begin -> end` élek helyett.
- **Megelőző ellenőrzés és ellenpróba:** Az AI mozgási trace maszkja tartalmazza a monsterclipet, az átmászások pedig csak szerzői negotiation node párokon történjenek.

---

## `cod-sp-menu-cache-and-fullscreen-rect` — A fullscreen .menu definíciók rect-jét 640x480-ra kell normalizálni, és parser-váltáskor cache-t kell érvényteleníteni

- **Kiváltó feltétel és megfigyelés:** Elavult menü-cache vagy nem normalizált `rect` eltolás `fullscreen 1` menükön elcsúsztatja a mentés/betöltés és pause felületeket.
- **Megelőző ellenőrzés és ellenpróba:** Menü-parser változásnál mindig emelni kell a cache verzióját, a `fullscreen 1` gyökér `menuDef` keretét pedig `0 0 640 480`-ra kell normalizálni.
