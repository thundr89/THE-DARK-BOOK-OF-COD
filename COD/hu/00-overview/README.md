# CoD1 (2003, v1.5) Architektúra és Formátum-térkép

[SP események és elakadások nyomkövetése](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

A Call of Duty 1 (v1.5) a játékadatokat ZIP archívumokba (`pak0.pk3`–`pakb.pk3`) csomagolja:
- **809 `.gsc` szkript** (657 elérhető SP, 120 elérhető MP, 4 közös helper, 36 árva gyári fájl)
- **349 egyedi GSC Engine Call** (74 közös SP ∩ MP, 221 SP-only, 54 MP-only)
- **49 fordított `.bsp` pálya** (33 SP + 16 MP, `IBSP v59`, 33 lump) és **473 gyári `collmaps/*.map`**
- **Bináris 3D és animációs formátumok:** `xmodel`, `xmodelparts`, `xmodelsurfs`, `xanim` ([xmodel-and-xanim.md](../02-formats/xmodel-and-xanim.md))
- **Kiegészítő formátumok:** `.shader`, `.csv` (soundaliases/dialog/impacts), `.arena`, `.menu`, `.str`, `weapons/`, `vehicles/`, `.efx`, `.sun`, `.shock`, `.camera`, `.atr`, `stype`, `.cfg`, `radiant/keys.txt`

## Motor-Placeholder Szótár

| Placeholder | Alrendszer szerepe |
|---|---|
| `<ENGINE_ENTITY_WORLD>` | Entitás transzformáció, láthatóság, ütközés, szülő-kötés (`linkTo`) és kulcs/osztály keresés. |
| `<ENGINE_ENTITY_SET_MODEL>` | Precache-elt modell beállítása és a csontváz/tag tábla frissítése. |
| `<ENGINE_ENTITY_ATTACH>` | Almodellek csatolása/leválasztása tag-ekre AI-állapot foglalása nélkül. |
| `<ENGINE_ANIM_CONTROL>` | Rétegzett csontváz-animáció (párhuzamos test + arc csatorna), root motion és notetrackek. |
| `<ENGINE_AI_SUBSYSTEM>` | Valódi AI (`actor_*`) navigáció, célok, friendly chain, testhelyzetek, harci látómező és spawnerek. |
| `<ENGINE_TURRET_CONTROL>` | Rögzített löveg/MG42 kezelő-kötés, célzás, tüzelés és szórás. |
| `<ENGINE_VEHICLE_CONTROL>` | Jármű útvonalkövetés, sebesség-átmenet, elágazó csomópontok és kerék/felület lekérdezés. |
| `<ENGINE_COMBAT_PHYSICS>` | Sugárkövetés (raycast), fegyver-inventory, sebzés és kamera-visszajelzés. |
| `<ENGINE_UI_HUD>` | HUD elemek, iránytű-célok, menük és képernyő-üzenetek. |
| `<ENGINE_AV_FX>` | Részecskeeffektek (`.efx`), hang-aliasok/loopok, köd, fény-láthatóság és videók. |
| `<ENGINE_PRECACHE_ASSET>` | Pályainduláskori erőforrás-regisztráció (modellek, shaderek, tárgyak, stringek, FX). |
| `<ENGINE_PLAYER_STATE>` | Játékos/kliens állapot, csapat-/pontszám, bemenet-lekérdezés és nézői engedélyek. |
| `<ENGINE_DEBUG_DRAW>` | 3D világbeli debug kirajzolás (`line`, `print3d`). |
| `<ENGINE_SYSTEM_RUNTIME>` | Cvarok, szimulációs óra, mentés/visszatöltés, pályaváltás és konzolnaplózás. |
| `<VM_RUNTIME>` / `<VM_MATH_INTRINSIC>` | Kooperatív korutin-ütemező (`thread`, `wait`, `waittill`, `notify`, `endon`) és tiszta matek műveletek. |
| `<HOST_ENTITY_STATE>` / `<HOST_AI_STATE>` | Szétválasztott generikus entitásállapot vs. valódi AI-állapot. |
