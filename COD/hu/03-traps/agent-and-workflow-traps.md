# Agent és Hibakeresési Workflow Trapek

A korpusz-ellenőrzés során feltárt igazolt hibakeresési, tesztelési és workflow buktatók.

Összes bejegyzés: **6**

---

## `agent-starting-in-helper-scripts` — Hibakeresés indítása köztes helper szkriptekben a pálya GSC helyett

- **Kiváltó feltétel és megfigyelés:** Ha a nyomozás rögtön a `maps/_anim.gsc`-ben vagy `animscripts/shared.gsc`-ben indul, rejtve marad a pályaspecifikus trigger-lánc, entitás-kontextus és előfeltétel.
- **Megelőző ellenőrzés és ellenpróba:** Mindig a `maps/<pálya>.gsc` (vagy MP pálya + gametype) fájlból indulj, tárd fel a teljes call hierarchyt fentről lefelé, majd ellenőrizd a VM-et és a `.bsp`/`.map` adatokat.

---

## `agent-missing-negative-control-save-test` — Mentés-visszatöltés tesztek, amelyek a visszatöltés kihagyásával is zöldek maradnak

- **Kiváltó feltétel és megfigyelés:** Ha egy friss pályaindítás önmagában is létrehozza a visszatöltés után várt eseményt vagy notetracket, a teszt akkor is sikeres lesz, ha a visszatöltés egyáltalán nem működik.
- **Megelőző ellenőrzés és ellenpróba:** A mentett állapotot egyedi mentés előtti tokenhez kell kötni, és kötelező negatív kontrollal igazolni, hogy visszatöltés nélkül elbukik a teszt.

---

## `agent-friendly-chain-vs-player-follow` — SP osztag közvetlen játékos-követésre kényszerítése friendly chain helyett

- **Kiváltó feltétel és megfigyelés:** Önkényes játékos-követési fallback vagy körkörös eltolás falakba/akadályokba tolja a társakat a pályán elhelyezett fedezék-node-ok helyett.
- **Megelőző ellenőrzés és ellenpróba:** Aktív `trigger_friendlychain` esetén kizárólag a lánc valódi `node_*` entitásait szabad követni (`followmin`/`followmax` szerint).

---

## `agent-victory-deadscreen-auto-timer` — A victoryscreen és deadscreen időzített áttűnésként való megvalósítása interaktív menü helyett

- **Kiváltó feltétel és megfigyelés:** A gyári `ui/victoryscreen.menu` és `ui/deadscreen.menu` határozatlan időre megállítja a játékot, amíg a játékos nem kattint a Next Level / Continue / Main Menu gombra.
- **Megelőző ellenőrzés és ellenpróba:** Minden képernyő-átmenet előtt a gyári `ui/*.menu` definíciókat kell megvizsgálni feltételezések helyett.

---

## `agent-hiding-capacity-limits-with-reordering` — Fix motoroldali erőforráskorlátok elfedése betöltési sorrendcserével

- **Kiváltó feltétel és megfigyelés:** Ha egy pálya több egyedi textúrát igényel, mint a fix atlasz-limit, a betöltési sorrend variálása nem oldja meg a túlcsordulást, csak más modellekre tolja át a hiányt.
- **Megelőző ellenőrzés és ellenpróba:** Meg kell mérni a valós erőforrásigényt, jelenteni a pontos korlátot, és a mögöttes kapacitást bővíteni.

---

## `agent-loading-authored-letterbox-crop` — A betöltőképernyő szándékos sávjainak levágható margóként való kezelése

- **Kiváltó feltétel és megfigyelés:** A gyári MP betöltőképek középre vágása levágja a szándékosan megrajzolt felső/alsó sávokat.
- **Megelőző ellenőrzés és ellenpróba:** Méretezés előtt mindig a nyers forrás-textúra kompozícióját kell ellenőrizni.
