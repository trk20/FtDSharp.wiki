## Overview

FtDSharp provides typed access to weapon systems. All weapons implement `IWeapon` and are accessible via the `Weapons` static class. Turrets (`ITurret`) automatically coordinate weapons mounted on them.

## Accessing Weapons

Only weapons with an alive controlling local weapon controller (LWC) appear in these lists.

```csharp
// All weapons (excluding turrets)
foreach (var weapon in Weapons.All) { ... }

// Turrets
foreach (var turret in Weapons.Turrets) { ... }

// Typed collections
Weapons.APS            // IReadOnlyList<IApsWeapon>
Weapons.CRAM           // IReadOnlyList<ICramWeapon>
Weapons.Lasers         // IReadOnlyList<ILaserWeapon>
Weapons.Plasma         // IReadOnlyList<IPlasmaWeapon>
Weapons.ParticleCannons // IReadOnlyList<IParticleWeapon>
Weapons.Flamers        // IReadOnlyList<IFlamerWeapon>
Weapons.SimpleWeapons  // IReadOnlyList<ISimpleWeapon>
Weapons.MissileControllers // IReadOnlyList<IMissileController>
```

## Aiming & Tracking

(Note: Missile Controllers still have these methods, but they don't really apply since you don't aim missile launchers. Use the `Guidance` API for missile control)

All weapons implement `IWeaponControl`, which provides two approaches:

### Direct Aim (`AimAt`)

What it says on the box. Points the weapon at a world-space position.

```csharp
AimResult result = weapon.AimAt(worldPosition);
// result.IsOnTarget — weapon is pointing at the target
// result.CanAim     — weapon can physically reach the target
// result.IsBlocked  — something is blocking the aim
```

### Lead-Calculated Tracking (`Track`)

Calculates where to aim based on projectile speed, gravity, and target motion. This is the recommended approach for most use cases.

```csharp
var target = AI.HighestPriorityMainframe.PrimaryTarget;
TrackResult result = weapon.Track(target);

result.IsOnTarget        // Weapon is aimed at the lead point
result.CanAim            // Weapon can physically reach the target
result.IsReady           // Weapon has ammo/energy and is reloaded
result.CanFire           // Both on target AND ready
result.FlightTime        // Calculated flight time in seconds
result.AimPoint          // The calculated lead point (world position)
result.IsTerrainBlocking // Terrain would block the shot
```

### Track Overloads

```csharp
weapon.Track(ITargetable target);
weapon.Track(ITargetable target, TrackOptions options);
weapon.Track(Vector3 position, Vector3 velocity);
weapon.Track(Vector3 position, Vector3 velocity, Vector3 acceleration);
weapon.Track(Vector3 position, Vector3 velocity, Vector3 acceleration, TrackOptions options);
```

### Track Options

TrackOptions allow you to override aspects of default lead calculation:

```csharp
var options = new TrackOptions
{
    ProjectileSpeed = 500f,    // Override projectile speed (null = use actual)
    UseGravity = true,         // Account for gravity (default: true)
    ArcPreference = ArcPreference.PreferLow  // Ballistic arc preference
};

weapon.Track(target, options);
```

`ArcPreference` values: `PreferLow`, `PreferHigh`, `OnlyLow`, `OnlyHigh`.

Built-in presets: `TrackOptions.Default` (gravity + low arc), `TrackOptions.InstantHit` (no gravity/arc, for lasers or particle cannons).

### Firing

Parameterless `Fire` / `TryFireAt` use `FireOptions.Default`.
A controlling LWC is always required. Script aim and fire take control from that LWC.

```csharp
weapon.Fire();                    // Fire if ready (default options)
weapon.TryFireAt(worldPosition);  // Aim + fire if on target

// Per-call options
weapon.Fire(new FireOptions { RespectAiFiring = false }); // e.g. CIWS while AI weapons are Off
weapon.Fire(FireOptions.Unrestricted); // skip failsafe and AI firing checks
```

| Option            | Default | Effect                                                                       |
| ----------------- | ------- | ---------------------------------------------------------------------------- |
| `RespectFailsafe` | `true`  | Use the LWC failsafe when one is connected. Allow fire if none is connected. |
| `RespectAiFiring` | `true`  | Skip fire when the LWC mainframe has AI weapon firing Off.                   |

`FireOptions.Unrestricted` sets both to `false`. It does not remove the LWC requirement.

## Turrets

Turrets implement `ITurret : IWeapon` and coordinate weapons mounted on them.

```csharp
foreach (var turret in Weapons.Turrets.Where(t => t.Parent == null)) // root turrets only
{
    var result = turret.Track(target);

    // Individual weapon status
    foreach (var weapon in turret.Weapons)
        Log($"  {weapon.WeaponType}: CanFire={weapon.CanFire}");

    // Aggregate status
    turret.AnyCanFire  // Any mounted weapon can fire
    turret.AllCanFire  // All mounted weapons can fire
    turret.AnyOnTarget // Any weapon is on target
    turret.AnyReady    // Any weapon is ready

    if (turret.AnyCanFire) turret.Fire();
}
```

Turret properties:

| Property                      | Type                     | Description                                       |
| ----------------------------- | ------------------------ | ------------------------------------------------- |
| `Weapons`                     | `IReadOnlyList<IWeapon>` | All mounted weapons (including nested subobjects) |
| `Azimuth`                     | `float`                  | Current horizontal angle (degrees)                |
| `Elevation`                   | `float`                  | Current vertical angle if applicable (degrees)    |
| `AnyOnTarget` / `AllOnTarget` | `bool`                   | Any/all weapons on target                         |
| `AnyReady` / `AllReady`       | `bool`                   | Any/all weapons ready to fire                     |
| `AnyCanFire` / `AllCanFire`   | `bool`                   | Any/all weapons can fire (on target AND ready)    |

### Sub-Turrets

Turrets on turrets work naturally. Use `weapon.Parent` to check hierarchy:

```csharp
// Root turrets only (not mounted on another turret or subobject)
var rootTurrets = Weapons.Turrets.Where(t => t.Parent == null);

// Weapons on the main construct (not on any turret or subobject)
var standaloneWeapons = Weapons.All.Where(w => w.Parent == null);
```

Sub-turrets are controlled indirectly through their parent turret's `Track` and `Fire` methods, but will aim according to their mounted weapons' calculated `AimDirection`, not the parent turret's. This allows (for example) a sub-turret with lower velocity weapons to lead further ahead while the parent turret leads less for higher velocity weapons.

## Weapon Properties (`IWeapon`)

All weapons share these properties:

| Property           | Type         | Description                                                                                       |
| ------------------ | ------------ | ------------------------------------------------------------------------------------------------- |
| `WeaponType`       | `WeaponType` | `APS`, `CRAM`, `Missile`, `Laser`, `Plasma`, `ParticleCannon`, `Flamer`, `SimpleWeapon`, `Turret` |
| `AimDirection`     | `Vector3`    | World-space direction the weapon is aimed                                                         |
| `SlotMask`         | `int`        | Weapon slot mask (mostly ignored by scripts)                                                      |
| `ProjectileSpeed`  | `float`      | Projectile speed (m/s)                                                                            |
| `IsReady`          | `bool`       | Has ammo, reloaded, has energy, not cooling down                                                  |
| `OnTarget`         | `bool`       | On target (from last Track/AimAt this frame)                                                      |
| `CanAim`           | `bool`       | Can physically aim at target                                                                      |
| `IsBlocked`        | `bool`       | Shot would be blocked                                                                             |
| `CanFire`          | `bool`       | `OnTarget && IsReady` under default fire options (needs LWC, respects AI firing Off)              |
| `FlightTime`       | `float`      | Calculated flight time (from last Track)                                                          |
| `AimPoint`         | `Vector3`    | Calculated lead point (from last Track)                                                           |
| `BlockedByTerrain` | `bool`       | Terrain blocks the shot                                                                           |

Plus all `IBlock` properties: `WorldPosition`, `LocalPosition`, `Parent`, `IsOnRoot`, `UniqueId`, `CustomName`, `IsAlive`, `SubobjectDepth`, etc.

## Typed Weapon Interfaces

Use pattern matching to access weapon-specific properties:

```csharp
foreach (var weapon in Weapons.All)
{
    switch (weapon)
    {
        case IApsWeapon aps:
            Log($"APS: {aps.Gauge}mm, {aps.BarrelCount} barrels, loaded={aps.IsLoaded}");
            break;
        case ICramWeapon cram:
            Log($"CRAM: {cram.Gauge}mm, packed {cram.PackedFraction:P0}");
            break;
    }
}
```

...or get typed collections from the `Weapons` static class:

```csharp
foreach (var laser in Weapons.Lasers)
    Log($"Laser: firing={laser.IsFiring}, color={laser.Color}");

foreach (var aps in Weapons.APS)
    Log($"APS: {aps.Gauge}mm, {aps.BarrelCount} barrels, loaded={aps.IsLoaded}");
```

### Type-Specific Properties

<details>
<summary><strong>IApsWeapon</strong> — Advanced Projectile System</summary>

| Property                | Type    | Description                           |
| ----------------------- | ------- | ------------------------------------- |
| `Gauge`                 | `float` | Shell gauge in mm                     |
| `BarrelCount`           | `int`   | Number of barrels                     |
| `ShellCount`            | `int`   | Shells loaded in clip                 |
| `IsLoaded`              | `bool`  | Shell chambered and barrel ready      |
| `Inaccuracy`            | `float` | Angular inaccuracy (degrees)          |
| `RailgunChargeFraction` | `float` | Railgun charge (0–1, 0 if no railgun) |
| `RailgunCapacity`       | `float` | Max railgun energy capacity           |
| `RecoilCapacity`        | `float` | Recoil absorption from hydraulics     |

</details>

<details>
<summary><strong>ICramWeapon</strong> — CRAM Cannon</summary>

| Property          | Type    | Description                       |
| ----------------- | ------- | --------------------------------- |
| `Gauge`           | `float` | Shell gauge in mm                 |
| `PackedFraction`  | `float` | Packing progress (0–1)            |
| `AmmoCount`       | `float` | Packed pellets                    |
| `MinPackFraction` | `float` | Minimum packing before fire (0–1) |

</details>

<details>
<summary><strong>ILaserWeapon</strong> — Laser System</summary>

| Property                 | Type    | Description                                   |
| ------------------------ | ------- | --------------------------------------------- |
| `IsFiring`               | `bool`  | Beam currently firing                         |
| `Color`                  | `Color` | Beam color                                    |
| `HoldFireEnergyFraction` | `float` | Energy fraction below which weapon holds fire |

</details>

<details>
<summary><strong>IMissileController</strong> — Missile Controller</summary>

| Property             | Type         | Description                                     |
| -------------------- | ------------ | ----------------------------------------------- |
| `LoadedMissileCount` | `int`        | Loaded (ready) missiles across all tubes        |
| `TotalTubeCount`     | `int`        | Total missile tubes                             |
| `FiringMode`         | `FiringMode` | `Continuous`, `Salvo`, or `FullSalvo` (get/set) |
| `LastFireTime`       | `float`      | Game time of last launch                        |

</details>

<details>
<summary><strong>IPlasmaWeapon</strong> — Plasma Cannon</summary>

| Property                           | Type    | Description                     |
| ---------------------------------- | ------- | ------------------------------- |
| `ChargesReady`                     | `int`   | Charges ready to fire           |
| `IsFullyCharged`                   | `bool`  | At maximum capacity             |
| `Temperature` / `TemperatureLimit` | `float` | Temperature and stall threshold |
| `IsStalled`                        | `bool`  | Overheated and stalled          |
| `BurstSize`                        | `int`   | Shots per burst                 |
| `RateOfFire`                       | `float` | RPM                             |
| `Color`                            | `Color` | Projectile color                |

</details>

<details>
<summary><strong>IParticleWeapon</strong> — Particle Cannon (PAC)</summary>

| Property         | Type    | Description                       |
| ---------------- | ------- | --------------------------------- |
| `IsLoaded`       | `bool`  | Fully charged and ready           |
| `ChargeFraction` | `float` | Charge level (0–1)                |
| `IsDamaged`      | `bool`  | Arms/segments broken              |
| `Attenuation`    | `float` | Beam damage attenuation           |
| `BeamCount`      | `int`   | Beams per shot                    |
| `Color`          | `Color` | Beam color                        |
| `OverClocking`   | `float` | Overclocking multiplier (1.0–2.0) |

</details>

<details>
<summary><strong>IFlamerWeapon</strong> — Flamethrower</summary>

| Property      | Type    | Description              |
| ------------- | ------- | ------------------------ |
| `Range`       | `float` | Effective range (meters) |
| `CurrentFuel` | `float` | Available fuel           |
| `FuelPerShot` | `float` | Fuel consumed per shot   |
| `Intensity`   | `float` | Current intensity        |
| `FlameColor`  | `Color` | Flame color              |

</details>

<details>
<summary><strong>ISimpleWeapon</strong> — Simple Weapon</summary>

| Property           | Type  | Description      |
| ------------------ | ----- | ---------------- |
| `LoadedShellCount` | `int` | Shells loaded    |
| `ShellCapacity`    | `int` | Maximum capacity |

</details>

## Example: Basic Weapon Control

```csharp
public class WeaponControl
{
    [OnPhysicsTick]
    public void Update()
    {
        var target = AI.HighestPriorityMainframe.PrimaryTarget;
        if (target == null) return;

        foreach (var turret in Weapons.Turrets.Where(t => t.Parent == null))
        {
            turret.Track(target);
            var color = turret.CanFire ? Color.green : (turret.CanAim ? Color.yellow : Color.red);
            Drawing.Point(turret.WorldPosition, color, size: 3f);

            if (turret.CanFire) turret.Fire();
        }

        foreach (var weapon in Weapons.All.Where(w => w.Parent == null))
        {
            if (weapon.Track(target).CanFire)
                weapon.Fire();
        }
    }
}
```
