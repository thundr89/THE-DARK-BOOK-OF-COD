# Agent és Fejlesztői Hibakeresési Workflow

[SP események és elakadások nyomkövetése](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

> **Alapaxióma:** A gyári Call of Duty (2003) `.gsc` fájlok **23 éve validálva vannak**. Kiindulópontként hibátlannak kell tekinteni őket. Ha egy animáció, trigger, AI-osztag, löveg, jármű vagy játékmód hibásan működik, a gyökérok szinte mindig a `<VM_RUNTIME>` szemantikában, egy `<ENGINE_*>` végpont eltérésében vagy a `.bsp`/`.map` entitás-adatok fordításában van — nem a gyári `.gsc` átírásával szabad elfedni.

> **Anti-pattern (tilos innen indulni):** Köztes helper scripteknél (`maps/_anim.gsc`, `animscripts/shared.gsc`, `maps/_utility.gsc`) kezdeni a nyomozást. A helper modulok önmagukban nem mutatják meg, milyen trigger-láncból, feltételekkel és entitás-kontextussal hívta meg őket a pálya.

```mermaid
flowchart TD
    S0["Észlelt hiba (animáció, AI, trigger, löveg, FX, UI)"]
    S1["1. Pálya GSC belépési pont (maps/<sp>.gsc vagy maps/mp/<mp>.gsc + gametype)"]
    S2["2. Call Hierarchy fentről lefelé (Pálya GSC -> Helper Call-ok (::) -> Engine Call-ok)"]
    S3["3. Feltételek & VM módosítók (wait / waittill / notify / endon / thread / self)"]
    S4["4. Összevetés a <VM_RUNTIME> és <ENGINE_*> szemantikával"]
    S5["5. Pálya-adatok ellenőrzése (.bsp L29_ENTITIES / .map / radiant keys.txt / tag-ek & node-ok)"]
    S0 --> S1 --> S2 --> S3 --> S4
    S4 -->|"VM/Engine eltérés"| F1["<VM_RUNTIME> vagy <ENGINE_*> javítása"]
    S4 -->|"VM jónak tűnik"| S5 --> F2["Pálya-entitás, típuskonverzió vagy tag/node javítása"]
```

## Kötelező 5 lépéses vizsgálati sorrend
1. **Mindig az érintett pálya `.gsc` fájljában kezdj** (SP: `maps/<pálya>.gsc`, MP: `maps/mp/<pálya>.gsc` + `maps/mp/gametypes/<mód>.gsc`).
2. **Derítsd fel a teljes hívási hierarchiát fentről lefelé** a belépési ponttól (`main()` / `CodeCallback_*`) a köztes **Helper Call**-okon (`path\file::func()`) át a végső **Engine Call**-okig.
3. **Azonosítsd a feltételeket és VM módosítókat**: melyik entitás kapja a `notify`-t, blokkoló vagy `thread` async hívásról van-e szó, milyen `endon` aktív, és milyen állapotfeltételek futnak (pl. `level.player getstance() == "stand"`, `isAlive()`, `isDefined()`).
4. **Vesd össze a `<VM_RUNTIME>` és `<ENGINE_*>` viselkedésével** (beleértve a numerikus/string BSP-kulcs konverziót, az érték-egyenlőséget és a nem-AI entitások identitását).
5. **Ha a VM működése jónak tűnik, vizsgáld meg a térképet** (`.bsp` `29_ENTITIES`, fordított pálya-adat, `.map` forrás) és vesd össze a kód által keresett kulcsokkal (`targetname`, `script_*`, `spawnflags`, `*N` brush-modellek, csontváz tag-ek, pathnode-ok).
