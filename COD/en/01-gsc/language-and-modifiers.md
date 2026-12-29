# GSC Language Model, Call Classification & Critical Modifiers

CoD1 GSC uses C/C++-like syntax with **cooperative coroutine multithreading** and dynamic typing.

## 1. Execution & Resolution Rules
1. **Blocking (synchronous) vs. Async (`thread`) calls:**
   - **Blocking:** `precacheItem("COLT");` or `blocker connectpaths();` — suspends the caller until the callee returns (including any `wait`/`waittill` inside the callee).
   - **Async (`thread`):** `thread ai_overrides();` or `level thread end_level(getent("end level", "targetname"));` — spawns a cooperative coroutine that executes **immediately** until its first `wait`/`waittill`, then yields back to the caller.
2. **Call Classification (`Helper Call` vs. `Engine Call`):**
   - **External Helper Call (`path\file::func`):** CoD1 has zero `#include` directives (0/809 stock files). The engine appends `.gsc` to the prefix before `::` (e.g. `maps\_load::main()` -> `maps/_load.gsc::main`).
   - **Local Helper Call (`func()`):** Resolved first in the current `.gsc` file.
   - **Engine Call (`func()` / `ent func()`):** If not found locally and not a VM keyword, dispatched to `<VM_NATIVE_DISPATCH>` -> `<ENGINE_*>`.
3. **Implicit `var`-like Variables:** No type keywords or `var` declarations exist; assignment creates a local variable or dynamic entity field (`ent.script_exploder`).
4. **Receiver Context (`self`) & Complex Expressions:**
   - Global call: `println("spawning house guy");`
   - Level-scoped async call: `level thread end_level(getent("end level", "targetname"));` (`self == level`)
   - Entity blocking call: `blocker connectpaths();` (`self == blocker`)
   - Embedded query expression: `if (level.player getstance() == "stand")` (calls `getstance()` with `self == level.player` and compares the returned string).

## 2. Critical VM Modifier Keywords

| Keyword / Primitive | Layer | Semantics | Stock Example | Failure Mode if Misunderstood |
|---|---|---|---|---|
| `self` | Context | Current receiver entity. Bare `foo()` inherits caller's `self`; `ent foo()` binds `self = ent`. | `self setModel("xmodel/...");` | Omitting the receiver on `thread foo()` runs on `level` instead of the entity. |
| `level` | Global object | Per-map root object; cleared on `map_restart`. | `level thread end_level(trig);` | Storing cross-round MP scores on `level` loses them on restart (use `game[]`). |
| `game` | Persistent map | Associative array preserved across MP `map_restart`. | `game["allies"] = "american";` | Overwriting without `if (!isDefined(game["..."]))` resets round state. |
| `anim` | Global object | SP-only AI animation configuration table (`animscripts/init.gsc`). | `anim.scripted = ...;` | Undefined in MP. |
| `thread` | Async modifier | Starts a new coroutine and runs synchronously up to its first `wait`/`waittill`. | `level thread maps\_autosave::autosave_game();` | If the child calls `notify` before its first `wait`, a subsequent `waittill` in the parent misses it. |
| `wait <sec>` | VM blocker | Suspends coroutine for `<sec>` game seconds (`wait 0.05` = 1 server tick @ 20 Hz). | `wait(25);` | Infinite loop without `wait` trips the VM instruction limit; calling a `wait` helper without `thread` stalls the caller. |
| `waittill("<ev>", ...)` | VM listener | Blocks until `<ev>` is notified on the **exact receiver**. Does **not** buffer past events. | `trigger waittill("trigger", other);` | Firing `notify` 1 instruction before `waittill` leaves the waiter permanently stuck. |
| `waittillmatch("<ev>", "<v>")` | VM filtered listener | Wakes only when event payload matches `<v>` (using VM numeric/string `val_eq`, e.g. `1 == 1.0`). | `self waittillmatch("single anim", "end");` | Overwriting an animation without `"end"` notetrack hangs forever without `endon`. |
| `waittillframeend` | VM scheduler | Yields until all other runnable coroutines in the **same tick** finish. | `waittillframeend;` | Used to guarantee listeners register before `notify` fires. |
| `notify("<ev>", ...)` | VM emitter | Synchronously terminates matching `endon` threads first, then wakes matching `waittill` threads on the receiver. | `level notify("round_ended");` | `self notify("x")` never wakes `level waittill("x")`. |
| `endon("<ev>")` | VM canceller | Terminates the entire coroutine (and its call stack) when `<ev>` arrives on the receiver. | `self endon("death");` | Missing `endon("death")`/`endon("disconnect")` leaks zombie threads. |
| `::` / `[[ptr]]()` | Function pointer | Captures or invokes a script function pointer indirectly. | `[[level.callbackPlayerConnect]]();` | Calling an `undefined` pointer aborts the coroutine. |
| `undefined` / `isDefined()` | Type guard | Represents unset variables or deleted entities. | `if (isDefined(ent) && isAlive(ent))` | Testing `undefined` in boolean/comparison expressions can raise a VM error. |
| `#using_animtree("...")` | Compile directive | Binds `animtrees/*.atr` `%anim` tokens in SP scripts (73 trees). | `#using_animtree("generic_human");` | Requires `self useAnimTree(#animtree);` before playing tree clips. |
