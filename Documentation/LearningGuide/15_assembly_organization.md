# Chapter 15: Assembly Organization

## Overview

This chapter examines how Megacity Metro organizes its code into assemblies for clean separation of concerns, optimized compilation, and proper client/server isolation.

---

## Assembly Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ASSEMBLY DEPENDENCY GRAPH                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    ┌─────────────────────┐                      │
│                    │      AUTHORING      │  (Editor Only)       │
│                    │ Baking, MonoBehavs  │                      │
│                    └──────────┬──────────┘                      │
│                               │                                  │
│                               ▼                                  │
│                    ┌─────────────────────┐                      │
│                    │     COMPONENTS      │  (Shared)            │
│                    │   IComponentData    │                      │
│                    └──────────┬──────────┘                      │
│                               │                                  │
│              ┌────────────────┼────────────────┐                │
│              ▼                ▼                ▼                │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│   │    CLIENT    │  │     MIX      │  │    SERVER    │        │
│   │  Client-only │  │   Shared     │  │  Server-only │        │
│   │   Systems    │  │   Systems    │  │   Systems    │        │
│   └──────────────┘  └──────────────┘  └──────────────┘        │
│              │                │                │                │
│              └────────────────┴────────────────┘                │
│                               │                                  │
│                               ▼                                  │
│                    ┌─────────────────────┐                      │
│                    │       UTILS         │                      │
│                    │ Helpers, Extensions │                      │
│                    └─────────────────────┘                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Assembly Definitions

### Main Assemblies

| Assembly | Purpose | Included In |
|----------|---------|-------------|
| `Unity.MegacityMetro.Components` | Component definitions | All builds |
| `Unity.MegacityMetro.Authoring` | Baking code | Editor only |
| `Unity.MegacityMetro.Client` | Client systems | Client builds |
| `Unity.MegacityMetro.Server` | Server systems | Server builds |
| `Unity.MegacityMetro.Mix` | Shared systems | All builds |
| `Unity.MegacityMetro.Utils` | Utilities | All builds |
| `Unity.NetCode.Extensions` | Netcode helpers | All builds |
| `Unity.MegacityMetro.Common` | Common code | All builds |

### Directory Structure

```
Assets/Scripts/
├── Components/
│   ├── Unity.MegacityMetro.Components.asmdef
│   └── Gameplay/
│       ├── Player/
│       ├── Vehicle/
│       └── Traffic/
│
├── Authoring/
│   ├── Unity.MegacityMetro.Authoring.asmdef
│   ├── Player/
│   └── Traffic/
│
├── Gameplay/
│   ├── Client/
│   │   ├── Unity.MegacityMetro.Gameplay.Client.asmdef
│   │   ├── Audio/
│   │   ├── Camera/
│   │   ├── Player/
│   │   └── UI/
│   │
│   ├── Server/
│   │   ├── Unity.MegacityMetro.Gameplay.Server.asmdef
│   │   ├── Netcode/
│   │   └── Shooting/
│   │
│   └── Mix/
│       ├── Unity.MegacityMetro.Gameplay.Mix.asmdef
│       ├── Player/
│       └── Shooting/
│
├── Utils/
│   ├── Unity.MegacityMetro.Utils.asmdef
│   ├── Misc/
│   └── NetcodeExtensions/
│
└── Common/
    └── Unity.MegacityMetro.Common.asmdef
```

---

## Assembly Definition Files

### Components Assembly

```json
// Unity.MegacityMetro.Components.asmdef
{
    "name": "Unity.MegacityMetro.Components",
    "rootNamespace": "Unity.MegacityMetro",
    "references": [
        "Unity.Entities",
        "Unity.Mathematics",
        "Unity.Collections",
        "Unity.NetCode",
        "Unity.Physics"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": true
}
```

**Key Points:**
- No platform restrictions (included everywhere)
- References core Unity packages
- `allowUnsafeCode` for physics/burst

### Authoring Assembly

```json
// Unity.MegacityMetro.Authoring.asmdef
{
    "name": "Unity.MegacityMetro.Authoring",
    "rootNamespace": "Unity.MegacityMetro.Authoring",
    "references": [
        "Unity.MegacityMetro.Components",
        "Unity.Entities",
        "Unity.Entities.Hybrid",
        "Unity.NetCode",
        "Unity.Physics"
    ],
    "includePlatforms": [
        "Editor"
    ],
    "excludePlatforms": [],
    "allowUnsafeCode": true
}
```

**Key Points:**
- `includePlatforms: ["Editor"]` - Only in editor
- References Components for component types
- Not included in any player build

### Client Assembly

```json
// Unity.MegacityMetro.Gameplay.Client.asmdef
{
    "name": "Unity.MegacityMetro.Gameplay.Client",
    "rootNamespace": "Unity.MegacityMetro.Gameplay",
    "references": [
        "Unity.MegacityMetro.Components",
        "Unity.MegacityMetro.Gameplay.Mix",
        "Unity.MegacityMetro.Utils",
        "Unity.Entities",
        "Unity.NetCode",
        "Unity.InputSystem"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "defineConstraints": [
        "!UNITY_SERVER"
    ],
    "allowUnsafeCode": true
}
```

**Key Points:**
- `defineConstraints: ["!UNITY_SERVER"]` - Excluded from server builds
- References Mix assembly for shared code
- Includes InputSystem for client input

### Server Assembly

```json
// Unity.MegacityMetro.Gameplay.Server.asmdef
{
    "name": "Unity.MegacityMetro.Gameplay.Server",
    "rootNamespace": "Unity.MegacityMetro.Gameplay",
    "references": [
        "Unity.MegacityMetro.Components",
        "Unity.MegacityMetro.Gameplay.Mix",
        "Unity.MegacityMetro.Utils",
        "Unity.Entities",
        "Unity.NetCode"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "defineConstraints": [
        "UNITY_SERVER"
    ],
    "allowUnsafeCode": true
}
```

**Key Points:**
- `defineConstraints: ["UNITY_SERVER"]` - Only in server builds
- No InputSystem (server doesn't handle local input)

### Mix Assembly

```json
// Unity.MegacityMetro.Gameplay.Mix.asmdef
{
    "name": "Unity.MegacityMetro.Gameplay.Mix",
    "rootNamespace": "Unity.MegacityMetro.Gameplay",
    "references": [
        "Unity.MegacityMetro.Components",
        "Unity.MegacityMetro.Utils",
        "Unity.Entities",
        "Unity.NetCode",
        "Unity.Physics"
    ],
    "includePlatforms": [],
    "excludePlatforms": [],
    "allowUnsafeCode": true
}
```

**Key Points:**
- No platform constraints (shared by all)
- Contains predicted systems
- Both Client and Server reference this

---

## Build Inclusion Matrix

```
┌────────────────────────────┬─────────────┬─────────────┬─────────┐
│        Assembly            │   Client    │   Server    │  Editor │
├────────────────────────────┼─────────────┼─────────────┼─────────┤
│ Components                 │     ✓       │     ✓       │    ✓    │
│ Authoring                  │     ✗       │     ✗       │    ✓    │
│ Client                     │     ✓       │     ✗       │    ✓    │
│ Server                     │     ✗       │     ✓       │    ✓    │
│ Mix                        │     ✓       │     ✓       │    ✓    │
│ Utils                      │     ✓       │     ✓       │    ✓    │
│ Common                     │     ✓       │     ✓       │    ✓    │
└────────────────────────────┴─────────────┴─────────────┴─────────┘
```

---

## Dependency Rules

### 1. Components at the Bottom

Components have no dependencies on gameplay assemblies:

```
Components ← Client, Server, Mix, Authoring
             (all reference Components)
```

### 2. Mix is Shared

Mix depends on Components and Utils, nothing else:

```csharp
// Mix can reference:
using Unity.MegacityMetro.Components;  // ✓
using Unity.MegacityMetro.Utils;       // ✓

// Mix cannot reference:
using Unity.MegacityMetro.Gameplay.Client;  // ✗
using Unity.MegacityMetro.Gameplay.Server;  // ✗
```

### 3. Client/Server Isolated

Client and Server never reference each other:

```csharp
// Client assembly
using Unity.MegacityMetro.Gameplay.Mix;   // ✓
using Unity.MegacityMetro.Gameplay.Server; // ✗ FORBIDDEN

// Server assembly
using Unity.MegacityMetro.Gameplay.Mix;   // ✓
using Unity.MegacityMetro.Gameplay.Client; // ✗ FORBIDDEN
```

### 4. Authoring References Runtime

Authoring can reference Components but not gameplay:

```csharp
// Authoring assembly
using Unity.MegacityMetro.Components;     // ✓
using Unity.MegacityMetro.Gameplay.Mix;   // ✗ Usually avoided
```

---

## Baking Assembly Exclusion

### Project Settings

In `Project Settings → Entities`:

```
Excluded Baking System Assemblies:
[+] Unity.MegacityMetro.Authoring
```

This prevents baking systems from running at runtime.

### BakingVersion Attribute

```csharp
[BakingVersion("megacity-metro", 2)]
public class MyBaker : Baker<MyAuthoring>
{
    // Version controls cache invalidation
}
```

---

## Common Patterns

### Shared Component Types

```csharp
// In Components assembly - shared by all
namespace Unity.MegacityMetro.Gameplay
{
    public struct VehicleHealth : IComponentData
    {
        [GhostField] public float Value;
    }
}
```

### Client-Only Systems

```csharp
// In Client assembly
namespace Unity.MegacityMetro.Gameplay
{
    [WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
    public partial struct ClientInGame : ISystem
    {
        // Only exists in client builds
    }
}
```

### Server-Only Systems

```csharp
// In Server assembly
namespace Unity.MegacityMetro.Gameplay
{
    [WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
    public partial struct ServerInGame : ISystem
    {
        // Only exists in server builds
    }
}
```

### Shared Predicted Systems

```csharp
// In Mix assembly
namespace Unity.MegacityMetro.Gameplay
{
    [UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
    public partial struct ShootingSystem : ISystem
    {
        // Exists in both client and server
        // Runs for prediction on client
        // Runs authoritatively on server
    }
}
```

---

## Namespace Organization

### Component Namespaces

```csharp
// Player components
namespace Unity.MegacityMetro.Gameplay
{
    public struct VehicleHealth : IComponentData { }
    public struct PlayerVehicleInput : IInputComponentData { }
}

// Traffic components  
namespace Unity.MegacityMetro.Gameplay
{
    public struct TrafficConfig : IComponentData { }
    public struct VehiclePathing : IComponentData { }
}
```

### Authoring Namespaces

```csharp
// Separate namespace for authoring
namespace Unity.MegacityMetro.Authoring
{
    public class PlayerVehicleControllerAuthoring : MonoBehaviour { }
    public class TrafficConfigAuthoring : MonoBehaviour { }
}
```

### Extension Namespaces

```csharp
// Netcode extensions
namespace Unity.NetCode.Extensions
{
    public struct PlayerName : IComponentData { }
    public partial struct ConnectionMonitorSystem : ISystem { }
}
```

---

## Benefits of This Structure

### 1. Build Size Optimization

```
Client Build:
├── Components (shared)
├── Client (input, UI, audio)
├── Mix (predicted gameplay)
└── Utils

Server Build:
├── Components (shared)
├── Server (authoritative logic)
├── Mix (predicted gameplay)
└── Utils

Neither build includes code it doesn't need!
```

### 2. Compilation Speed

Only changed assemblies need recompilation:

```
Change in Client/Audio/ → Only Client recompiles
Change in Components/   → All assemblies recompile
Change in Server/       → Only Server recompiles
```

### 3. Clear Boundaries

Impossible to accidentally:
- Put client code in server
- Reference server from client
- Ship authoring code in builds

### 4. Team Collaboration

```
Developer A: Works on Client (input, UI)
Developer B: Works on Server (spawning, damage)
Developer C: Works on Mix (movement, shooting)

Minimal merge conflicts because of assembly isolation
```

---

## Troubleshooting

### Missing Reference Errors

```
error CS0234: The type or namespace name 'VehicleHealth' 
does not exist in the namespace 'Unity.MegacityMetro.Gameplay'
```

**Solution**: Add missing assembly reference in .asmdef

### Circular Dependency

```
error: Assembly 'A' references assembly 'B' which references 'A'
```

**Solution**: Move shared code to a third assembly (like Mix)

### Symbol Not Found in Build

```
If code compiles in Editor but fails in build:
```

**Check**: `defineConstraints` and `includePlatforms` in .asmdef

---

## Summary

### Assembly Checklist

- [ ] Components at foundation (no gameplay dependencies)
- [ ] Authoring is Editor-only (`includePlatforms: ["Editor"]`)
- [ ] Client excluded from server (`defineConstraints: ["!UNITY_SERVER"]`)
- [ ] Server excluded from client (`defineConstraints: ["UNITY_SERVER"]`)
- [ ] Mix has no platform constraints
- [ ] No circular dependencies
- [ ] Baking assemblies excluded in Project Settings

### Key Files Reference

| File | Location |
|------|----------|
| Components | `Assets/Scripts/Components/*.asmdef` |
| Authoring | `Assets/Scripts/Authoring/*.asmdef` |
| Client | `Assets/Scripts/Gameplay/Client/*.asmdef` |
| Server | `Assets/Scripts/Gameplay/Server/*.asmdef` |
| Mix | `Assets/Scripts/Gameplay/Mix/*.asmdef` |

---

## Exercises

### Exercise 1: Add Feature
You need to add a new "Powerups" feature:
1. Where do components go?
2. Where do client systems go?
3. Where do server systems go?
4. What assembly references needed?

### Exercise 2: Find Dependencies
Trace the dependencies for `ShootingSystem`:
1. What assemblies does it need?
2. What assemblies reference it?

### Exercise 3: Create Assembly
Design an assembly for a replay system:
1. What should it contain?
2. Platform constraints?
3. Dependencies?

---

## What's Next

**Next Chapter**: [16 - Glossary](16_glossary.md)

Complete reference of terms and definitions used throughout this guide.
