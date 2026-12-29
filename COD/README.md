# THE DARK BOOK OF COD — Call of Duty (2003, v1.5) Technical Reference

**Bilingual Edition / Kétnyelvű Kiadás** — [English (`en/`)](en/00-overview/README.md) · [Magyar (`hu/`)](hu/00-overview/README.md)

An engine-agnostic, corpus-verified technical reference of Call of Duty 1 (2003, retail v1.5) scripting, binary/text asset formats, and reimplementation traps derived from static and runtime analysis of all stock archives (`pak0.pk3`–`pakb.pk3`, 809 `.gsc` scripts, 49 `.bsp` maps, 473 stock `collmaps/*.map`, 35 `.shader` files, `xmodel`/`xanim`, and all auxiliary formats).

> **Engine-Agnostic Policy:** All engine-side endpoints and internal host subsystems are expressed using abstract placeholders (`<ENGINE_*>`, `<VM_*>`, `<HOST_*>`) accompanied by behavioral explanations.
>
> **No Binary Reverse Engineering & Real Playtesting / Nem történt bináris visszafejtés & Valós playtest:** **No executable binaries (`.exe`, `.dll`, `.so`) were reverse-engineered, disassembled, or decompiled** for this reference. Every entry is derived strictly from text/data asset analysis and **real playtesting**. *(A dokumentáció során egyetlen futtatható bináris sem lett visszafejtve; minden megállapítás kizárólag a szöveges/adat-assetek elemzésén és valós playtest-eken alapul.)*

---

## Table of Contents / Tartalomjegyzék

| Chapter / Fejezet | English (`en/`) | Magyar (`hu/`) |
|---|---|---|
| **00. Overview & Format Map** | [en/00-overview/README.md](en/00-overview/README.md) | [hu/00-overview/README.md](hu/00-overview/README.md) |
| **00. Debugging Workflow** | [en/00-overview/debugging-workflow.md](en/00-overview/debugging-workflow.md) | [hu/00-overview/debugging-workflow.md](hu/00-overview/debugging-workflow.md) |
| **01. GSC Language & Modifiers** | [en/01-gsc/language-and-modifiers.md](en/01-gsc/language-and-modifiers.md) | [hu/01-gsc/language-and-modifiers.md](hu/01-gsc/language-and-modifiers.md) |
| **01. GSC Shared API (SP ∩ MP, 74 calls)** | [en/01-gsc/shared-api.md](en/01-gsc/shared-api.md) | [hu/01-gsc/shared-api.md](hu/01-gsc/shared-api.md) |
| **01. GSC Singleplayer (221 SP-only + 13 Helpers)** | [en/01-gsc/sp-reference.md](en/01-gsc/sp-reference.md) | [hu/01-gsc/sp-reference.md](hu/01-gsc/sp-reference.md) |
| **01. GSC Multiplayer (54 MP-only + 9 Helpers)** | [en/01-gsc/mp-reference.md](en/01-gsc/mp-reference.md) | [hu/01-gsc/mp-reference.md](hu/01-gsc/mp-reference.md) |
| **02. Format: `.bsp` (IBSP v59)** | [en/02-formats/bsp.md](en/02-formats/bsp.md) | [hu/02-formats/bsp.md](hu/02-formats/bsp.md) |
| **02. Format: `.map` & Radiant `keys.txt`** | [en/02-formats/map.md](en/02-formats/map.md) | [hu/02-formats/map.md](hu/02-formats/map.md) |
| **02. Format: `xmodel` & `xanim`** | [en/02-formats/xmodel-and-xanim.md](en/02-formats/xmodel-and-xanim.md) | [hu/02-formats/xmodel-and-xanim.md](hu/02-formats/xmodel-and-xanim.md) |
| **02. Format: `.shader`** | [en/02-formats/shaders.md](en/02-formats/shaders.md) | [hu/02-formats/shaders.md](hu/02-formats/shaders.md) |
| **02. Format: `.csv` & Soundaliases** | [en/02-formats/csv-and-soundaliases.md](en/02-formats/csv-and-soundaliases.md) | [hu/02-formats/csv-and-soundaliases.md](hu/02-formats/csv-and-soundaliases.md) |
| **02. Format: `.arena` & `.menu`** | [en/02-formats/arena-and-menu.md](en/02-formats/arena-and-menu.md) | [hu/02-formats/arena-and-menu.md](hu/02-formats/arena-and-menu.md) |
| **02. Format: `.str` & Localization** | [en/02-formats/str-and-localization.md](en/02-formats/str-and-localization.md) | [hu/02-formats/str-and-localization.md](hu/02-formats/str-and-localization.md) |
| **02. Format: `weapons/` & `vehicles/`** | [en/02-formats/weapons-and-vehicles.md](en/02-formats/weapons-and-vehicles.md) | [hu/02-formats/weapons-and-vehicles.md](hu/02-formats/weapons-and-vehicles.md) |
| **02. Format: `.efx`, `.sun`, `.shock`, `.camera`** | [en/02-formats/efx-sun-shock-camera.md](en/02-formats/efx-sun-shock-camera.md) | [hu/02-formats/efx-sun-shock-camera.md](hu/02-formats/efx-sun-shock-camera.md) |
| **02. Format: `.atr`, `stype`, `.cfg`** | [en/02-formats/atr-stype-cfg.md](en/02-formats/atr-stype-cfg.md) | [hu/02-formats/atr-stype-cfg.md](hu/02-formats/atr-stype-cfg.md) |
| **03. Traps: Engine & Reimplementation** | [en/03-traps/engine-reimplementation-traps.md](en/03-traps/engine-reimplementation-traps.md) | [hu/03-traps/engine-reimplementation-traps.md](hu/03-traps/engine-reimplementation-traps.md) |
| **03. Traps: Agent & Workflow Errors** | [en/03-traps/agent-and-workflow-traps.md](en/03-traps/agent-and-workflow-traps.md) | [hu/03-traps/agent-and-workflow-traps.md](hu/03-traps/agent-and-workflow-traps.md) |
| **03. Traps: Retail CoD1 Corpus Quirks** | [en/03-traps/retail-cod1-quirks.md](en/03-traps/retail-cod1-quirks.md) | [hu/03-traps/retail-cod1-quirks.md](hu/03-traps/retail-cod1-quirks.md) |
| **03. SP events and movement / SP események és mozgás** | [Case studies](en/03-traps/sp-event-and-movement-cases.md) | [Esettanulmányok](hu/03-traps/sp-event-and-movement-cases.md) |
