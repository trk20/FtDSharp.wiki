# WIP

## Installation

1. Download `FtDSharp.zip` AND `MirrorPrePatch.zip`
2. Extract BOTH zips into your `From The Depths/Mods/` folder (so that `plugin.json` files are at `Mods/FtDSharp../plugin.json` and `Mods/MirrorPrePatch/plugin.json`)
3. Launch the game - the mod loads automatically

#### Note: MirrorPrePatch is a fix for FtD attempting to load random assemblies like they're UI elements - you won't need to update it when you update the main mod.

## Your First Script

Place a **Programmable Block** on your construct. The default template compiles and runs immediately:

```csharp
using FtDSharp;
using static FtDSharp.Logging;
using static FtDSharp.Game;
//            \/ your script class
public class MyScript : IFtDSharp // < implements the FtDSharp interface
{
    public MyScript() // constructor runs once when the script is loaded/compiled
    {
        Log("Script initialized.");
        Log($"I am {MainConstruct.Name} at {MainConstruct.Position}");
    }

    public void Update(float deltaTime) // called every game tick (~40 Hz at 1x speed)
    {
        // Your logic here
    }
}
```

You can either write your script directly in the in-game editor (not recommended aside from quick tests) or write it in an external IDE with full IntelliSense support (recommended). See the [Editor Setup](#editor-setup-vscode) section below for instructions.
### Script Requirements

- Your script must have a class implementing `IFtDSharp`
- `IFtDSharp` requires one method: `void Update(float deltaTime)`
- Your script must not use any restricted namespaces (see [Blocked Namespaces](#blocked-namespaces) below)

### Blocked Namespaces

For security, the following are blocked:

- `System.IO`: file system access
- `System.Reflection`: reflection
- `System.Net`, `System.Net.*`: network access

## Script Lifecycle

1. You paste/type code into the Programmable Block and press "Save and Execute"
2. FtDSharp compiles it via Roslyn, and if successful:
   - Creates an instance of your class
   - The constructor runs once
   - `Update(float deltaTime)` runs every tick
3. If the source code changes, the script is recompiled when you next save/execute, and the constructor runs again
4. Compile errors show in the block's log with line numbers

## Editor Setup (VSCode)

For IntelliSense, autocompletion, and compile-time error checking:

1. Install [Visual Studio Code](https://code.visualstudio.com/) and the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension
2. Install the [.NET SDK 8.0+](https://dotnet.microsoft.com/download)
3. (Optional) Install some recommended VSCode extensions:
   - Prettier (code formatting)
   - Code Spell Checker (catch typos)
   - GitHub Copilot (for code suggestions/autocompletion - recently replaced IntelliCode extension)
4. (Optional) Install [Git](https://git-scm.com/install/) for version control of your scripts (this is more useful than you might think)
5. Open the `ScriptProject/` folder (inside the FtDSharp mod folder) in VSCode
6. Done - you should have full IntelliSense for the FtDSharp API and Unity types

The template project references `FtdSharp.dll` and `UnityEngine.CoreModule.dll`. Write your script in your IDE then copy the contents into the in-game Programmable Block.

## Static Classes

FtDSharp exposes game data through static classes. Use `using static` for convenient access:

```csharp
using static FtDSharp.Logging;  // Log(), LogWarning(), LogError(), ClearLogs()
using static FtDSharp.Game;     // MainConstruct, Time, TicksSinceStart
using static FtDSharp.AI;       // Mainframes, HighestPriorityMainframe
using static FtDSharp.Drawing;  // Arrow(), Line(), Sphere(), Cross(), etc.
```

| Static Class | Purpose                                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `Game`       | `MainConstruct`, `Time`, `TicksSinceStart`                                                                               |
| `AI`         | `Mainframes`, `HighestPriorityMainframe`                                                                                 |
| `Weapons`    | `All`, `Turrets`, `APS`, `CRAM`, `Lasers`, `Plasma`, `ParticleCannons`, `Flamers`, `SimpleWeapons`, `MissileControllers` |
| `Guidance`   | `Missiles` — active script-controllable missiles in flight                                                               |
| `Friendly`   | `All`, `AllExcludingSelf`, `Fleets`, `MyFleet`                                                                           |
| `Warnings`   | `IncomingProjectiles`, `IncomingMissiles`, `IncomingShells`                                                              |
| `Drawing`    | 3D shapes: `Arrow`, `Line`, `Point`, `Cross`, `Sphere`, `Circle`, `Gimbal`, `Clear`                                      |
| `Blocks`     | Auto-generated typed accessors for 200+ block types                                                                      |
| `Logging`    | `Log`, `LogWarning`, `LogError`, `ClearLogs`                                                                             |


## Type Hierarchy (Condensed)

```
ITargetable (Position, Velocity, Acceleration)
├── IConstruct (UniqueId, Name, BlockCount, Stability)
│   ├── ITarget (enemy — PositionError, firepower breakdown)
│   └── IFriendlyConstruct (Rotation, Forward, Yaw/Pitch/Roll, Fleet)
│       └── IMainConstruct (your construct — Propulsion, Weapons, Turrets, Missiles)

IBlock (UniqueId, Position, CustomName, Parent, IsOnRoot, Health, SubobjectDepth)
├── IWeapon (WeaponType, AimDirection, ProjectileSpeed, Track/Fire/AimAt)
│   ├── ITurret (Weapons, Azimuth, Elevation, aggregate status)
│   ├── IApsWeapon, ICramWeapon, ILaserWeapon, IMissileController, ...
│   └── ISimpleWeapon
└── 200+ auto-generated block interfaces (IAIMainframe, ISoundEmitter, ...)
```

## Next Steps

- [Weapons & Turrets](Weapons-&-Turrets): weapon control, tracking, typed weapon interfaces
- [Missiles & Guidance](Missiles): missile guidance, parts, visual effects
- [AI & Targeting](AI,-Targeting,-&-Friendlies): mainframes, targets, aimpoints
- [Drawing](Drawing): 3D debug visualization
- [Helpers](Helpers): PIDs, WeaponController