## Overview

The `Drawing` static class provides 3D shape rendering for debugging, visualization, and visual feedback. Shapes are drawn in world space and automatically expire after a set duration.

```csharp
using static FtDSharp.Drawing;
```
## Duration & Timing

- `duration = 1` (default) — shape lasts 1 game frame, then disappears
- `duration = 40` — shape persists for 40 frames (~1 second at 1x speed)
- `fade = true` — shape fades out over its duration

For continuous visualization, draw shapes every frame in `Update()` with `duration: 1`.

## Shapes

### Arrow

Draws an arrow from one point to another with an arrowhead.

```csharp
Arrow(Vector3 start, Vector3 end, Color color, float width = 2, float duration = 1, bool fade = false)
```

```csharp
Arrow(weapon.WorldPosition, weapon.WorldPosition + weapon.AimDirection * 30f, Color.green);
```

### Line

Draws a line between two points.

```csharp
Line(Vector3 start, Vector3 end, Color color, float width = 2, float duration = 1, bool fade = false)
```

```csharp
Line(missile.Position, target.Position, Color.red, width: 1f);
```

### Point

Draws a point marker at a position.

```csharp
Point(Vector3 position, Color color, float size = 2, float duration = 1, bool fade = false)
```

```csharp
Point(turret.WorldPosition, Color.yellow, size: 3f);
```

### Cross

Draws a 3D cross (6 lines along all axes). Good for marking positions clearly.

```csharp
Cross(Vector3 position, Color color, float width = 2, float scale = 1, float duration = 1, bool fade = false)
```

```csharp
Cross(target.Position, Color.red, scale: 5f);
```

### Sphere

Draws a wireframe sphere (3 perpendicular circles).

```csharp
Sphere(Vector3 position, float radius, Color color, float width = 2, float duration = 1, bool fade = false)
```

```csharp
Sphere(target.Position, radius: 20f, Color.red);
Sphere(ally.Position, radius: 10f, Color.blue);
```

### Circle

Draws a circle with a specified normal direction or rotation.

```csharp
Circle(Vector3 position, float radius, Color color, Vector3 normal, float width = 2, float duration = 1, bool fade = false)
Circle(Vector3 position, float radius, Color color, Quaternion rotation, float width = 2, float duration = 1, bool fade = false)
```

```csharp
// Horizontal circle (normal pointing up)
Circle(myPos, 50f, Color.green, Vector3.up);

// Circle aligned to construct rotation
Circle(myPos, 30f, Color.blue, Game.MainConstruct.Rotation);
```

### Gimbal

Draws three axis-colored circles (red=X, green=Y, blue=Z) showing orientation.

```csharp
Gimbal(Vector3 position, float radius, Quaternion rotation, float width = 2, float duration = 1)
```

```csharp
Gimbal(Game.MainConstruct.Position, 15f, Game.MainConstruct.Rotation);
```

### Clear

Removes all currently drawn shapes.

```csharp
Clear();
```

## Defaults

| Parameter       | Default        |
| --------------- | -------------- |
| `width`         | `2f`           |
| `duration`      | `1f` (1 frame) |
| `fade`          | `false`        |
| `scale` (Cross) | `1f`           |
| `size` (Point)  | `2f`           |

## Common Patterns

### Target Indicator

```csharp
var target = AI.HighestPriorityMainframe?.PrimaryTarget;
if (target != null)
{
    Sphere(target.Position, 5f, Color.red);
    Arrow(Game.MainConstruct.Position, target.Position, Color.yellow);
}
```

### Weapon Status Visualization

```csharp
foreach (var weapon in Weapons.All)
{
    var color = weapon.CanFire ? Color.green : (weapon.CanAim ? Color.yellow : Color.red);
    Arrow(weapon.WorldPosition, weapon.WorldPosition + weapon.AimDirection * 20f, color, width: 1f);
}
```

### Range Ring

```csharp
// Horizontal engagement range circle
Circle(Game.MainConstruct.Position, 500f, Color.green, Vector3.up, width: 1f);
```

### Incoming Projectile Warning Display

```csharp
foreach (var warning in Warnings.IncomingProjectiles)
{
    Cross(warning.Position, Color.red, scale: 3f);
    Arrow(warning.Position, warning.Position + warning.Velocity.normalized * 20f, Color.red, width: 1f);
}
```

## Example: Full Debug Display

```csharp
using FtDSharp;
using UnityEngine;
using static FtDSharp.Drawing;

public class DebugHUD : IFtDSharp
{
    public void Update(float deltaTime)
    {
        var pos = Game.MainConstruct.Position;
        var rot = Game.MainConstruct.Rotation;

        // Orientation gimbal
        Gimbal(pos + Vector3.up * 20f, 10f, rot);

        // Range rings
        Circle(pos, 200f, Color.yellow, Vector3.up, width: 1f);
        Circle(pos, 500f, Color.green, Vector3.up, width: 1f);

        // Targets
        foreach (var target in AI.HighestPriorityMainframe.Targets)
            Sphere(target.Position, 8f, Color.red);

        // Friendlies
        foreach (var ally in Friendly.AllExcludingSelf)
            Sphere(ally.Position, 8f, Color.blue);

        // Incoming
        foreach (var warning in Warnings.IncomingProjectiles)
            Cross(warning.Position, Color.magenta, scale: 4f);
    }
}
```
