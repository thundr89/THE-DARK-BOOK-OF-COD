# `.efx`, `.sun`, `.shock` és `.camera` Formátumok

---

## `.efx` Részecskeeffektek

## 1. EFX Primitív Blokkok (Mire valók?)
| EFX blokk | Mire való |
|---|---|
| `Particle` | Kamerával szembenéző (billboard) 2D részecske (füst, tűz, szikra, por). |
| `OrientedParticle` | Világtérben rögzített irányú/síkú részecske (vízgyűrű, robbanás-hullám). |
| `Emitter` | 3D XModel alapú részecske-kibocsátó (törmelék, faszilánk, hüvely). |
| `FxRunner` | Beágyazott al-effekt (`.efx`) meghívása időzítéssel — összetett effektek láncolása. |
| `Light` | Dinamikus pontfény-villanás (torkolattűz, robbanás megvilágítása). |
| `Tail` | Sebesség-irányban megnyújtott részecske-csóva (szikra, nyomjelző). |
| `Decal` | Felületre vetített nyom (golyónyom, kráter, égésnyom). |
| `Line` | Két pont közötti szalag/vonal effekt (fénycsík, lézer, nyomjelző). |
| `Sound` | Effekthez időzített hang-alias lejátszása. |
| `Cylinder` | Hengerpalást geometria effekt (fénysugár, robbanásoszlop). |

*(Görbe al-blokkok a primitíveken belül: `size`, `size2`, `alpha`, `rgb`, `length` — időbeli interpoláció `start`/`end`/`flags` mezőkkel.)*

## 2. Közös (SP ∩ MP) `.efx` Fájlok (39 db)
| `.efx` fájl | PAK | `iw_impacts.csv` |
|---|---|---|
| `fx/cannon/dirt.efx` | `pak5.pk3` |  |
| `fx/cannon/dust.efx` | `pak5.pk3` |  |
| `fx/cannon/wood.efx` | `pak5.pk3` |  |
| `fx/cannon/wood_close.efx` | `pak5.pk3` |  |
| `fx/explosions/explosion1_nolight.efx` | `pak5.pk3` |  |
| `fx/explosions/grenade1.efx` | `pak5.pk3` | igen |
| `fx/explosions/grenade2.efx` | `pak5.pk3` | igen |
| `fx/explosions/grenade3.efx` | `pak5.pk3` | igen |
| `fx/explosions/grenade_snow.efx` | `pak5.pk3` | igen |
| `fx/explosions/grenade_water.efx` | `pak5.pk3` | igen |
| `fx/impacts/default_hit.efx` | `pak5.pk3` | igen |
| `fx/impacts/flesh_hit.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_brick.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_glass.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_gravel.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_gravel2.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_plaster.efx` | `pak5.pk3` | igen |
| `fx/impacts/large_rock.efx` | `pak5.pk3` | igen |
| `fx/impacts/metalhit_large.efx` | `pak5.pk3` | igen |
| `fx/impacts/metalhit_small.efx` | `pak5.pk3` | igen |
| `fx/impacts/newimps/minefield.efx` | `pak5.pk3` |  |
| `fx/impacts/newimps/v_blast1.efx` | `pak5.pk3` | igen |
| `fx/impacts/newimps/v_blast1dirt.efx` | `pak5.pk3` | igen |
| `fx/impacts/newimps/v_blast1wood.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_brick.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_concrete.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_foliage.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_glass.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_grass.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_gravel.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_gravel2.efx` | `pak5.pk3` | igen |
| `fx/impacts/small_rock.efx` | `pak5.pk3` | igen |
| `fx/impacts/snow_mortarlite.efx` | `pak5.pk3` | igen |
| `fx/impacts/snowhit_large.efx` | `pak5.pk3` | igen |
| `fx/impacts/snowhit_small.efx` | `pak5.pk3` | igen |
| `fx/impacts/waterhit_large.efx` | `pak5.pk3` | igen |
| `fx/impacts/waterhit_small.efx` | `pak5.pk3` | igen |
| `fx/impacts/woodhit_small.efx` | `pak5.pk3` | igen |
| `fx/smoke/chimneysmoke.efx` | `pak5.pk3` |  |

---

## Singleplayer `.efx`

| `.efx` fájl | PAK | `iw_impacts.csv` |
|---|---|---|
| `fx/atmosphere/antiair_single_tracer.efx` | `pak5.pk3` |  |
| `fx/atmosphere/antiair_tracers.efx` | `pak5.pk3` |  |
| `fx/atmosphere/c47flyover2d.efx` | `pak5.pk3` |  |
| `fx/atmosphere/c47squadron_huge.efx` | `pak5.pk3` |  |
| `fx/atmosphere/chateau_rain.efx` | `pak5.pk3` |  |
| `fx/atmosphere/cloudflash1.efx` | `pak5.pk3` |  |
| `fx/atmosphere/distant88s.efx` | `pak5.pk3` |  |
| `fx/atmosphere/flash2flak.efx` | `pak5.pk3` |  |
| `fx/atmosphere/flash2flak2.efx` | `pak5.pk3` |  |
| `fx/atmosphere/flash2flak3.efx` | `pak5.pk3` |  |
| `fx/atmosphere/flash2flak_slow.efx` | `pak5.pk3` |  |
| `fx/atmosphere/longrangeflash_altocloud.efx` | `pak5.pk3` |  |
| `fx/atmosphere/lowlevelburst.efx` | `pak5.pk3` |  |
| `fx/atmosphere/missile_skyflash.efx` | `pak5.pk3` |  |
| `fx/atmosphere/overhill_flash.efx` | `pak5.pk3` |  |
| `fx/atmosphere/shootdrop1.efx` | `pak5.pk3` |  |
| `fx/cannon/brick.efx` | `pak5.pk3` |  |
| `fx/cannon/buildingpop.efx` | `pak5.pk3` |  |
| `fx/cannon/demolition_2sml_tame.efx` | `pak5.pk3` |  |
| `fx/cannon/glass.efx` | `pak5.pk3` |  |
| `fx/cannon/glass_tame.efx` | `pak5.pk3` |  |
| `fx/cannon/missile_flash.efx` | `pak5.pk3` |  |
| `fx/cannon/missile_launch.efx` | `pak5.pk3` |  |
| `fx/cannon/stone.efx` | `pak5.pk3` |  |
| `fx/cannon/woodcrate.efx` | `pak5.pk3` |  |
| `fx/explosions/aircraft_down.efx` | `pak5.pk3` |  |
| `fx/explosions/explosion1.efx` | `pak5.pk3` |  |
| `fx/explosions/explosion1_beach.efx` | `pak5.pk3` |  |
| `fx/explosions/metal_b.efx` | `pak5.pk3` |  |
| `fx/explosions/mutha2.efx` | `pak5.pk3` |  |
| `fx/explosions/pathfinder_explosion.efx` | `pak5.pk3` |  |
| `fx/explosions/v2_exlosion.efx` | `pak5.pk3` |  |
| `fx/fire/barrelfire.efx` | `pak5.pk3` |  |
| `fx/fire/distantfire.efx` | `pak5.pk3` |  |
| `fx/fire/em_fire1.efx` | `pak5.pk3` |  |
| `fx/fire/em_fire1stalin.efx` | `pak5.pk3` |  |
| `fx/fire/extreme_butwide2.efx` | `pak5.pk3` |  |
| `fx/fire/extreme_butwide3.efx` | `pak5.pk3` |  |
| `fx/fire/extreme_stalingrad.efx` | `pak5.pk3` |  |
| `fx/fire/fireheavysmoke.efx` | `pak5.pk3` |  |
| `fx/fire/firesmall.efx` | `pak5.pk3` |  |
| `fx/fire/firewallfacade.efx` | `pak5.pk3` |  |
| `fx/fire/firewallfacade_1.efx` | `pak5.pk3` |  |
| `fx/fire/firewallfacade_x.efx` | `pak5.pk3` |  |
| `fx/fire/medfirelightsmoke.efx` | `pak5.pk3` |  |
| `fx/fire/medfiretop.efx` | `pak5.pk3` |  |
| `fx/fire/pathfinder_extreme.efx` | `pak5.pk3` |  |
| `fx/fire/pathfinder_flames.efx` | `pak5.pk3` |  |
| `fx/fire/pathfinder_tinybon.efx` | `pak5.pk3` |  |
| `fx/fire/smallbon.efx` | `pak5.pk3` |  |
| `fx/fire/smallbon_1stalin.efx` | `pak5.pk3` |  |
| `fx/fire/smallfirewindow.efx` | `pak5.pk3` |  |
| `fx/fire/tinybon.efx` | `pak5.pk3` |  |
| `fx/impacts/beach_mortar.efx` | `pak5.pk3` |  |
| `fx/impacts/coolaidmanbrick.efx` | `pak5.pk3` |  |
| `fx/impacts/coolaidmanconcrete.efx` | `pak5.pk3` |  |
| `fx/impacts/dirthit_mortar.efx` | `pak5.pk3` |  |
| `fx/impacts/dusty_em.efx` | `pak5.pk3` |  |
| `fx/impacts/flesh_hit5g.efx` | `pak5.pk3` |  |
| `fx/impacts/glass_shatter.efx` | `pak5.pk3` |  |
| `fx/impacts/glass_shatter2.efx` | `pak5.pk3` |  |
| `fx/impacts/largemortar_dirt.efx` | `pak5.pk3` |  |
| `fx/impacts/metalhit_dramatic.efx` | `pak5.pk3` |  |
| `fx/impacts/n_waterimpact.efx` | `pak5.pk3` |  |
| `fx/impacts/newimps/blast_gen3.efx` | `pak5.pk3` |  |
| `fx/impacts/newimps/blast_gen3nomark.efx` | `pak5.pk3` |  |
| `fx/impacts/newimps/dirthit_mortar2daymarked.efx` | `pak5.pk3` |  |
| `fx/impacts/newimps/minefield_dark.efx` | `pak5.pk3` |  |
| `fx/impacts/pathfinder_special.efx` | `pak5.pk3` |  |
| `fx/impacts/stukastrafe_dirt.efx` | `pak5.pk3` |  |
| `fx/misc/dynamic_light.efx` | `pak5.pk3` |  |
| `fx/misc/morsecode_dash_boat.efx` | `pak5.pk3` |  |
| `fx/misc/morsecode_dash_ship.efx` | `pak5.pk3` |  |
| `fx/misc/morsecode_dot_boat.efx` | `pak5.pk3` |  |
| `fx/misc/morsecode_dot_ship.efx` | `pak5.pk3` |  |
| `fx/misc/sparker.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/flakkflash.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/flaktemp.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/flaktemp_nolight.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/mg42hv.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/mg42hv_nosmoke.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/mortarflash.efx` | `pak5.pk3` |  |
| `fx/muzzleflashes/standardflashworld.efx` | `pak5.pk3` |  |
| `fx/smoke/blacksmokelinger.efx` | `pak5.pk3` |  |
| `fx/smoke/bridgelinger.efx` | `pak5.pk3` |  |
| `fx/smoke/bridgelinger_small.efx` | `pak5.pk3` |  |
| `fx/smoke/dawn_small_c1.efx` | `pak5.pk3` |  |
| `fx/smoke/dawnville_smoke.efx` | `pak5.pk3` |  |
| `fx/smoke/dawnville_smoke1.efx` | `pak5.pk3` |  |
| `fx/smoke/dawnville_smoke2.efx` | `pak5.pk3` |  |
| `fx/smoke/dawnville_smoke3.efx` | `pak5.pk3` |  |
| `fx/smoke/facade_big.efx` | `pak5.pk3` |  |
| `fx/smoke/firesmoke_col1.efx` | `pak5.pk3` |  |
| `fx/smoke/firesmoke_col2.efx` | `pak5.pk3` |  |
| `fx/smoke/gigantor.efx` | `pak5.pk3` |  |
| `fx/smoke/gigantor_lite.efx` | `pak5.pk3` |  |
| `fx/smoke/oneshotblacksmokelinger.efx` | `pak5.pk3` |  |
| `fx/smoke/pathfinder_smoke.efx` | `pak5.pk3` |  |
| `fx/smoke/pathfinder_special_smoke.efx` | `pak5.pk3` |  |
| `fx/smoke/scuttled_smoke.efx` | `pak5.pk3` |  |
| `fx/smoke/slow_steam.efx` | `pak5.pk3` |  |
| `fx/smoke/smokecurtain.efx` | `pak5.pk3` |  |
| `fx/smoke/underlitsmoke.efx` | `pak5.pk3` |  |
| `fx/smoke/whitesmoke.efx` | `pak5.pk3` |  |
| `fx/smoke/windowsmoke_col1.efx` | `pak5.pk3` |  |
| `fx/surfacehits/dawnville_mortar.efx` | `pak5.pk3` |  |
| `fx/surfacehits/mortarimpact.efx` | `pak5.pk3` |  |
| `fx/surfacehits/mortarimpact_snow.efx` | `pak5.pk3` |  |
| `fx/surfacehits/mortarimpact_snow_nolight2.efx` | `pak5.pk3` |  |
| `fx/tagged/dust4truckdrive.efx` | `pak5.pk3` |  |
| `fx/tagged/flameout.efx` | `pak5.pk3` |  |
| `fx/tagged/snow4tanktread.efx` | `pak5.pk3` |  |
| `fx/tagged/stukka_firestream.efx` | `pak5.pk3` |  |
| `fx/tagged/tag_bow_left.efx` | `pak5.pk3` |  |
| `fx/tagged/tag_bow_right.efx` | `pak5.pk3` |  |
| `fx/tagged/tailsmoke_flameout2.efx` | `pak5.pk3` |  |
| `fx/tagged/train_smoke.efx` | `pak5.pk3` |  |
| `fx/tagged/tread_dust_brown.efx` | `pak5.pk3` |  |
| `fx/tagged/tread_dust_dark.efx` | `pak5.pk3` |  |
| `fx/tagged/tug_smoke1.efx` | `pak5.pk3` |  |
| `fx/water/dam_froth.efx` | `pak5.pk3` |  |
| `fx/water/em_froth.efx` | `pak5.pk3` |  |
| `fx/water/mist_wall.efx` | `pak5.pk3` |  |
| `fx/water/nice_one.efx` | `pak5.pk3` |  |
| `fx/water/rocksplashes.efx` | `pak5.pk3` |  |
| `fx/water/rocksplashes_large.efx` | `pak5.pk3` |  |
| `fx/water/splash.efx` | `pak5.pk3` |  |
| `fx/water/tanksplash.efx` | `pak5.pk3` |  |
| `fx/water/tug_froth.efx` | `pak5.pk3` |  |
| `fx/water/waterfall_mist1.efx` | `pak5.pk3` |  |

---

## `.sun` Napfény-beállítások

**31 stock `.sun` fájl** (**28 SP** + **3 MP**) — közös 21-kulcsos `r_sun*` séma.

## Összes `.sun` Kulcs (Közös SP ∩ MP séma)
| `.sun` kulcs | Fájlok | Mire való |
|---|---:|---|
| `r_sunsprite_shader` | 31/31 | A napkorong 2D sprite shader neve (`sun.shader`). |
| `r_sunsprite_size` | 31/31 | A napkorong képernyőbeli mérete. |
| `r_sunflare_shader` | 31/31 | A lencsecsillanás (lens flare) shader neve. |
| `r_sunflare_min_size` | 31/31 | Lencsecsillanás minimális mérete. |
| `r_sunflare_min_angle` | 31/31 | Szög, amely alatt a flare eléri a minimumát. |
| `r_sunflare_max_size` | 31/31 | Lencsecsillanás maximális mérete. |
| `r_sunflare_max_angle` | 31/31 | Szög, amelynél a flare a legerősebb. |
| `r_sunflare_max_alpha` | 31/31 | Lencsecsillanás maximális átlátszatlansága. |
| `r_sunflare_fadein` | 31/31 | Flare felúszási ideje (mp). |
| `r_sunflare_fadeout` | 31/31 | Flare elhalványulási ideje (mp). |
| `r_sunblind_min_angle` | 31/31 | Napba nézés vakítási (blind) szög-küszöb. |
| `r_sunblind_max_angle` | 31/31 | Teljes vakítás szöge. |
| `r_sunblind_max_darken` | 31/31 | Környezet elsötétítésének mértéke vakításkor. |
| `r_sunblind_fadein` | 31/31 | Vakítás felúszási ideje. |
| `r_sunblind_fadeout` | 31/31 | Vakítás lecsengési ideje. |
| `r_sunglare_min_angle` | 31/31 | Képernyő-kifehéredés (glare) küszöbszöge. |
| `r_sunglare_max_angle` | 31/31 | Maximális glare szöge. |
| `r_sunglare_max_lighten` | 31/31 | Maximális kifehérítés mértéke. |
| `r_sunglare_fadein` | 31/31 | Glare felúszási ideje. |
| `r_sunglare_fadeout` | 31/31 | Glare lecsengési ideje. |

---

## Singleplayer `.sun`

| `.sun` fájl | PAK | `r_sunsprite_shader` | `r_sunflare_shader` | `r_sun_fx_position` | Kulcsok |
|---|---|---|---|---|---:|
| `scripts/airfield.sun` | `pak4.pk3` | `` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/berlin.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/brecourt.sun` | `pak4.pk3` | `0` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/burnville.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `gfx/sun/moon_flare` | `` | 20 |
| `scripts/carride.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/chateau.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `gfx/sun/moon_flare` | `` | 20 |
| `scripts/dam.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `` | `` | 20 |
| `scripts/dawnville.sun` | `pak4.pk3` | `` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/factory.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/glare1.sun` | `pak4.pk3` | `gfx/sun/` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/hurtgen.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/pathfinder.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `gfx/sun/moon_flare` | `` | 20 |
| `scripts/pavlov.sun` | `pak4.pk3` | `0` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/pegasusday.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/pegasusnight.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `gfx/sun/moon_flare` | `` | 20 |
| `scripts/powcamp.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `` | `` | 20 |
| `scripts/railyard.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/redsquare.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/rocket.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/sewer.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/ship.sun` | `pak4.pk3` | `gfx/sun/moon_full` | `gfx/sun/moon_flare` | `` | 20 |
| `scripts/tankdrivecountry.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/tankdrivetown.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/test.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/training.sun` | `pak4.pk3` | `gfx/sun/global_flare` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/trainstation.sun` | `pak4.pk3` | `gfx/sun/global` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/truckride.sun` | `pak4.pk3` | `gfx/sun/lowsun` | `gfx/sun/global_flare` | `` | 20 |
| `scripts/truckride2.sun` | `pak4.pk3` | `gfx/sun/lowsun` | `gfx/sun/lowsun_flare` | `` | 20 |

---

## `.shock` Shellshock Profilok

> **SP ↔ MP átfedés:** **Nincs átfedés (SP-only).** A `precacheShellshock` / `shellshock` engine call-okat kizárólag SP GSC szkriptek hívják.

## 1. Stock `.shock` Fájlok (6 db)
| `.shock` fájl | PAK | Méret (B) | Kulcsok |
|---|---|---:|---:|
| `scripts/death.shock` | `pak4.pk3` | 877 | 28 |
| `scripts/default.shock` | `pak4.pk3` | 860 | 28 |
| `scripts/default_nomusic.shock` | `pak4.pk3` | 859 | 28 |
| `scripts/groggy.shock` | `pak4.pk3` | 1,775 | 28 |
| `scripts/pain.shock` | `pak4.pk3` | 879 | 28 |
| `scripts/stop.shock` | `pak4.pk3` | 819 | 28 |

## 2. Összes `.shock` Paraméter-kulcs (28)
| Paraméter | Fájlok száma |
|---|---:|
| `cg_shock_screenBlendTime` | 6 |
| `cg_shock_screenBlendFadeTime` | 6 |
| `cg_shock_viewKickPeriod` | 6 |
| `cg_shock_viewKickRadius` | 6 |
| `cg_shock_viewKickFadeTime` | 6 |
| `cg_shock_sound` | 6 |
| `cg_shock_soundFadeInTime` | 6 |
| `cg_shock_soundFadeOutTime` | 6 |
| `cg_shock_soundLoopFadeTime` | 6 |
| `cg_shock_soundLoopEndDelay` | 6 |
| `cg_shock_soundRoomType` | 6 |
| `cg_shock_soundWetLevel` | 6 |
| `cg_shock_soundModEndDelay` | 6 |
| `cg_shock_volume_auto` | 6 |
| `cg_shock_volume_menu` | 6 |
| `cg_shock_volume_weapon` | 6 |
| `cg_shock_volume_voice` | 6 |
| `cg_shock_volume_item` | 6 |
| `cg_shock_volume_body` | 6 |
| `cg_shock_volume_local` | 6 |
| `cg_shock_volume_music` | 6 |
| `cg_shock_volume_announcer` | 6 |
| `cg_shock_volume_shellshock` | 6 |
| `cg_shock_mouse` | 6 |
| `cg_shock_mouse_maxpitchspeed` | 6 |
| `cg_shock_mouse_maxyawspeed` | 6 |
| `cg_shock_mouse_sensitivityscale` | 6 |
| `cg_shock_mouse_fadeTime` | 6 |

---

## `.camera` Kamera-útvonalak

> **SP ↔ MP átfedés:** **Nincs átfedés (SP-only).** Kizárólag SP kampány-átvezető jelenetekben használatos.

## Stock `.camera` Fájlok (4 db)
| `.camera` fájl | PAK | Méret (B) | Sorok | Első sorok (minta) |
|---|---|---:|---:|---|
| `cameras/loop01.camera` | `pak5.pk3` | 561 | 25 | `cameraPathDef { / time 10.000000` |
| `cameras/loop02.camera` | `pak5.pk3` | 561 | 25 | `cameraPathDef { / time 10.000000` |
| `cameras/loop03.camera` | `pak5.pk3` | 561 | 25 | `cameraPathDef { / time 10.000000` |
| `cameras/loop04.camera` | `pak5.pk3` | 561 | 25 | `cameraPathDef { / time 10.000000` |
