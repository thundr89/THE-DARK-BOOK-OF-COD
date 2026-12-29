# `weapons/` & `vehicles/` Definition Files

## 1. `weapons/` (`weapons/sp/*` & `weapons/mp/*`)
Backslash-delimited key-value records (`WEAPONFILE\key\value\...`) defining ballistics, magazine/reserve ammo, fire rate, recoil, spread, view/world models, and sound aliases.
- **Key Parameters:** `displayName`, `damage`, `minDamage`, `maxDamageRange`, `clipSize`, `maxAmmo`, `startAmmo`, `fireTime`, `reloadTime`, `viewModel`, `worldModel`, `fireSound`, `reloadSound`, `aimDownSightTime`, `moveSpeedScale`.
- **GSC Interaction:** Queried via `getWeaponModel`, `getCurrentWeapon`, `getFractionMaxAmmo`, `giveWeapon`, `giveMaxAmmo`, `takeWeapon`.

## 2. `vehicles/` (SP-Only)
Backslash-delimited physics and combat profiles for SP tanks, trucks, cars, boats, and aircraft (`panzeriv`, `tiger`, `t34`, `sherman`, `germantruck`, `peugeot`, `kubelwagon`, `barge`, `stuka`, `c47`).
- **Key Parameters:** `type`, `model`, `turretWeapon`, `turretHorizSpanLeft/Right`, `turretVertSpanUp/Down`, `maxSpeed`, `accel`, `collisionDamage`, `engineSnd`, `treadFx`.
- **GSC Interaction:** Driven via `attachPath`, `startPath`, `setSpeed`, `setWaitSpeed`, `setSwitchNode`, `setTurretTargetEnt`, `fireTurret`, `getWheelSurface`.
