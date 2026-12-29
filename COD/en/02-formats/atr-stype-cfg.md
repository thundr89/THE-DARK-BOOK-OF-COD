# `.atr` Animtrees, `stype` Sound Types & `.cfg` Scripts

## 1. `.atr` Animation Trees (`animtrees/*.atr`, SP-Only, 73 Trees)
Hierarchical text trees declaring animation blend nodes and `%clip_name` tokens referenced by `#using_animtree("...")` in SP GSC scripts.
- Primary tree: `generic_human.atr` (used by 113 SP scripts), plus vehicle/turret/scene trees (`panzerIV`, `germantruck`, `peugeot`, `mg42`, `30cal`, `flak88`, `stuka`, `c47`, `stalingrad_*`).

## 2. `stype` Surface & Impact Sound Types
Maps material surface types (`bark`, `brick`, `carpet`, `cloth`, `concrete`, `dirt`, `flesh`, `foliage`, `glass`, `grass`, `gravel`, `ice`, `metal`, `mud`, `paper`, `plaster`, `rock`, `sand`, `snow`, `water`, `wood`, `asphalt`) to footstep, bullet-impact, and wheel-surface audio/FX behavior (`getWheelSurface()`).

## 3. `.cfg` Configuration Scripts
Standard Quake3/IW console command scripts (`default.cfg`, `default_mp.cfg`, `config.cfg`, `config_mp.cfg`, `language.cfg`) using `bind`, `seta`, `set`, and `exec`.
