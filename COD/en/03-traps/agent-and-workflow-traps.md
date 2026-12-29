# Agent & Workflow Traps

Verified debugging, testing, and workflow anti-patterns discovered during corpus verification.

Total entries: **6**

---

## `agent-starting-in-helper-scripts` — Starting bug investigations inside generic helper scripts instead of the map GSC

- **Trigger & Observation:** Jumping straight into `maps/_anim.gsc` or `animscripts/shared.gsc` misses the map-specific trigger chain, entity context, and preconditions that actually control the scene.
- **Prevention & Counter-Check:** Always start in `maps/<map>.gsc` (or `maps/mp/<map>.gsc` + gametype), trace the full call hierarchy top-down, then inspect `<VM_RUNTIME>` and `.bsp`/`.map` data.

---

## `agent-missing-negative-control-save-test` — Save/reload regression tests passing even when reload is skipped

- **Trigger & Observation:** If a fresh map start independently schedules the same event or notetrack asserted after reload, the test passes even if deserialization is completely broken.
- **Prevention & Counter-Check:** Gate the saved state behind a unique pre-save token and run a mandatory negative control without reload that must fail to produce the target state.

---

## `agent-friendly-chain-vs-player-follow` — Forcing SP friendly squads to follow the player directly instead of friendly chains

- **Trigger & Observation:** Adding arbitrary player-follow fallbacks or circular radial offsets around nodes pushes squadmates into walls/enclosures instead of authored cover nodes.
- **Prevention & Counter-Check:** Follow active `trigger_friendlychain` node chains (`followmin`/`followmax`) strictly using authored `node_*` entities.

---

## `agent-victory-deadscreen-auto-timer` — Implementing victoryscreen/deadscreen as auto-timed fades instead of interactive menus

- **Trigger & Observation:** Retail `ui/victoryscreen.menu` and `ui/deadscreen.menu` pause the game indefinitely until the player clicks Next Level, Continue, or Main Menu.
- **Prevention & Counter-Check:** Always inspect the retail `ui/*.menu` definitions before implementing any screen transition.

---

## `agent-hiding-capacity-limits-with-reordering` — Masking fixed engine resource caps via load-order workarounds

- **Trigger & Observation:** When a map requires more unique textures/albedo slots than a fixed atlas cap, reordering FX ahead of world textures merely shifts missing textures onto other geometry.
- **Prevention & Counter-Check:** Measure the true resource requirement, report the exact architectural limit, and expand the underlying capacity cleanly.

---

## `agent-loading-authored-letterbox-crop` — Treating authored loading-screen letterbox bars as accidental margins to crop

- **Trigger & Observation:** Cropping retail MP loading textures to fill widescreen cuts off intentionally authored top/bottom letterbox framing.
- **Prevention & Counter-Check:** Inspect the raw source texture composition before choosing cover vs. fit scaling.
