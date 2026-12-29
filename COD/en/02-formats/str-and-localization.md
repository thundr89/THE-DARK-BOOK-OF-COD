# `.str` Localization String Tables

Call of Duty 1 stores localized UI and script strings across **51 `.str` files** (8 shared SP ∩ MP, 34 SP-only, 9 MP-only; **2,666 total keys**). Referenced from GSC via `&"FILE_KEY"` and from `.menu` via `@FILE_KEY`.

## 1. Syntax & Stock Example
```text
VERSION             "1"
CONFIG              "<STRINGED_CONFIG_PATH>"
REFERENCE           OBJECTIVESUPDATED
LANG_ENGLISH        "Objectives Updated"
ENDMARKER
```

## 2. Positional Parameter Substitution
- Strings may include `&&1`..`&&9` placeholders (e.g. `iprintln(&"KEY", arg1, arg2)`), which `<ENGINE_UI_HUD>` substitutes in order before rendering.
- **Shared (SP ∩ MP) `.str` files (8):** `cgame.str` (55), `exe.str` (151), `game.str` (79), `key.str` (110), `menu.str` (347), `messagebox.str` (12), `minefields.str` (2), `weapon.str` (37).
- **SP-only (34):** per-mission dialogue/objective tables (`training.str`, `pathfinder.str`, `burnville.str`, `dawnville.str`, `stalingrad.str`, `redsquare.str`, `script.str`, etc.).
- **MP-only (9):** `mpscript.str`, `mpui.str`, `patch_1_3.str`, `quickmessage.str`, `re.str`, `sd.str`, `hq.str`, etc.
