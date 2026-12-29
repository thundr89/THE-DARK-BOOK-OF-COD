# `.arena` Map Metadata & `.menu` UI Scripts

## 1. `.arena` Format (MP-Only)
Stock MP uses a single registry file: `mp/codmaps.arena` (`pakb.pk3`), registering **16 stock MP maps** with keys `map`, `longname`, and `gametype`. Singleplayer uses 0 `.arena` files (campaign progression is driven by `changelevel` in GSC and `ui/levels.menu`).

```text
{
    map         "mp_harbor"
    longname    "MPUI_HARBOR"
    gametype    "dm tdm re sd bel hq hqt"
}
```

### Stock MP Map & Gametype Coverage (16 Maps)
- **All 16 maps** declare `dm`, `tdm`, `re`, `bel`, `hq`, `hqt`.
- **14 / 16 maps** declare `sd` (Search & Destroy). The **2 maps without `sd`** are **`mp_chateau`** and **`mp_ship`**.
- Verified against retail `mp/codmaps.arena` and `mp_stalingrad.bsp`: **`mp_stalingrad` declares `sd`** (`dm tdm sd re bel hq hqt`) and contains `mp_searchanddestroy_spawn_allied`, `mp_searchanddestroy_spawn_axis`, `mp_searchanddestroy_intermission`, `bombzone_A`, and `bombzone_B`.

---

## 2. `.menu` UI Scripts (SP `ui/` & MP `ui_mp/`)
30 SP `.menu` files (2 `scriptmenus/`) and 48 MP `.menu` files (22 `scriptmenus/`), loaded via manifest lists (`ui/menus.txt`, `ui/ingame.txt`, `ui/hud.txt` and `ui_mp/*` equivalents).

```text
#include "ui_mp/menudef.h"
{
    menuDef {
        name "team_marinesopfor"
        rect 0 0 640 480
        fullscreen 1
        onESC { close team_marinesopfor; }
        itemDef {
            type ITEM_TYPE_BUTTON
            text "@MPUI_ALLIES"
            action { scriptMenuResponse "allies"; close team_marinesopfor; }
        }
    }
}
```

### Key Directives & GSC Bridge
- `scriptMenuResponse "<val>"` dispatches `self notify("menuresponse", menuName, "<val>")` back to GSC when opened via `openMenu()`.
- `fullscreen 1` root `menuDef` bounds must be normalized to `0 0 640 480` (see [Menu Cache & Fullscreen Rect Trap](../03-traps/engine-reimplementation-traps.md#cod-sp-menu-cache-and-fullscreen-rect)).
- SP `ui/victoryscreen.menu` and `ui/deadscreen.menu` are **persistent interactive menus** (`cl_paused 1`), not auto-advancing timed overlays (see [Agent Traps](../03-traps/agent-and-workflow-traps.md#agent-victory-deadscreen-auto-timer)).
- **Shared `ownerdraw` widgets (13):** `CG_CURSORHINT`, `CG_PLAYER_AMMO_BACKDROP`, `CG_PLAYER_AMMO_VALUE`, `CG_PLAYER_BAR_HEALTH`, `CG_PLAYER_COMPASS`, `CG_PLAYER_STANCE`, `CG_PLAYER_WEAPON_NAME`, etc.
