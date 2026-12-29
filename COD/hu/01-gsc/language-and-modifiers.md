# GSC Nyelvi Modell, Hívásbesorolás és Kritikus Módosítók

A CoD1 GSC C/C++-szerű szintaxisú, **kooperatív korutin-alapú (többszálú)**, dinamikusan típusozott szkriptnyelv.

## 1. Végrehajtási és Feloldási Szabályok
1. **Blokkoló (szinkron) vs. Aszinkron (`thread`) futtatás:**
   - **Blokkoló:** `precacheItem("COLT");` vagy `blocker connectpaths();` — megállítja a hívót, amíg a hívott függvény vissza nem tér (beleértve a belső `wait`/`waittill` pontokat is).
   - **Aszinkron (`thread`):** `thread ai_overrides();` vagy `level thread end_level(getent("end level", "targetname"));` — új korutint indít, amely **azonnal elindul** az első `wait`/`waittill` pontig, majd visszaadja a vezérlést a hívónak.
2. **Hívásbesorolás (`Helper Call` vs. `Engine Call`):**
   - **Külső Helper Call (`path\file::func`):** A CoD1-ben nincs `#include` (0/809 fájl). A `::` előtti útvonalhoz a motor `.gsc`-t fűz (`maps\_load::main()` -> `maps/_load.gsc::main`).
   - **Lokális Helper Call (`func()`):** Először az aktuális `.gsc` fájlban oldódik fel.
   - **Engine Call (`func()` / `ent func()`):** Ha nincs lokálisan és nem VM kulcsszó, a `<VM_NATIVE_DISPATCH>` továbbítja a `<ENGINE_*>` végpontra.
3. **Implicit (`var`-szerű) változók:** Nincs típusdeklaráció; az első értékadás létrehozza a lokális változót vagy dinamikus entitás-mezőt (`ent.script_exploder`).
4. **Receiver kontextus (`self`) és összetett kifejezések:**
   - Globális hívás: `println("spawning house guy");`
   - Pályaszintű async hívás: `level thread end_level(getent("end level", "targetname"));` (`self == level`)
   - Entitás-szintű blokkoló hívás: `blocker connectpaths();` (`self == blocker`)
   - Kifejezésbe ágyazott lekérdezés: `if (level.player getstance() == "stand")` (`level.player` nevében hívja a `getstance()`-et és összeveti `"stand"`-del).

## 2. Kritikus VM Módosító Kulcsszavak

| Kulcsszó / Primitív | Réteg | Működés | Gyári példa | Tipikus hiba félreértés esetén |
|---|---|---|---|---|
| `self` | Kontextus | Az aktuális tulajdonos entitás. Sima `foo()` örökli `self`-et; `ent foo()` átállítja `self = ent`-re. | `self setModel("xmodel/...");` | Receiver nélküli `thread foo()` a `level`-en fut le az entitás helyett. |
| `level` | Globális objektum | Pályaszintű gyökérobjektum; `map_restart`-kor törlődik. | `level thread end_level(trig);` | MP körök közötti pontszám `level`-ben elveszik (arra `game[]` kell). |
| `game` | Perzisztens tömb | MP `map_restart` között is megmaradó asszociatív tömb. | `game["allies"] = "american";` | `if (!isDefined(...))` guard nélkül minden körben felülíródik. |
| `anim` | Globális objektum | SP-only AI animációs konfigurációs tábla (`animscripts/init.gsc`). | `anim.scripted = ...;` | MP-ben nincs inicializálva. |
| `thread` | Async módosító | Új korutint indít, amely szinkron fut az első `wait`/`waittill`-ig. | `level thread maps\_autosave::autosave_game();` | Ha a gyerek az első `wait` előtt `notify`-t küld, a szülő következő soros `waittill`-je lemarad róla. |
| `wait <sec>` | VM blokkoló | Felfüggeszti a korutint `<sec>` játékidőre (`wait 0.05` = 1 tick @ 20 Hz). | `wait(25);` | `wait` nélküli ciklus VM instruction-limit hibát dob; `thread` nélküli hívás a teljes hívási láncot blokkolja. |
| `waittill("<ev>", ...)` | VM esemény-várakozó | Blokkol, amíg `<ev>` meg nem érkezik a **pontos receiver-en**. Nem pufferel! | `trigger waittill("trigger", other);` | 1 utasítással korábbi `notify` esetén a szál örökre beragad. |
| `waittillmatch("<ev>", "<v>")` | VM szűrt várakozó | Csak egyező payloadnál ébred (VM numerikus/string `val_eq`, pl. `1 == 1.0`). | `self waittillmatch("single anim", "end");` | Felülírt animáció `"end"` notetrack nélkül örökre beragad `endon` hiányában. |
| `waittillframeend` | VM ütemező | Az adott tick összes többi futtatható korutinjának lefutásáig vár. | `waittillframeend;` | Race condition kivédése `waittill` regisztráció és `notify` között. |
| `notify("<ev>", ...)` | VM esemény-küldő | Előbb lelövi az egyező `endon`-okat, utána ébreszti a `waittill`-eket a receiver-en. | `level notify("round_ended");` | `self notify("x")` nem ébreszti a `level waittill("x")`-et. |
| `endon("<ev>")` | VM megszakító | Azonnal megsemmisíti a korutint és hívási vermét `<ev>` érkezésekor. | `self endon("death");` | Hiányzó `endon("death")`/`endon("disconnect")` zombi szálakat hagy hátra. |
| `::` / `[[ptr]]()` | Függvénypointer | Függvénypointer képzése vagy indirekt meghívása. | `[[level.callbackPlayerConnect]]();` | `undefined` pointer hívása megszakítja a korutint. |
| `undefined` / `isDefined()` | Típus-guard | Inicializálatlan változó vagy törölt entitás értéke. | `if (isDefined(ent) && isAlive(ent))` | `undefined` feltétel/összehasonlítás VM futásidejű hibát dobhat. |
| `#using_animtree("...")` | Fordítási direktíva | `animtrees/*.atr` `%anim` hivatkozások bekötése SP-ben (73 fa). | `#using_animtree("generic_human");` | `self useAnimTree(#animtree);` szükséges a fa lejátszásához. |
