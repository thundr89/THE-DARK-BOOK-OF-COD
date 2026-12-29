# Engine & Reimplementation Traps

[Tracing SP events and stalled movement](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

Verified engine/reimplementation pitfalls across VM, AI, animation, savegame, UI, and collision subsystems. All engine hooks are abstracted via `<ENGINE_*>`, `<VM_*>`, and `<HOST_*>` placeholders.

Total entries: **11**

---

## `cod-sp-generic-entity-vs-ai-state` — Generic entity state (attachments, animations, fakeAI) must stay decoupled from AI state

- **Trigger & Observation:** A non-AI `script_model` or `script_vehicle` calling `attach()`, `setAnimKnob()`, or `makeFakeAI()` must never allocate a `<HOST_AI_STATE>` slot. Otherwise dense scenes (e.g. 118 boat `script_model`s in Stalingrad) exhaust the 128-slot AI pool, flip `isAI()`/`isSentient()`/`isAlive()`/`team` to allied AI, and trigger military idle animations on props and vehicles.
- **Prevention & Counter-Check:** Store attachments, parallel body/face animation layers, `anim_tree`, and `fake_ai` in a dedicated dynamic `<HOST_ENTITY_STATE>` table (growing 256 -> 512+). Read-only queries (`getAttachSize`, `getAnimTime`) must never allocate records; guard `<HOST_AI_ALLOC>` to `actor_*` classes only.

---

## `cod-sp-savegame-v2-to-v3-actor-migration` — Legacy savegame payloads with polluted non-AI actor records must migrate on load

- **Trigger & Observation:** Loading an older savegame where a `script_model` was serialized inside the AI actors section restores an active AI slot (`isAlive(script_model) == 1`) and starts military idle unless the loader detects non-AI records and migrates them.
- **Prevention & Counter-Check:** Deserialize legacy actor entries into a temporary record; if the entity is non-AI (`script_model`, `script_vehicle`, or `team == 0` without `actor_*` classname), migrate its attachments and `anim_tree` into `<HOST_ENTITY_STATE>`, leave the AI slot inactive, and skip grounding and military idle.

---

## `cod-sp-dynamic-pending-notify-pool` — Fixed 128-slot pending animation notify pool overflows in dense scripted scenes

- **Trigger & Observation:** Dense SP scenes schedule more than 128 concurrent animation notetrack notifies across actors and `script_model`s. A fixed-size queue silently drops notifies or rejects animations even when the script is valid.
- **Prevention & Counter-Check:** Use a dynamically growing `<HOST_NOTIFY_QUEUE>` (e.g. 256 -> 4096), separating absolute capacity from free-slot reservation checks, and verify save/reload above 2048 active notifies with a negative control.

---

## `cod-sp-geteye-tag-pose-order` — getEye() requires model load, head attachment, and pose initialization before resolving TAG_EYE

- **Trigger & Observation:** Querying `getEye()` before the entity's body model, attached head model, and initial skeletal pose are evaluated fails to resolve `TAG_EYE` and falls back to wrong eye coordinates.
- **Prevention & Counter-Check:** Ensure `<ENGINE_ENTITY_SET_MODEL>` and `<ENGINE_ENTITY_ATTACH>` refresh skeletal bone/tag tables immediately, and resolve `TAG_EYE` in world coordinates without hardcoded height hacks.

---

## `cod-sp-isalive-deleted-entity` — Calling isAlive() on a deleted entity must return 0, not terminate the GSC thread

- **Trigger & Observation:** Retail scripts routinely poll `while (isAlive(ent))` across frames where `ent` may be deleted. Rejecting the native call on a deleted handle aborts the calling coroutine.
- **Prevention & Counter-Check:** Return integer `0` when the target entity is undefined, deleted, or dead; never raise a fatal VM dispatch error.

---

## `cod-sp-val-eq-int-float-parity` — Event matching and diagnostics must use exact VM value equality (int 1 == float 1.0)

- **Trigger & Observation:** Comparing formatted strings (`"1"` vs `"1.0"`) produces false mismatches even though `<VM_RUNTIME>` wakes `waittillmatch("ev", 1.0)` on `notify("ev", 1)`.
- **Prevention & Counter-Check:** Reuse the VM's exact numeric/string equality comparator for both runtime wakeup and diagnostic attribution, and track same-timestamp sequence ordering.

---

## `cod-sp-start-during-native-dispatch` — Starting a new GSC thread synchronously from inside a native call while VM is running

- **Trigger & Observation:** Dynamic AI spawns (`doSpawn`, `stalingradSpawn`) must execute `aitype/*.gsc::main()` and `animscripts/init.gsc::main()` on the spawned entity immediately. If `<VM_THREAD_START>` refuses re-entrant starts while the VM is busy, spawned actors appear headless or uninitialized.
- **Prevention & Counter-Check:** Support re-entrant or deferred-same-tick script thread scheduling during native dispatch so spawned actors always run their archetype and init scripts.

---

## `cod-sp-flagged-restart-real-notetracks` — Flagged animation restarts must emit real clip notetracks, never fabricated payloads

- **Trigger & Observation:** Synthesizing a fixed timer that echoes the waiter's expected `waittillmatch` string hides broken animation timing and wakes wrong branches when multiple threads wait on different notetracks.
- **Prevention & Counter-Check:** Read actual notetrack names and normalized timestamps from the animation asset and schedule them at scaled clip duration; wake only matching waiters.

---

## `cod-sp-notify-before-frameend` — Threads woken by notify() must run before waittillframeend in the same tick

- **Trigger & Observation:** A single linear pass over thread slots skips earlier slots woken by a later slot's `notify()` until the next tick, breaking `waittillframeend` ordering guarantees.
- **Prevention & Counter-Check:** Re-scan runnable normal-phase coroutines within the tick budget before advancing to the `waittillframeend` phase; keep `wait 0` deferred to the next tick.

---

## `cod-sp-outdoor-wall-autovault-and-monsterclip` — AI navigation must honor clipmonster brushes and explicit negotiation nodes

- **Trigger & Observation:** Ignoring `CONTENTS_MONSTERCLIP` or auto-vaulting arbitrary geometry causes AI soldiers to climb outdoor perimeter walls instead of following `node_negotiation_begin -> end` links.
- **Prevention & Counter-Check:** Include monsterclip in AI movement traces and restrict vault/traverse transitions to authored negotiation node pairs.

---

## `cod-sp-menu-cache-and-fullscreen-rect` — Fullscreen .menu definitions must normalize rect to 640x480 and invalidate caches on parser changes

- **Trigger & Observation:** Stale compiled menu caches or unnormalized `rect` offsets on `fullscreen 1` menus shift save/load and pause overlays off-center.
- **Prevention & Counter-Check:** Bump cache version whenever menu parsing changes, and normalize `fullscreen 1` root `menuDef` bounds to `0 0 640 480`.
