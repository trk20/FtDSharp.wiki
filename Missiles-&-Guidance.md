## Overview

FtDSharp gives you direct control over missiles, allowing you to aim, detonate, control visual effects, and query parts. Active missiles are accessed via the `Guidance` static class.


## Accessing Missiles

```csharp
// All active script-controllable missiles launched by this construct
foreach (var missile in Guidance.Missiles)
{
    Log($"Missile {missile.Id}: pos={missile.Position}, fuel={missile.Fuel}");
}
```

Note: only missiles from launchers with Lua/script transceivers appear in `Guidance.Missiles`. Missiles without transceivers are not script-controllable.

## Basic Guidance

```csharp
public void Update(float deltaTime)
{
    var target = AI.HighestPriorityMainframe?.PrimaryTarget;

    // Fire all missile controllers
    foreach (var controller in Weapons.MissileControllers)
        controller.Fire();

    if (target == null)
    {
        foreach (var m in Guidance.Missiles) m.Detonate();
        return;
    }

    foreach (var missile in Guidance.Missiles)
        missile.AimAt(target.Position);
}
```

### Lead-Calculated Guidance

```csharp
foreach (var missile in Guidance.Missiles)
{
    float timeToImpact = Vector3.Distance(missile.Position, target.Position)
                       / missile.Velocity.magnitude;

    Vector3 predicted = target.Position
                      + target.Velocity * timeToImpact
                      + 0.5f * target.Acceleration * timeToImpact * timeToImpact;

    missile.AimAt(predicted);
}
```

## Missile Properties

| Property          | Type                | Description                                                           |
| ----------------- | ------------------- | --------------------------------------------------------------------- |
| `Id`              | `int`               | Unique missile ID                                                     |
| `Size`            | `MissileSize`       | Enum - `SMALL`, `MEDIUM`, `LARGE`, `HUGE`                             |
| `Length`          | `float`             | Length in meters                                                      |
| `TimeSinceLaunch` | `float`             | Ticks since launch                                                    |
| `Fuel`            | `float`             | Total fuel remaining                                                  |
| `BurnRate`        | `float`             | Fuel burn rate                                                        |
| `Position`        | `Vector3`           | World position                                                        |
| `Velocity`        | `Vector3`           | Velocity (m/s)                                                        |
| `Thrust`          | `float`             | Current thrust                                                        |
| `Rotation`        | `Quaternion`        | World rotation                                                        |
| `Forward`         | `Vector3`           | Forward direction                                                     |
| `Launcher`        | `IMissileLauncher?` | Launcher that fired this missile, or null (not currently implemented) |

## Missile Methods

| Method                                      | Description                                                       |
| ------------------------------------------- | ----------------------------------------------------------------- |
| `AimAt(Vector3 aimPoint)`                   | Aims at a world coordinate                                        |
| `Detonate()`                                | Detonates immediately                                             |
| `SetVariableThrustFraction(float fraction)` | Sets thrust fraction for variable thrusters or torpedo propellers |

## Missile Parts

Missiles are composed of typed parts. Query them generically or by type:

```csharp
foreach (var missile in Guidance.Missiles)
{
    // All parts
    foreach (var part in missile.Parts)
        Log($"  Part: {part.PartType}");

    // Typed access to a specific part
    var frag = missile.GetPart<IFragWarhead>();
    frag?.ConeAngle = 45f; // use null-conditional operator in case the part is missing
    frag?.ElevationOffset = 10f;

    // Check for a part type
    if (missile.HasPart<IVariableThruster>())
        missile.SetVariableThrustFraction(0.5f);

    // All parts of a type
    foreach (var thruster in missile.GetParts<IShortRangeThruster>())
        Log($"  Short range thruster burn time: {thruster.BurnTime}s");
}
```

### Part Types

| Interface             | Game Part            | Key Properties (get/set)                                                                    |
| --------------------- | -------------------- | ------------------------------------------------------------------------------------------- |
| `IAltitudeFuse`       | Altitude fuse        | `MinimumAltitude`                                                                           |
| `IApnGuidance`        | APN guidance         | —                                                                                           |
| `IBallastTank`        | Ballast tank         | `FloatHeightDecrease`, `BuoyancyModifier`                                                   |
| `IBeamRider`          | Beam rider           | `OursOnly`                                                                                  |
| `ICableDrum`          | Cable drum           | `CableLength` (read-only)                                                                   |
| `IExplosiveWarhead`   | HE warhead           | —                                                                                           |
| `IEmpWarhead`         | EMP warhead          | —                                                                                           |
| `IFragWarhead`        | Frag warhead         | `ConeAngle` (1–180°), `ElevationOffset` (-90–90°)                                           |
| `IHarpoon`            | Harpoon              | `CableLength` (read-only)                                                                   |
| `IIncendiaryWarhead`  | Incendiary warhead   | `Intensity`, `Oxidizer`                                                                     |
| `IInterceptor`        | Interceptor          | —                                                                                           |
| `IIrSeeker`           | IR seeker            | `MaximumAngleOffNose`                                                                       |
| `IMagnet`             | Magnet               | `Range`, `StartDelay`                                                                       |
| `IMirvEjector`        | MIRV ejector         | `SpeedInheritance`                                                                          |
| `IMirvHolder`         | MIRV holder          | `DistanceToTarget`, `ElapsedTime`, `DropStagger`, `EjectionVelocity`, `EjectionSpread`, ... |
| `IOneTurn`            | One-turn module      | `DownRangeAimDistance`, `StartDelay`                                                        |
| `IRadarSeeker`        | Radar seeker         | `MaximumAngleOffNose`                                                                       |
| `IShapedChargeHead`   | Shaped charge        | `PenetrationFactor`                                                                         |
| `IShortRangeThruster` | Short-range thruster | `BurnTime`                                                                                  |
| `ISignalProcessor`    | Signal processor     | —                                                                                           |
| `ISimpleIrSeeker`     | Simple IR seeker     | `MinDecoyStrengthMultiplier`                                                                |
| `ISonarSeeker`        | Sonar seeker         | —                                                                                           |
| `IStickyFlare`        | Sticky flare         | `IgniteTime`, `DropDelay`                                                                   |
| `IThumperHead`        | Thumper head         | —                                                                                           |
| `ITorpedoPropeller`   | Torpedo propeller    | `Thrust`                                                                                    |
| `ITurningThruster`    | Turning thruster     | `MaxFuelPercentage`                                                                         |
| `IVariableThruster`   | Variable thruster    | `Thrust`                                                                                    |
| `ISecondaryPropeller` | Secondary propeller  | `Thrust`                                                                                    |

## Visual Effects

Each missile exposes three visual controls: trail, flame, and engine light.

### Trail

```csharp
missile.Trail.Variant  // TrailType.Smoke or TrailType.Ion (read-only)
missile.Trail.Color = Color.cyan;
missile.Trail.Enabled = true;
```

### Flame

```csharp
missile.Flame.Color = Color.yellow;
missile.Flame.Enabled = false; // hide flame
```

### Engine Light

```csharp
missile.EngineLight.Color = new Color(1f, 0.5f, 0f);
missile.EngineLight.Enabled = true;
```

Example In-Game:
<img width="706" height="283" alt="image" src="https://github.com/user-attachments/assets/f0329e4c-ce38-4380-ac92-2b438bc7cbd1" />

## Missile Controllers

Missile controllers are also accessible as `IMissileController` via `Weapons.MissileControllers`

```csharp
// Fire all missile controllers
foreach (var controller in Weapons.MissileControllers)
    controller.Fire();
```

`IMissileController` properties: `LoadedMissileCount`, `TotalTubeCount`, `FiringMode` (get/set: `Continuous`/`Salvo`/`FullSalvo`), `LastFireTime`.

## Example: Predictive Guidance with Visual Feedback

```csharp
using FtDSharp;
using UnityEngine;
using static FtDSharp.Drawing;

public class GuidanceDemo : IFtDSharp
{
    public void Update(float deltaTime)
    {
        var target = AI.HighestPriorityMainframe?.PrimaryTarget;
        foreach (var controller in Weapons.MissileControllers) controller.Fire();

        if (target == null) return;

        foreach (var missile in Guidance.Missiles)
        {
            float tti = Vector3.Distance(missile.Position, target.Position)
                      / missile.Velocity.magnitude;

            Vector3 predicted = target.Position + target.Velocity * tti;
            missile.AimAt(predicted);

            // Visualize guidance
            Arrow(missile.Position, predicted, Color.green);
            Cross(predicted, Color.red, scale: 3f);

            // Color trail based on distance
            float dist = Vector3.Distance(missile.Position, target.Position);
            missile.Trail.Color = Color.Lerp(Color.red, Color.green, Mathf.Clamp01(dist / 500f));
        }
    }
}
```

### Future Addition: Seeker Detection Access
