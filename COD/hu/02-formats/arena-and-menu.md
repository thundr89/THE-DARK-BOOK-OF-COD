# `.arena` Pálya-metaadatok és `.menu` UI Szkriptek

---

## `.arena` Formátum és MP Katalógus

A `.arena` formátum a Call of Duty (2003) **kizárólag Multiplayer (`CoD1 MP`)** pálya- és játékmód-regisztrációs metaadat-fájlja (a Quake 3 Arena öröksége).

> **SP ↔ MP átfedés:** **Nincs átfedés.** A `CoD1 SP` (Singleplayer) **0** `.arena` fájlt használ — a kampánypályák sorrendjét a `maps/*.gsc` (`changelevel`) és a `ui/levels.menu` vezérli.



---

## Gyors statisztika

- **Stock `.arena` fájlok:** 1 (`mp/codmaps.arena` ← `pakb.pk3`)
- **Regisztrált stock MP pályák:** **16**
- **Használt kulcsok:** `map` (16), `longname` (16), `gametype` (16)
- **Játékmód lefedettség:** `dm` (16/16), `tdm` (16/16), `re` (16/16), `bel` (16/16), `hq` (16/16), `hqt` (16/16), `sd` (14/16)

---

## `.arena` Gyári Bejegyzések

## 1. Forrás és Szintaxis

Forrás: `mp/codmaps.arena` (`pakb.pk3`).

```text
{
    map         "mp_harbor"
    longname    "MPUI_HARBOR"
    gametype    "dm tdm re sd bel hq hqt"
}
```

## 2. Összes Gyári MP `.arena` Bejegyzés (16 pálya)

| `map` | `longname` (lokalizációs kulcs) | `gametype` (támogatott módok) |
|---|---|---|
| `mp_bocage` | `mp_bocage` | `dm tdm sd re bel hq hqt` |
| `mp_brecourt` | `mp_brecourt` | `dm tdm sd re bel hq hqt` |
| `mp_carentan` | `mp_carentan` | `dm tdm sd re bel hq hqt` |
| `mp_chateau` | `mp_chateau` | `dm tdm re bel hq hqt` |
| `mp_dawnville` | `mp_dawnville` | `dm tdm sd re bel hq hqt` |
| `mp_depot` | `mp_depot` | `dm tdm sd re bel hq hqt` |
| `mp_harbor` | `mp_harbor` | `dm tdm sd re bel hq hqt` |
| `mp_hurtgen` | `mp_hurtgen` | `dm tdm sd re bel hq hqt` |
| `mp_neuville` | `mp_neuville` | `dm tdm sd re bel hq hqt` |
| `mp_pavlov` | `mp_pavlov` | `dm tdm sd re bel hq hqt` |
| `mp_powcamp` | `mp_powcamp` | `dm tdm re sd bel hq hqt` |
| `mp_railyard` | `mp_railyard` | `dm tdm sd re bel hq hqt` |
| `mp_rocket` | `mp_rocket` | `dm tdm sd re bel hq hqt` |
| `mp_ship` | `mp_ship` | `dm tdm re bel hq hqt` |
| `mp_stalingrad` | `mp_stalingrad` | `dm tdm sd re bel hq hqt` |
| `mp_tigertown` | `mp_tigertown` | `dm tdm sd re bel hq hqt` |

## 3. Játékmód-támogatás összesítése

| `gametype` kód | Támogatott stock pályák |
|---|---:|
| `dm` | 16 |
| `tdm` | 16 |
| `re` | 16 |
| `bel` | 16 |
| `hq` | 16 |
| `hqt` | 16 |
| `sd` | 14 |

*(Megjegyzés: `sd` — Search & Destroy — 14/16 gyári pályán aktív. A 2 kivétel: **`mp_chateau`** és **`mp_ship`**. A gyári `mp/codmaps.arena` és `mp_stalingrad.bsp` alapján az `mp_stalingrad` deklarálja az `sd` módot és tartalmazza az `mp_searchanddestroy_*` + `bombzone_A/B` entitásokat.)*

---

## `.menu` Szintaxis és Direktívák

## 1. CoD1 `.menu` Szintaxis és GSC Kapcsolat (Példa)
```text
#include "ui_mp/menudef.h"
{
    menuDef {
        name "team_marinesopfor"
        rect 0 0 640 480
        onESC { close team_marinesopfor; }
        itemDef {
            type ITEM_TYPE_BUTTON
            text "@MPUI_ALLIES"
            action { scriptMenuResponse "allies"; close team_marinesopfor; }
        }
    }
}
```
- **`scriptMenuResponse "<val>"`:** az MP `openMenu()` által megnyitott `scriptmenus/*.menu`-ből küld `self notify("menuresponse", menuName, "<val>")` eseményt a GSC-nek!
- **Manifest lánc:** SP: `ui/menus.txt`, `ui/ingame.txt`, `ui/hud.txt` · MP: `ui_mp/menus.txt`, `ui_mp/ingame.txt`, `ui_mp/hud.txt`.

## 2. Közös (SP ∩ MP) `ownerdraw` Motor-rajzolók (13 db)
> A deduplikáció miatt ez a 13 közös `ownerdraw` kizárólag itt szerepel.

| Közös `ownerdraw` | SP / MP | Mire való |
|---|---:|---|
| `CG_CURSORHINT` | 1 / 1 | Interakciós kurzor-ikon a célkereszt alatt (használható MG42, ajtó, felvehető tárgy — `hint_usable`). |
| `CG_PLAYER_AMMO_BACKDROP` | 1 / 1 | Lőszer-kijelző háttérsávja a HUD-on. |
| `CG_PLAYER_AMMO_VALUE` | 1 / 1 | Aktuális tár / tartalék lőszer numerikus kijelzése. |
| `CG_PLAYER_BAR_HEALTH` | 1 / 1 | Játékos életerő-csíkja. |
| `CG_PLAYER_COMPASS` | 2 / 2 | Iránytű fő textúrája (forog a játékos yaw szögével és `worldspawn.northyaw`-val). |
| `CG_PLAYER_COMPASS_BACK` | 2 / 2 | Iránytű háttérkerete. |
| `CG_PLAYER_COMPASS_FRIENDS` | 1 / 1 | Barátságos katonák / csapattársak jelölői az iránytűn. |
| `CG_PLAYER_COMPASS_POINTERS` | 1 / 1 | Küldetéscél-mutatók (`objective_add` / `objective_position`) az iránytűn. |
| `CG_PLAYER_STANCE` | 1 / 1 | Aktuális testhelyzet-ikon (`stand` / `crouch` / `prone`). |
| `CG_PLAYER_WEAPON_MODE_ICON` | 1 / 1 | Tüzelési mód ikon (félautomata / automata). |
| `CG_PLAYER_WEAPON_NAME` | 1 / 1 | Aktív fegyver lokalizált neve. |
| `CG_PLAYER_WEAPON_NAME_BACK` | 1 / 1 | Fegyvernév háttérsávja. |
| `UI_KEYBINDSTATUS` | 4 / 1 | Billentyűkiosztás-szerkesztő státuszsávja (`Press key to bind...`). |

## 3. Közös (SP ∩ MP) `uiScript` Parancsok (2 db)
- `loadControls`: Billentyűkiosztás betöltése a menübe.
- `update`: Cvarok / UI állapot frissítése (pl. `uiScript update "ui_setRecommended"`).

---

## Singleplayer Menük

## 1. `.menu` Fájlok (30 fájl, 45 `menuDef`, 393 `itemDef`)
| `.menu` fájl | PAK | Típus | `menuDef` | `itemDef` | Menü nevek |
|---|---|---|---:|---:|---|
| `ui/briefing.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 4 | `briefing` |
| `ui/connect.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 0 | `Connect` |
| `ui/deadscreen.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 8 | `deadscreen` |
| `ui/error.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 7 | `error_popmenu` |
| `ui/hud.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 6 | 19 | `Cursorhints`, `stance`, `tankstatus`, `weaponinfo` |
| `ui/language_restart.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 6 | `language_restart_popmenu` |
| `ui/load_screens.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 3 |  |
| `ui/main.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 8 | 70 | `main`, `game_inprogress`, `newgame_popmenu`, `newgame_popmenu_training` |
| `ui/menu_background.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 7 |  |
| `ui/options.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 14 | `options_menu` |
| `ui/options_control_defaults.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 13 |  |
| `ui/options_credits.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 10 |  |
| `ui/options_driverinfo.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 4 |  |
| `ui/options_graphics.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 17 |  |
| `ui/options_graphics_defaults.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 12 |  |
| `ui/options_look.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 13 |  |
| `ui/options_misc.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 12 |  |
| `ui/options_move.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 24 |  |
| `ui/options_performance.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 13 |  |
| `ui/options_shoot.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 0 | 17 |  |
| `ui/options_sound.menu` | `localized_english_pak3.pk3` | Core UI / HUD | 0 | 10 |  |
| `ui/pregame.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 3 | `pregame` |
| `ui/quit.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 6 | `quit_popmenu` |
| `ui/rec_restart.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 5 | `rec_restart_popmenu` |
| `ui/save_load.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 3 | 27 | `save_load_menu`, `load_sure_popmenu`, `save_del_sure_popmenu` |
| `ui/scriptmenus/test1.menu` | `pak0.pk3` | ScriptMenu (GSC) | 1 | 20 | `test1` |
| `ui/scriptmenus/test2.menu` | `pak0.pk3` | ScriptMenu (GSC) | 1 | 20 | `test2` |
| `ui/snd_restart.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 7 | `snd_restart_popmenu` |
| `ui/victoryscreen.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 1 | 8 | `victoryscreen` |
| `ui/vid_restart.menu` | `localized_english_pak0.pk3` | Core UI / HUD | 2 | 14 | `vid_restart_popmenu`, `vid_restart_popmenu_listen` |

## 2. SP-only `ownerdraw` Motor-rajzolók (9 db)
> A 13 közös `ownerdraw`: fenti áttekintő.

| `ownerdraw` konstans | Előfordulás | Mire való |
|---|---:|---|
| `CG_PLAYER_BAR_HEALTH_BACK` | 2 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `CG_PLAYER_COMPASS_TANKS` | 1 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `CG_TANK_BARREL_DIR` | 1 | SP tanklöveg-cső tájolásjelző. |
| `CG_TANK_BODY_DIR` | 1 | SP tanktest tájolásjelző. |
| `UI_GLINFO` | 1 | OpenGL / videokártya információ kiírása a beállításokban. |
| `UI_LEVELSHOT` | 2 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_LOADSTATUSBAR` | 1 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_SAVEGAMENAME` | 1 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_SAVEGAME_SHOT` | 1 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |

## 3. SP-only `uiScript` Parancsok (12 db)
| `uiScript` parancs | Előfordulás | Mire való |
|---|---:|---|
| `DelSavegame` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `Loadgame` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `Savegame` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `Savegame2` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `SavegameSort` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `clearError` | 1 | Hibaüzenet ablak törlése. |
| `getLanguage` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `loadSavegames` | 5 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `playerstart` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `startMultiplayer` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `updateLanguage` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `verifyLanguage` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |

---

## Multiplayer Menük

## 1. `.menu` Fájlok (48 fájl, 58 `menuDef`, 1265 `itemDef`)
| `.menu` fájl | PAK | Típus | `menuDef` | `itemDef` | Menü nevek |
|---|---|---|---:|---:|---|
| `ui_mp/auto_update.menu` | `pak0.pk3` | Core UI / HUD | 1 | 9 | `auconfirm` |
| `ui_mp/cdkey.menu` | `pakb.pk3` | Core UI / HUD | 1 | 16 | `cdkey_menu` |
| `ui_mp/connect.menu` | `pak0.pk3` | Core UI / HUD | 1 | 0 | `Connect` |
| `ui_mp/createfavorite.menu` | `paka.pk3` | Core UI / HUD | 1 | 7 | `createfavorite_popmenu` |
| `ui_mp/createserver.menu` | `pakb.pk3` | Core UI / HUD | 3 | 36 | `createserver_maps`, `createserver_op`, `createserver` |
| `ui_mp/filter.menu` | `paka.pk3` | Core UI / HUD | 1 | 15 | `filter_popmenu` |
| `ui_mp/hud.menu` | `pak8.pk3` | Core UI / HUD | 5 | 16 | `Cursorhints`, `stance`, `weaponinfo`, `Health` |
| `ui_mp/joinserver.menu` | `paka.pk3` | Core UI / HUD | 1 | 47 | `joinserver` |
| `ui_mp/main.menu` | `pak8.pk3` | Core UI / HUD | 2 | 16 | `main`, `single_popmenu` |
| `ui_mp/menu_background.menu` | `pak9.pk3` | Core UI / HUD | 0 | 3 |  |
| `ui_mp/mods.menu` | `pak8.pk3` | Core UI / HUD | 1 | 5 | `mods_menu` |
| `ui_mp/multi.menu` | `pak0.pk3` | Core UI / HUD | 1 | 2 | `multi_menu` |
| `ui_mp/options.menu` | `pak0.pk3` | Core UI / HUD | 1 | 14 | `options_menu` |
| `ui_mp/options_multi.menu` | `paka.pk3` | Core UI / HUD | 0 | 15 |  |
| `ui_mp/password.menu` | `paka.pk3` | Core UI / HUD | 1 | 5 | `password_popmenu` |
| `ui_mp/pb_popmenus.menu` | `paka.pk3` | Core UI / HUD | 2 | 14 | `joinpb_popmenu`, `startpb_popmenu` |
| `ui_mp/scriptmenus/callvote.menu` | `pakb.pk3` | ScriptMenu (GSC) | 1 | 58 | `callvote` |
| `ui_mp/scriptmenus/quickcommands.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 16 | `quickcommands` |
| `ui_mp/scriptmenus/quickresponses.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 15 | `quickresponses` |
| `ui_mp/scriptmenus/quickstatements.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 16 | `quickstatements` |
| `ui_mp/scriptmenus/serverinfo_bel.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 20 | `serverinfo_bel` |
| `ui_mp/scriptmenus/serverinfo_dm.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 19 | `serverinfo_dm` |
| `ui_mp/scriptmenus/serverinfo_hq.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 20 | `serverinfo_hq` |
| `ui_mp/scriptmenus/serverinfo_re.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 21 | `serverinfo_re` |
| `ui_mp/scriptmenus/serverinfo_sd.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 21 | `serverinfo_sd` |
| `ui_mp/scriptmenus/serverinfo_tdm.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 20 | `serverinfo_tdm` |
| `ui_mp/scriptmenus/team_americangerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 37 | `team_americangerman` |
| `ui_mp/scriptmenus/team_britishgerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 37 | `team_britishgerman` |
| `ui_mp/scriptmenus/team_germanonly.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 35 | `team_germanonly` |
| `ui_mp/scriptmenus/team_russiangerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 37 | `team_russiangerman` |
| `ui_mp/scriptmenus/viewmap.menu` | `pak0.pk3` | ScriptMenu (GSC) | 1 | 2 | `viewmap` |
| `ui_mp/scriptmenus/weapon_american.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 74 | `weapon_american` |
| `ui_mp/scriptmenus/weapon_americangerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 112 | `weapon_americangerman` |
| `ui_mp/scriptmenus/weapon_british.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 65 | `weapon_british` |
| `ui_mp/scriptmenus/weapon_britishgerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 103 | `weapon_britishgerman` |
| `ui_mp/scriptmenus/weapon_german.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 65 | `weapon_german` |
| `ui_mp/scriptmenus/weapon_russian.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 56 | `weapon_russian` |
| `ui_mp/scriptmenus/weapon_russiangerman.menu` | `pak8.pk3` | ScriptMenu (GSC) | 1 | 94 | `weapon_russiangerman` |
| `ui_mp/serverinfo.menu` | `paka.pk3` | Core UI / HUD | 1 | 6 | `serverinfo_popmenu` |
| `ui_mp/settings_bel.menu` | `pakb.pk3` | Core UI / HUD | 1 | 10 | `settings_bel` |
| `ui_mp/settings_dm.menu` | `pakb.pk3` | Core UI / HUD | 1 | 7 | `settings_dm` |
| `ui_mp/settings_hq.menu` | `pakb.pk3` | Core UI / HUD | 1 | 11 | `settings_hq` |
| `ui_mp/settings_re.menu` | `pakb.pk3` | Core UI / HUD | 1 | 15 | `settings_re` |
| `ui_mp/settings_sd.menu` | `pakb.pk3` | Core UI / HUD | 1 | 14 | `settings_sd` |
| `ui_mp/settings_tdm.menu` | `pakb.pk3` | Core UI / HUD | 1 | 10 | `settings_tdm` |
| `ui_mp/single_player.menu` | `pak0.pk3` | Core UI / HUD | 1 | 5 | `single_player_menu` |
| `ui_mp/vid_restart.menu` | `pak0.pk3` | Core UI / HUD | 2 | 13 | `vid_restart_popmenu`, `vid_restart_popmenu_listen` |
| `ui_mp/wm_quickmessage.menu` | `pak8.pk3` | Core UI / HUD | 1 | 11 | `quickmessage` |

## 2. MP-only `ownerdraw` Motor-rajzolók (6 db)
> A 13 közös `ownerdraw`: fenti áttekintő.

| `ownerdraw` konstans | Előfordulás | Mire való |
|---|---:|---|
| `CG_DRAW_SHADER` | 2 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_JOINGAMETYPE` | 1 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_NETGAMETYPE` | 2 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |
| `UI_NETSOURCE` | 1 | MP szerverkereső forrása (Local / Internet / Favorites). |
| `UI_SERVERREFRESHDATE` | 1 | MP szerverlista utolsó frissítésének ideje. |
| `UI_STARTMAPCINEMATIC` | 3 | Natív C/C++ UI/HUD rajzoló (`menudef.h`). |

## 3. MP-only `uiScript` Parancsok (25 db)
| `uiScript` parancs | Előfordulás | Mire való |
|---|---:|---|
| `CreateFavorite` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `DeleteFavorite` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `JoinServer` | 2 | Csatlakozás a szerverlistában kijelölt MP szerverhez. |
| `RefreshFilter` | 1 | MP szerverlista szűrése. |
| `RefreshServers` | 1 | MP szerverlista frissítése. |
| `RunMod` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `ServerSort` | 9 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `ServerStatus` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `StartServer` | 2 | Új MP szerver indítása a kiválasztott pályával és játékmóddal. |
| `UpdateFilter` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `addFavorite` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `closeJoin` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `getCDKey` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `joinserver` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `loadArenas` | 4 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `loadMods` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `setPbClStatus` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `startSingleplayer` | 1 | Új SP kampány indítása nehézségi szinttel. |
| `startsingleplayer` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `stopRefresh` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `verifyCDKey` | 2 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `voteKick` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `voteMap` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `voteTempBan` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
| `voteTypeMap` | 1 | Natív UI parancs (`ui`/`ui_mp` VM). |
