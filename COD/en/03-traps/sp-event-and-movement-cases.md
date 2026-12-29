# Tracing SP events and stalled movement

[Debugging workflow](../00-overview/debugging-workflow.md) · [Engine traps](engine-reimplementation-traps.md) · [Magyar](../../hu/03-traps/sp-event-and-movement-cases.md)

**2026-12-29 · Training, Pathfinder and Burnville.** Stock GSC references describe what the map requests. Measurements come from manual playtests of a new engine. Only treat values specified by the scripts as map rules. Several failures can produce the same visible symptom.

## E01 · When does an event count?

Both `maps/burnville.gsc:2199–2217` and `maps/pathfinder.gsc:2402–2418` use the same pattern. The map helper `flag_set(msg)` first sets `level.flag[msg]`, then sends a notification on `level`. The helper `flag_wait(msg)` enters `waittill` only if the flag is false. A direct `level waittill(msg)` skips that initial check.

| Order | What to verify |
|---|---|
| The flag is set first | A later `flag_wait` can proceed immediately even if the notification woke no threads. |
| The waiter starts first | The flag should already be true when the notification fires. Check the first side effect after the wait. |
| Only `notify` runs | An existing waiter can wake while the next `flag_wait` still reads a false flag. |
| Same name, different receiver, argument or time | Record the receiver, order within a timestamp, wait instance and all values compared by `waittillmatch`. Distinguish cancellation by `endon`. |

**Burnville opening.** On a normal start the `start_moving` trigger thread sets `lets go` (190, 321–325). With a different start setting the soldier's script sets the same flag directly and can switch to following the player (1889–1898). In the normal branch the soldier checks the flag, then waits for its own `goal` notification at each link in the target chain (1914–1964). Record the `start` setting and when logging began. Enabling logging after the map loads can miss the opening event.

## E02 · From the Flakpanzers to Foley's speech

Use the following sequence to locate the first missing transition in the normal branch of `maps/burnville.gsc`.

| Source | Condition and observable result |
|---|---|
| 858–864, 910–942 | Three `objective_wait` threads listen for separate signals. Each sets the corresponding flag, sends a shared `objective` notification and then decrements the counter. Preserve that order when interpreting the count. |
| 921–942 | Objective slot 1 points to the first outstanding Flakpanzer in the order 1, 2, 3. Destroying the second one first can leave the star on the first. |
| 951–976 | After marking objective 1 done, the script checks every two seconds for living `axis` AI within 1800 units of the player. Objective 2 is created only after this loop exits. |
| 981–992 | Star 2 sits 150 units along positive Y from `foley_finale`. Foley targets the node itself. After the `level complete` flag, the script still needs Foley's `goal` event and then the player within 400 units of him. |

**Control.** Track the last explosion, nearby living enemies, activation of objective 2, Foley's arrival and player distance separately. Seeing the second objective narrows the search. In the recorded run Foley received his final goal but moved back and forth between two points (N03).

**Pathfinder.** In `maps/pathfinder.gsc:1212–1239,2295–2296`, objectives 0 and 1 share a position. After selecting objective 3, the script adds objective 4 as `active` and selects it later. Log ID, state, position and displayed icon separately.

## N01 · Arrival and the next stance

**Training** (`maps/training.gsc:1767–1800`). The runner changes permitted stances after `goal` at `prone1..4` and `stand1..4`. An actor within the arrival radius may still be under an obstacle. Check the full standing hull at notification time, then verify arrival at the foot of the ladder. Test the climb separately.

**Burnville** (`auto186 → auto187`). In two runs the same soldier stopped crouched at `(1062, -21458, 0)`, 185 units from the goal. The movement trace hit a wall immediately with no initial overlap. The search examined 150 points before the goal was cancelled. It never reached the 256-point cap here. **Open question.** How long must the actor stay prone? Compare prone and crouched clearance along the entire edge, then test standing up after the obstacle. The name `goprone` alone does not establish duration.

**Control.** Target the same cover node directly, via a waypoint and from very close range. Check the permitted stance and a single final `goal` in all three cases. Also try going prone above a low obstruction. The lower boundary of a smaller hull can move too.

## N02 · What changed since the last clear position?

1. Log walking, squad separation, floor placement and stance changes separately. Record the old and new positions, hull dimensions and collision mask for each. Lateral separation must respect surfaces that block AI.
2. At exact wall contact, test stationary, tangential, outward and inward movement. Repeat with an initial overlap. Retain the reason for a stall after goal cancellation.
3. Check walkable support at the end of each step. Try a void, a steep slope, a walkable ramp and a convex ridge. A straight line between endpoints can cut into the ridge. Sweep the entire hull along the ground-following segments.
4. **Precision test.** Write and read the position through the gameplay path. With six significant digits, the 32-bit value `-20866.73046875` can return as `-20866.69921875`. A 0.03125-unit shift can matter near an oblique plane. The recorded run showed an initial overlap 9 ms later. Isolate rounding by repeating the same geometry with a lossless round trip.

## N03 · Partial routes and actual progress

In the Burnville run Foley received his final destination while standing at 356.027 seconds. Over the next 115 seconds the planner returned 54 partial routes. The first hop alternated between `(1070, -16461)` and `(1332, -16307)`, 27 selections each. No final `goal` arrived.

- Measure distance to the final goal from the actor, the next waypoint and the planned partial endpoint separately. Retain the entire route and the reason for replanning. Check whether a connecting node drops out of a bounded local search as the actor moves.
- Reverse the node enumeration order and try a detour that initially increases distance. Keep walking edges distinct from directed `node_negotiation_begin → node_negotiation_end` pairs.
- When following, compare distances to the original target, the formation offset and the waypoint. With a restart threshold of 64 units and an arrival threshold of 96, an actor in between can report arrival repeatedly without moving. Count retries after a failed search.

## A01 · Traversal and animation

In `animscripts/traverse/wall_dive.gsc:9–23` the script requests a crouched pose, starts `jump_over_low_wall` and restores gravity on the `gravity on` note. The crouched pose can be intentional. Compare clip root motion, actual actor height and note timing. Check whether the arrival radius interrupts the jump. For other traversals, test gravity and collision separately against their own scripts.

Save during takeoff, at the apex and during landing. Reload with a shifted game clock and check continuous movement, remaining notes and exactly one final notification.

## C01 · Weapon, hit and body collision

At the Training MG42, character initialization after mounting can put a rifle back in the gunner's hands. Inspect attachments before and after mounting, after character initialization and on dismount.

Follow a visible shot through the ray, hit object, attacker entity and client identifiers, damage acceptance and actual health change. Use an invulnerable target as a control. Test player-to-AI, AI-to-player and AI-to-AI movement separately. Compare server and client obstacles and test death, detachment and a narrow passage. A shot can hit a soldier the player can walk through.

## H01 · Elevation markers and a discriminating save test

Of the three assets in `gfx/hud/`, `objective.dds`, `objective_up.dds` and `objective_down.dds`, the last two already include the triangle. Compare player position and eye height separately while standing, crouched and prone. Resolve a moving target's current position.

**Example implementation test.** With entry at 64 units and exit at 48, start at +80 and save at +56 with the up icon. A fresh start at +56 should show the base icon, while a reload should show up. Then expect the base icon at +40 and down at −80. Keep a custom icon unchanged. These are experimental thresholds. The original game's exact thresholds remain open.

## W01 · What to carry into the next investigation

Record the map, starting branch, version or checksum of the loaded module, start of logging and last satisfied condition. Identically named modules in two launch directories may differ. Restart event numbering for each run. Avoid double-counting aggregated repeats as individual events.

Use the identifiers above to connect findings. For example, **E02 → N03** means the finale goal was issued but Foley's path repeats. If a new run differs, retain the earlier conditions and add the control that distinguishes them.
