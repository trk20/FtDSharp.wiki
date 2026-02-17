## Overview

The `AI` static class provides access to AI mainframes on your construct. Each mainframe tracks enemies and selects targets based on priority. Use mainframes to get target information for weapon control and missile guidance.

The Friendly and Warnings classes provide additional situational awareness of both friendly vehicles and incoming projectiles.

## Mainframes

```csharp
// Highest priority mainframe (usually what you want)
var mainframe = AI.HighestPriorityMainframe;

// All mainframes, sorted by priority (lower number = higher priority)
foreach (var mf in AI.Mainframes)
    Log($"Mainframe {mf.Block.UniqueId}: priority={mf.Block.Priority}");
```

### Getting Targets

```csharp
var mainframe = AI.HighestPriorityMainframe;

// Primary (highest priority) target
ITarget? target = mainframe.PrimaryTarget;

// All tracked targets, ordered by priority
IReadOnlyList<ITarget> targets = mainframe.Targets;
```

### Aimpoints

Mainframes calculate aimpoints that account for detection error — this is where weapons should actually aim, not `target.Position` directly:

```csharp
if (target != null)
{
    Vector3 aimpoint = mainframe.GetAimpoint(target);
    // aimpoint includes detection error, just like other systems
}
```

### Setting Primary Target

Force a specific target as primary. Persists until changed, cleared, or target is lost:

```csharp
mainframe.SetPrimaryTarget(target);  // Force this target
mainframe.SetPrimaryTarget(null);    // Clear override, revert to auto
```

## The Target Hierarchy

```
ITargetable        — Position, Velocity, Acceleration
└── IConstruct     — UniqueId, Name, BlockCount, Stability, Volume
    └── ITarget    — Enemy target with detection info and firepower breakdown
```

### ITargetable

The base interface for anything that can be tracked. Used by `weapon.Track()`:

| Property       | Type      | Description         |
| -------------- | --------- | ------------------- |
| `Position`     | `Vector3` | World position      |
| `Velocity`     | `Vector3` | Velocity (m/s)      |
| `Acceleration` | `Vector3` | Acceleration (m/s²) |

Both enemy targets (`ITarget`) and incoming projectiles (`IProjectileWarning`) also implement `ITargetable`, so you can track either with weapons.

### IConstruct

Adds identification and structural data:

| Property          | Type     | Description         |
| ----------------- | -------- | ------------------- |
| `UniqueId`        | `int`    | Unique construct ID |
| `Name`            | `string` | Construct name      |
| `Volume`          | `float`  | Total volume        |
| `AliveBlockCount` | `int`    | Living blocks       |
| `BlockCount`      | `int`    | Total blocks        |
| `Stability`       | `float`  | Stability factor    |

### ITarget

Enemy-specific data with detection error and combat analysis:

| Property                                 | Type    | Description                         |
| ---------------------------------------- | ------- | ----------------------------------- |
| `PositionError`                          | `float` | Detection error applied to position |
| `TotalFirePower`                         | `float` | Combined firepower score            |
| `ApsPower`                               | `float` | APS firepower                       |
| `CramPower`                              | `float` | CRAM firepower                      |
| `MissilePower`                           | `float` | Missile firepower                   |
| `LaserPower`                             | `float` | Laser firepower                     |
| `PacPower`                               | `float` | PAC firepower                       |
| `PlasmaPower`                            | `float` | Plasma firepower                    |
| `FlamerPower`                            | `float` | Flamer firepower                    |
| `SimpleCannonPower` / `SimpleLaserPower` | `float` | Simple weapon firepower             |
| `MeleePower`                             | `float` | Melee firepower                     |
| `ArmorCostPercent`                       | `float` | Percent of cost spent on armor      |
| `PropulsionScore`                        | `float` | Propulsion priority score           |
| `PowerScore`                             | `float` | Power priority score                |
| `AICount`                                | `float` | Number of AI mainframes on target   |

## Mainframe Block Properties

The underlying block (`mainframe.Block`) exposes configuration:

| Property                  | Type    | Description                                |
| ------------------------- | ------- | ------------------------------------------ |
| `Priority`                | `int`   | Mainframe priority (lower = higher)        |
| `AIMainframeTotalGPP`     | `float` | Total general processing power             |
| `AIMainframeTotalGPPFree` | `float` | Free processing power                      |
| `MinimumDetectionPoints`  | `float` | Min detection points override (get/set)    |
| `BearingWeighting`        | `float` | Bearing estimate averaging time (get/set)  |
| `RangeWeighting`          | `float` | Range estimate averaging time (get/set)    |
| `SpeedWeighting`          | `float` | Speed calculation averaging time (get/set) |
| `AttackSalvage`           | `bool`  | Attack salvage setting (get/set)           |

## Fleet & Friendlies

Access allied constructs and fleet information:

```csharp
// All friendly constructs
foreach (var ally in Friendly.All)
    Log($"{ally.Name}: {ally.Position}");

// Excluding self
foreach (var ally in Friendly.AllExcludingSelf)
    Drawing.Sphere(ally.Position, 10f, Color.blue);

// Fleet info
var fleet = Friendly.MyFleet;
Log($"Fleet: {fleet.Name}, {fleet.Members.Count} members, flagship: {fleet.Flagship.Name}");

// All fleets
foreach (var f in Friendly.Fleets)
    Log($"Fleet {f.Name}: {f.Members.Count} members at {f.Position}");
```

### IFriendlyConstruct

Friendly constructs (including your own) provide orientation:

| Property   | Type         | Description                 |
| ---------- | ------------ | --------------------------- |
| `Rotation` | `Quaternion` | Current rotation            |
| `Forward`  | `Vector3`    | Forward direction           |
| `Yaw`      | `float`      | Yaw angle (-180° to 180°)   |
| `Pitch`    | `float`      | Pitch angle (-180° to 180°) |
| `Roll`     | `float`      | Roll angle (-180° to 180°)  |
| `Fleet`    | `IFleet`     | Fleet membership            |

### IFleet

| Property   | Type                                | Description           |
| ---------- | ----------------------------------- | --------------------- |
| `Id`       | `int`                               | Fleet ID              |
| `Name`     | `string`                            | Fleet name            |
| `Position` | `Vector3`                           | Fleet center position |
| `Rotation` | `Quaternion`                        | Fleet rotation        |
| `Flagship` | `IFriendlyConstruct`                | The flagship          |
| `Members`  | `IReadOnlyList<IFriendlyConstruct>` | All fleet members     |

## Incoming Projectile Warnings

Detect and respond to incoming fire:

```csharp
// All incoming projectiles
foreach (var warning in Warnings.IncomingProjectiles)
    Drawing.Cross(warning.Position, Color.red, scale: 2f);

// Incoming missiles only
foreach (var missile in Warnings.IncomingMissiles)
    Drawing.Arrow(missile.Position, missile.Position + missile.Velocity, Color.red);

// Incoming shells only (APS + CRAM)
foreach (var shell in Warnings.IncomingShells)
    Log($"Shell at {shell.Position}, diameter={shell.Diameter}m");

// Filter by type
foreach (var cram in Warnings.GetByType(ProjectileType.Cram))
    Log($"CRAM incoming!");
```

### IProjectileWarning : ITargetable

| Property               | Type             | Description                           |
| ---------------------- | ---------------- | ------------------------------------- |
| `Type`                 | `ProjectileType` | `Unknown`, `Missile`, `Shell`, `Cram` |
| `Diameter`             | `float`          | Projectile diameter (meters)          |
| `TimeSinceFiring`      | `float`          | Seconds since fired                   |
| `TimeSinceLastSpotted` | `float`          | Seconds since last spotted            |
| `IsFake`               | `bool`           | Fake projectile (from avoidance GUI)  |
| `ShotsFiredAt`         | `int`            | Shots our CIWS fired at this          |
| `CiwsAimingAt`         | `int`            | CIWS turrets currently aiming at this |

Since `IProjectileWarning` implements `ITargetable`, you can aim weapons at incoming projectiles directly:

```csharp
// CIWS: track and fire at incoming missiles
foreach (var incoming in Warnings.IncomingMissiles)
{
    foreach (var weapon in Weapons.SimpleWeapons)
        if (weapon.Track(incoming).CanFire)
            weapon.Fire();
}
```

## Example: Multi-Mainframe Comparison

```csharp
using FtDSharp;
using UnityEngine;
using static FtDSharp.Logging;
using static FtDSharp.Drawing;

public class MultiAI : IFtDSharp
{
    public void Update(float deltaTime)
    {
        ClearLogs();

        foreach (var mainframe in AI.Mainframes)
        {
            var target = mainframe.PrimaryTarget;
            if (target == null) continue;

            Vector3 aimpoint = mainframe.GetAimpoint(target);
            var color = mainframe == AI.HighestPriorityMainframe ? Color.green : Color.yellow;

            Sphere(aimpoint, 5f, color);
            Log($"MF priority {mainframe.Block.Priority}: target={target.Name}, "
              + $"error={target.PositionError:F1}m, firepower={target.TotalFirePower:F0}");
        }
    }
}
```
