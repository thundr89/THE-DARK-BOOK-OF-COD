# Agent & Engineer Debugging Workflow

[Tracing SP events and stalled movement](../03-traps/sp-event-and-movement-cases.md) · Training / Pathfinder / Burnville

> **Core Axiom:** Stock Call of Duty (2003) `.gsc` scripts have been battle-tested for 23 years. Treat them as **bug-free by default**. When an animation, trigger, AI squad, turret, vehicle, or gametype fails, the root cause almost always lies in `<VM_RUNTIME>` semantics, an `<ENGINE_*>` endpoint mismatch, or `.bsp`/`.map` entity-key translation — never mask it by rewriting retail scripts.

> **Anti-pattern:** Starting an investigation inside generic helper scripts (`maps/_anim.gsc`, `animscripts/shared.gsc`, `maps/_utility.gsc`). Helpers rarely reveal *which* trigger, condition, entity context, or call order invoked them.

```mermaid
flowchart TD
    S0["Observed Failure (animation, AI, trigger, turret, FX, UI)"]
    S1["1. Map Entry-Point GSC (maps/<sp>.gsc or maps/mp/<mp>.gsc + gametype)"]
    S2["2. Top-Down Call Hierarchy (Map GSC -> Helper Calls (::) -> Engine Calls)"]
    S3["3. Conditions & VM Modifiers (wait / waittill / notify / endon / thread / self)"]
    S4["4. Compare Against <VM_RUNTIME> & <ENGINE_*> Semantics"]
    S5["5. Cross-Check Map Data (.bsp L29_ENTITIES / .map / radiant keys.txt / tags & nodes)"]
    S0 --> S1 --> S2 --> S3 --> S4
    S4 -->|"VM/Engine mismatch"| F1["Fix <VM_RUNTIME> or <ENGINE_*> behavior"]
    S4 -->|"VM looks valid"| S5 --> F2["Fix map entity import, type conversion, or tag/node wiring"]
```

## Mandatory 5-Step Procedure
1. **Start in the affected map's `.gsc` file** (`maps/<map>.gsc` for SP, or `maps/mp/<map>.gsc` + `maps/mp/gametypes/<mode>.gsc` for MP).
2. **Trace the complete call hierarchy top-down** from `main()` / `CodeCallback_*` through intermediate **Helper Calls** (`path\file::func()`) down to the terminal **Engine Calls**.
3. **Identify exact preconditions and VM modifiers**: which entity receives `notify`, whether calls are blocking or `thread` async, active `endon` guards, and explicit state predicates (e.g. `level.player getstance() == "stand"`, `isAlive()`, `isDefined()`).
4. **Verify `<VM_RUNTIME>` and `<ENGINE_*>` semantics** (including numeric vs. string field typing, `val_eq` coercion, and non-AI entity identity).
5. **If the VM path looks sound, inspect the map data** (`.bsp` `29_ENTITIES`, compiled map asset, and `.map` source) and compare every queried key (`targetname`, `script_*`, `spawnflags`, `*N` brush models, skeletal tags, and pathnodes).
