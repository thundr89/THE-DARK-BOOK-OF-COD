# `.efx`, `.sun`, `.shock` & `.camera` Formats

## 1. `.efx` Particle Effects (`fx/**/*.efx`)
Block-structured particle emitter scripts loaded with `loadfx("fx/...")` and spawned via `playfx`, `playfxOnTag`, or `playLoopedFx`.
```text
Particle
{
    count           4
    life            600 900
    velocity        0 0 80 20 20 120
    size            12 24
    alpha           0.8 0.0
    shaders         [ "gfx/effects/smoke" ]
}
```
- **Common Emitter Types:** `Particle`, `OrientedParticle`, `Line`, `Tail`, `Cylinder`, `Light`, `Sound`, `FxRunner`, `CameraShake`.

## 2. `.sun` Directional Lighting (`sun/*.sun`)
Key-value presets defining directional sun color, intensity, angles, flare shader, and blind/glare parameters for outdoor maps (`r_sunsprite_shader`, `r_sunflare_shader`, `r_sun_fx_position`).

## 3. `.shock` Shellshock Profiles (`shock/*.shock`)
Explosion/concussion screen-blur, vision-tint, sound-muffling, and movement-slowdown profiles precached with `precacheShellshock()` and triggered with `shellshock(name, duration)`.

## 4. `.camera` Scripted Camera Paths
Keyframe spline definitions for scripted fly-through / intro camera sequences.
