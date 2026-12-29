# CoD1 (2003, v1.5) Architecture & Format Map

[Tracing SP events and stalled movement](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

Call of Duty 1 (v1.5) packages game data into ZIP archives (`pak0.pk3`–`pakb.pk3`):
- **809 `.gsc` scripts** (657 reachable SP, 120 reachable MP, 4 shared helpers, 36 orphan stock files)
- **349 distinct GSC Engine Calls** (74 shared SP ∩ MP, 221 SP-only, 54 MP-only)
- **49 compiled `.bsp` maps** (33 SP + 16 MP, `IBSP v59`, 33 lumps) and **473 stock `collmaps/*.map`**
- **Binary 3D & Animation Formats:** `xmodel`, `xmodelparts`, `xmodelsurfs`, `xanim` ([xmodel-and-xanim.md](../02-formats/xmodel-and-xanim.md))
- **Auxiliary Formats:** `.shader`, `.csv` (soundaliases/dialog/impacts), `.arena`, `.menu`, `.str`, `weapons/`, `vehicles/`, `.efx`, `.sun`, `.shock`, `.camera`, `.atr`, `stype`, `.cfg`, `radiant/keys.txt`

## Engine Placeholder Glossary

| Placeholder | Subsystem Role |
|---|---|
| `<ENGINE_ENTITY_WORLD>` | Entity transform, visibility, collision, parenting (`linkTo`), and key/classname lookups. |
| `<ENGINE_ENTITY_SET_MODEL>` | Assigns a precached model and refreshes skeletal bone/tag tables. |
| `<ENGINE_ENTITY_ATTACH>` | Attaches/detaches sub-models to entity tags without allocating AI state. |
| `<ENGINE_ANIM_CONTROL>` | Layered skeletal animation playback (parallel body + face channels), root motion, and notetracks. |
| `<ENGINE_AI_SUBSYSTEM>` | True AI (`actor_*`) navigation, goals, friendly chains, stances, combat visibility, and spawners. |
| `<ENGINE_TURRET_CONTROL>` | Mounted turret/MG42 gunner binding, targeting, firing, and spread. |
| `<ENGINE_VEHICLE_CONTROL>` | Spline path following, speed transitions, switch nodes, and wheel/surface queries. |
| `<ENGINE_COMBAT_PHYSICS>` | Raycast/trace queries, weapon inventory, damage application, and camera feedback. |
| `<ENGINE_UI_HUD>` | HUD elements, compass objectives, menus, and screen messages. |
| `<ENGINE_AV_FX>` | Particle effects (`.efx`), sound aliases/loops, fog, light visibility, and cinematics. |
| `<ENGINE_PRECACHE_ASSET>` | Map-load asset registration for models, shaders, items, strings, and FX. |
| `<ENGINE_PLAYER_STATE>` | Client/player vitals, team/score state, input buttons, and spectator permissions. |
| `<ENGINE_DEBUG_DRAW>` | 3D world debug rendering (`line`, `print3d`). |
| `<ENGINE_SYSTEM_RUNTIME>` | Cvars, simulation clock, save/load persistence, level transitions, and console logging. |
| `<VM_RUNTIME>` / `<VM_MATH_INTRINSIC>` | Cooperative coroutine scheduler (`thread`, `wait`, `waittill`, `notify`, `endon`) and pure math ops. |
| `<HOST_ENTITY_STATE>` / `<HOST_AI_STATE>` | Decoupled generic entity state vs. true AI actor state. |
