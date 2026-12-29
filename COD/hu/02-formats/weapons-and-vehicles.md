# `weapons/` és `vehicles/` Definíciós Fájlok

---

## Fegyver-definíció Séma

A CoD1 kiterjesztés nélküli `WEAPONFILE\key\value\...` formátumban tárolja a fegyvereket (`weapons/sp/`: **48**, `weapons/mp/`: **32**).


## 1. Szintaxis és Fő Kulcscsoportok (253 közös SP ∩ MP kulcs)
```text
WEAPONFILE\displayName\WEAPON_MP40\weaponType\bullet\weaponClass\smg\fireType\Full Auto\damage\35\clipSize\32\fireTime\0.11\...
```
| Kulcscsoport | Példa kulcsok | Mire való |
|---|---|---|
| Azonosítás & típus | `displayName`, `weaponType`, `weaponClass`, `fireType`, `inventoryType` | Fegyver osztálya (`rifle`, `smg`, `mg`, `pistol`, `grenade`, `turret`) és tüzelési módja. |
| Sebzés & ballisztika | `damage`, `minDamage`, `maxDamageRange`, `minDamageRange`, `fireTime`, `clipSize`, `maxAmmo` | Alapsebzés, távolsági csillapodás, tűzgyorsaság és tárkapacitás. |
| Szórás & visszarúgás | `hipSpread*`, `adsSpread`, `hipViewKick*`, `adsViewKick*`, `hipGunKick*`, `adsGunKick*` | Csípőből és ADS-ből történő szórás (bloom) és kamera/fegyver visszarúgás. |
| Modellek & XAnim | `gunModel`, `worldModel`, `idleAnim`, `fireAnim`, `reloadAnim`, `raiseAnim` | Első és harmadik személyű XModel + fegyver-animációk. |
| Hangok & FX | `fireSound`, `reloadSound`, `pickupSound`, `viewFlashEffect`, `worldFlashEffect`, `shellEjectEffect` | Hang-aliasok és `.efx` torkolattűz/hüvelykivetés. |
| HUD & ikonok | `hudIcon`, `killIcon`, `reticleCenter`, `reticleSide` | Fegyverváltó, killfeed és célkereszt shaderek. |

## 2. Kizárólag MP-only `WEAPONFILE` Kulcsok (5 db — 0 SP-only!)
| MP-only kulcs | Mire való |
|---|---|
| `adsViewErrorMin` / `adsViewErrorMax` | MP ADS (célzott) lövés minimális/maximális nézeteltérési hibája. |
| `horizViewJitter` / `vertViewJitter` | MP lövés közbeni vízszintes/függőleges kamera-rezgés (jitter). |
| `rechamberWhileAds` | Engedélyezi-e a tolózár-ismétlést ADS nézetben maradva (ismétlőpuskák). |

---

## Singleplayer Fegyverek

| Fegyver fájl | PAK | `weaponType` | `weaponClass` | `fireType` | `damage` | `clipSize` | `maxAmmo` | `fireTime` | SP/MP pár |
|---|---|---|---|---|---:|---:|---:|---:|---|
| `weapons/sp/30cal` | `pak0.pk3` | `bullet` | `rifle` | `` | `125` | `20` | `300` | `0.11` | SP-only |
| `weapons/sp/30cal_prone` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.1` | SP-only |
| `weapons/sp/30cal_stand` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.1` | SP-only |
| `weapons/sp/bar` | `pak0.pk3` | `bullet` | `rifle` | `` | `125` | `20` | `300` | `0.11` | **Párja van (SP↔MP)** |
| `weapons/sp/bar_slow` | `pak0.pk3` | `bullet` | `rifle` | `` | `125` | `20` | `300` | `0.17` | **Párja van (SP↔MP)** |
| `weapons/sp/bren` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `30` | `300` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/sp/colt` | `pak0.pk3` | `bullet` | `pistol` | `` | `105` | `7` | `56` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/sp/enfield` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `10` | `160` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/fg42` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `20` | `120` | `0.137` | **Párja van (SP↔MP)** |
| `weapons/sp/fg42_auto` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `20` | `120` | `0.075` | SP-only |
| `weapons/sp/flak88_turret` | `pak0.pk3` | `projectile` | `non-player` | `` | `2000` | `` | `` | `4` | SP-only |
| `weapons/sp/flakvierling_turret` | `pak0.pk3` | `bullet` | `non-player` | `` | `300` | `` | `` | `0.1` | SP-only |
| `weapons/sp/fraggrenade` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `10` | `10` | `1` | **Párja van (SP↔MP)** |
| `weapons/sp/kar98k` | `pak0.pk3` | `bullet` | `rifle` | `` | `125` | `5` | `125` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/kar98k_pavlovsniper` | `pak0.pk3` | `bullet` | `rifle` | `` | `180` | `5` | `125` | `1.5` | SP-only |
| `weapons/sp/kar98k_sniper` | `pak0.pk3` | `bullet` | `rifle` | `` | `125` | `5` | `150` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/luger` | `pak0.pk3` | `bullet` | `pistol` | `` | `85` | `8` | `64` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/sp/m1carbine` | `pak0.pk3` | `bullet` | `rifle` | `` | `96` | `15` | `400` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/sp/m1carbine_medic` | `pak0.pk3` | `bullet` | `rifle` | `` | `96` | `15` | `400` | `0.135` | SP-only |
| `weapons/sp/m1garand` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `8` | `240` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/sp/mg42_bipod_duck` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/sp/mg42_bipod_prone` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/sp/mg42_bipod_stand` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/sp/mg42_bipod_unmanned` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.05` | SP-only |
| `weapons/sp/mg42_panzeriv_tank` | `pak0.pk3` | `bullet` | `turret` | `` | `30` | `` | `` | `0.05` | SP-only |
| `weapons/sp/mg42_tiger_tank` | `pak0.pk3` | `bullet` | `turret` | `` | `60` | `` | `` | `0.05` | SP-only |
| `weapons/sp/mk1britishfrag` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `10` | `10` | `1` | **Párja van (SP↔MP)** |
| `weapons/sp/mosin_nagant` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `150` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/mosin_nagant_sniper` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `150` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/mp40` | `pak0.pk3` | `bullet` | `smg` | `` | `85` | `32` | `320` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/sp/mp44` | `pak0.pk3` | `bullet` | `rifle` | `` | `100` | `30` | `240` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/sp/mp44_semi` | `pak0.pk3` | `bullet` | `rifle` | `` | `100` | `30` | `240` | `0.13` | **Párja van (SP↔MP)** |
| `weapons/sp/panzerfaust` | `pak0.pk3` | `projectile` | `rocketlauncher` | `` | `1000` | `1` | `1` | `1` | **Párja van (SP↔MP)** |
| `weapons/sp/panzeriv_turret` | `pak0.pk3` | `projectile` | `non-player` | `` | `1000` | `` | `` | `2` | SP-only |
| `weapons/sp/ppsh` | `pak0.pk3` | `bullet` | `smg` | `` | `75` | `71` | `355` | `0.067` | **Párja van (SP↔MP)** |
| `weapons/sp/ppsh_semi` | `pak0.pk3` | `bullet` | `smg` | `` | `75` | `71` | `355` | `0.13` | **Párja van (SP↔MP)** |
| `weapons/sp/ptrs41_antitank_rifle` | `pak0.pk3` | `projectile` | `turret` | `` | `300` | `` | `` | `0.5` | **Párja van (SP↔MP)** |
| `weapons/sp/rgd-33russianfrag` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `10` | `10` | `1` | **Párja van (SP↔MP)** |
| `weapons/sp/springfield` | `pak0.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `200` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/sp/stalingrad_ammo` | `pak0.pk3` | `bullet` | `rifle` | `` | `0` | `5` | `5` | `0.1` | SP-only |
| `weapons/sp/sten` | `pak0.pk3` | `bullet` | `smg` | `` | `85` | `32` | `320` | `0.1` | **Párja van (SP↔MP)** |
| `weapons/sp/sten_engineer` | `pak0.pk3` | `bullet` | `smg` | `` | `85` | `32` | `320` | `0.1` | SP-only |
| `weapons/sp/stielhandgranate` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `10` | `10` | `1` | **Párja van (SP↔MP)** |
| `weapons/sp/stuka_guns` | `pak0.pk3` | `bullet` | `turret` | `` | `50` | `` | `` | `0.05` | SP-only |
| `weapons/sp/t34_turret` | `pak0.pk3` | `projectile` | `non-player` | `` | `1000` | `` | `` | `2` | SP-only |
| `weapons/sp/thompson` | `pak0.pk3` | `bullet` | `smg` | `` | `105` | `30` | `360` | `0.0857` | **Párja van (SP↔MP)** |
| `weapons/sp/thompson_semi` | `pak0.pk3` | `bullet` | `smg` | `` | `105` | `30` | `360` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/sp/tiger_turret` | `pak0.pk3` | `projectile` | `non-player` | `` | `1000` | `` | `` | `2` | SP-only |

## SP-only `WEAPONFILE` kulcsok (0)
*(nincs)*

---

## Multiplayer Fegyverek

| Fegyver fájl | PAK | `weaponType` | `weaponClass` | `fireType` | `damage` | `clipSize` | `maxAmmo` | `fireTime` | SP/MP pár |
|---|---|---|---|---|---:|---:|---:|---:|---|
| `weapons/mp/bar_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `70` | `20` | `300` | `0.11` | **Párja van (SP↔MP)** |
| `weapons/mp/bar_slow_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `70` | `20` | `300` | `0.17` | **Párja van (SP↔MP)** |
| `weapons/mp/bren_mp` | `pak9.pk3` | `bullet` | `rifle` | `` | `75` | `30` | `300` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/mp/colt_mp` | `pak8.pk3` | `bullet` | `pistol` | `` | `50` | `7` | `56` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/mp/enfield_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `120` | `10` | `160` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/mp/fg42_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `70` | `20` | `320` | `0.075` | **Párja van (SP↔MP)** |
| `weapons/mp/fg42_semi_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `70` | `20` | `320` | `0.137` | MP-only |
| `weapons/mp/fraggrenade_mp` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `3` | `3` | `1` | **Párja van (SP↔MP)** |
| `weapons/mp/kar98k_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `125` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/mp/kar98k_sniper_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `150` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/mp/luger_mp` | `pak8.pk3` | `bullet` | `pistol` | `` | `45` | `8` | `64` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/mp/m1carbine_mp` | `pak9.pk3` | `bullet` | `rifle` | `` | `45` | `15` | `400` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/mp/m1garand_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `70` | `8` | `240` | `0.135` | **Párja van (SP↔MP)** |
| `weapons/mp/mg42_bipod_duck_mp` | `pak9.pk3` | `bullet` | `turret` | `` | `60` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/mp/mg42_bipod_prone_mp` | `pak9.pk3` | `bullet` | `turret` | `` | `60` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/mp/mg42_bipod_stand_mp` | `pak9.pk3` | `bullet` | `turret` | `` | `60` | `` | `` | `0.05` | **Párja van (SP↔MP)** |
| `weapons/mp/mk1britishfrag_mp` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `3` | `3` | `1` | **Párja van (SP↔MP)** |
| `weapons/mp/mosin_nagant_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `150` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/mp/mosin_nagant_sniper_mp` | `pak9.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `150` | `0.5` | **Párja van (SP↔MP)** |
| `weapons/mp/mp40_mp` | `pak9.pk3` | `bullet` | `smg` | `` | `45` | `32` | `320` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/mp/mp44_mp` | `pak9.pk3` | `bullet` | `rifle` | `` | `68` | `30` | `240` | `0.12` | **Párja van (SP↔MP)** |
| `weapons/mp/mp44_semi_mp` | `pak9.pk3` | `bullet` | `rifle` | `` | `68` | `30` | `240` | `0.13` | **Párja van (SP↔MP)** |
| `weapons/mp/panzerfaust_mp` | `pak8.pk3` | `projectile` | `rocketlauncher` | `` | `1000` | `1` | `1` | `1` | **Párja van (SP↔MP)** |
| `weapons/mp/ppsh_mp` | `pak8.pk3` | `bullet` | `smg` | `` | `38` | `71` | `355` | `0.067` | **Párja van (SP↔MP)** |
| `weapons/mp/ppsh_semi_mp` | `pak8.pk3` | `bullet` | `smg` | `` | `38` | `71` | `355` | `0.13` | **Párja van (SP↔MP)** |
| `weapons/mp/ptrs41_antitank_rifle_mp` | `pak8.pk3` | `projectile` | `turret` | `` | `300` | `` | `` | `0.5` | **Párja van (SP↔MP)** |
| `weapons/mp/rgd-33russianfrag_mp` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `3` | `3` | `1` | **Párja van (SP↔MP)** |
| `weapons/mp/springfield_mp` | `pak8.pk3` | `bullet` | `rifle` | `` | `120` | `5` | `200` | `0.33` | **Párja van (SP↔MP)** |
| `weapons/mp/sten_mp` | `pak8.pk3` | `bullet` | `smg` | `` | `45` | `32` | `320` | `0.1` | **Párja van (SP↔MP)** |
| `weapons/mp/stielhandgranate_mp` | `pak0.pk3` | `grenade` | `grenade` | `` | `0` | `3` | `3` | `1` | **Párja van (SP↔MP)** |
| `weapons/mp/thompson_mp` | `pak8.pk3` | `bullet` | `smg` | `` | `50` | `30` | `360` | `0.0857` | **Párja van (SP↔MP)** |
| `weapons/mp/thompson_semi_mp` | `pak8.pk3` | `bullet` | `smg` | `` | `50` | `30` | `360` | `0.135` | **Párja van (SP↔MP)** |

## MP-only `WEAPONFILE` kulcsok (5)
`adsViewErrorMax`, `adsViewErrorMin`, `horizViewJitter`, `rechamberWhileAds`, `vertViewJitter`

---

## Jármű-definíció Séma

> **SP ↔ MP átfedés:** **Nincs átfedés (SP-only).** A CoD1 1.5 Multiplayer nem használ `vehicles/` fájlokat (járművek csak SP-ben és később a CoD:UO kiegészítőben vannak).

---

## Singleplayer Járművek

## 1. Gyári Járműfájlok
| Jármű fájl | PAK | `type` | `topSpeed` | `accel` | `turretWeapon` | Kulcsok |
|---|---|---|---:|---:|---|---:|
| `vehicles/c47` | `pak0.pk3` | `plane` | `` | `22` | `` | 30 |
| `vehicles/condor` | `pak0.pk3` | `plane` | `` | `22` | `` | 30 |
| `vehicles/condor_show` | `pak0.pk3` | `plane` | `` | `22` | `` | 30 |
| `vehicles/flak88` | `pak0.pk3` | `artillery` | `` | `0` | `Flak88_Turret` | 30 |
| `vehicles/flakvierling` | `pak0.pk3` | `artillery` | `` | `0` | `FlakVierling_Turret` | 30 |
| `vehicles/germanbmw` | `pak0.pk3` | `4 wheel` | `` | `22` | `` | 30 |
| `vehicles/germanfordtruck` | `pak0.pk3` | `4 wheel` | `` | `30` | `` | 30 |
| `vehicles/germanhalftrack` | `pak0.pk3` | `tank` | `` | `15` | `` | 30 |
| `vehicles/germanyacht` | `pak0.pk3` | `boat` | `` | `0` | `` | 30 |
| `vehicles/horsagliderinterior` | `pak0.pk3` | `plane` | `` | `22` | `` | 30 |
| `vehicles/kubelwagon` | `pak0.pk3` | `4 wheel` | `` | `30` | `` | 30 |
| `vehicles/panzeriv` | `pak0.pk3` | `tank` | `` | `12.55` | `PanzerIV_Turret` | 30 |
| `vehicles/peugeot` | `pak0.pk3` | `4 wheel` | `` | `30` | `` | 30 |
| `vehicles/russianbarge` | `pak0.pk3` | `boat` | `` | `0` | `` | 30 |
| `vehicles/stuka` | `pak0.pk3` | `plane` | `` | `22` | `` | 30 |
| `vehicles/t34` | `pak0.pk3` | `tank` | `` | `25` | `t34_Turret` | 30 |
| `vehicles/tiger` | `pak0.pk3` | `tank` | `` | `12.55` | `tiger_Turret` | 30 |

## 2. Összes `VEHICLEFILE` Kulcs (30)
| Kulcs | Járműfájlok száma |
|---|---:|
| `type` | 17 |
| `steerWheels` | 17 |
| `texureScroll` | 17 |
| `quadBarrel` | 17 |
| `bulletDamage` | 17 |
| `grenadeDamage` | 17 |
| `projectileDamage` | 17 |
| `texureScrollScale` | 17 |
| `maxSpeed` | 17 |
| `accel` | 17 |
| `rotRate` | 17 |
| `rotAccel` | 17 |
| `maxBodyPitch` | 17 |
| `maxBodyRoll` | 17 |
| `collisionDamage` | 17 |
| `collisionSpeed` | 17 |
| `suspensionTravel` | 17 |
| `turretWeapon` | 17 |
| `turretHorizSpanLeft` | 17 |
| `turretHorizSpanRight` | 17 |
| `turretVertSpanUp` | 17 |
| `turretVertSpanDown` | 17 |
| `turretRotRate` | 17 |
| `lowIdleSnd` | 17 |
| `highIdleSnd` | 17 |
| `lowEngineSnd` | 17 |
| `highEngineSnd` | 17 |
| `turretSpinSnd` | 17 |
| `turretStopSnd` | 17 |
| `engineSndSpeed` | 17 |
