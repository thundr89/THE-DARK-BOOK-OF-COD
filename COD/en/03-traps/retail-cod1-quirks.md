# Retail CoD1 (2003) Corpus Quirks

Non-obvious behaviors baked into the 23-year-old retail CoD1 maps and scripts that any compatible implementation must honor verbatim.

Total entries: **6**

---

## `cod-sp-spawner-default-count-one` — Actor spawner templates without a `count` key default to `count = 1`

- **Trigger & Observation:** Across the 33 stock SP BSPs, 1,214 of 1,918 `actor_*` spawner templates (`spawnflags & 1`) omit the `count` key. `maps/_spawner.gsc` checks `while (self.count > 0)` *before* calling `doSpawn()`.
- **Prevention & Counter-Check:** Both `<VM_FIELD_GET>` and `<ENGINE_SPAWNER_EXEC>` must default missing `count` to integer `1` on `actor_*` spawners while preserving explicit `0` and decremented `0`.

---

## `cod-sp-animscripts-init-per-actor` — `animscripts/init.gsc::main()` initializes both global `anim.*` tables and per-actor `self.*` fields

- **Trigger & Observation:** Running `animscripts/init.gsc::main()` only once on `level` populates `anim.*`, leaving per-actor fields (`self.anim_pose`, `self.anim_gunHand`, `self.anim_StopCowering`) `undefined`.
- **Prevention & Counter-Check:** Execute `animscripts/init.gsc::main()` on every live and dynamically spawned `actor_*` entity after its `aitype/*.gsc::main()`.

---

## `cod-sp-numeric-vs-string-script-keys` — BSP entity `script_*` keys require exact `radiant/keys.txt` int/float/string typing

- **Trigger & Observation:** In `29_ENTITIES` all values are ASCII strings. Returning `script_exploder`, `script_vehiclegroup`, `script_startingposition`, or `script_hillgroup` as strings breaks integer comparisons (`"7" != 7`) and integer-indexed loops (`0..size-1`). Conversely, `script_namenumber` can be compared as a string identifier even when it contains digits.
- **Prevention & Counter-Check:** Follow `radiant/keys.txt` (`pak4.pk3`) and verify every `script_*` key against the retail GSC corpus before converting to int/float.

---

## `cod-sp-friendlychain-branching-starts` — `trigger_friendlychain` targetnames can match multiple start nodes (dead-end + active branch)

- **Trigger & Observation:** In several stock SP maps, the first BSP entity matching a friendlychain's `target` is a dead-end `node_pathnode` without a `target`, while a second node sharing the same `targetname` continues the actual squad chain.
- **Prevention & Counter-Check:** Store all matching start nodes for a `trigger_friendlychain` and run chain traversal from every start node regardless of BSP entity order.

---

## `cod-sp-kar98k-scoped-weapon-class` — Stock SP BSPs use both `weapon_kar98k_scoped` and `weapon_kar98ksniper`

- **Trigger & Observation:** Mapping only `kar98ksniper` -> `kar98k_sniper` misses `weapon_kar98k_scoped` pickups in stock campaign maps.
- **Prevention & Counter-Check:** Validate weapon classname normalization against the full set of `weapon_*` classnames across all 49 stock BSPs.

---

## `cod-sp-case-insensitive-asset-paths` — Retail scripts mix uppercase and lowercase in `xmodel/` and `xanim/` paths

- **Trigger & Observation:** Scripts pass mixed-case names (e.g. `xmodel/Airborne`, `xmodel/weapon_kAr98`) while archive entries may differ in case on case-sensitive filesystems.
- **Prevention & Counter-Check:** Perform case-insensitive lookup or lowercase fallback in `<ENGINE_ENTITY_SET_MODEL>`, `<ENGINE_ENTITY_ATTACH>`, and archive readers.
