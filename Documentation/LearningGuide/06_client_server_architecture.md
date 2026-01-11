# Chapter 06: Client/Server Architecture - Complete Guide

## Overview

This chapter provides comprehensive coverage of the client/server world separation in Netcode for Entities. We'll explore how to organize code, when to use each world, and how to structure assemblies for clean separation.

> [!IMPORTANT]
> In Netcode for Entities, client and server run as separate ECS worlds. Understanding this separation is essential for multiplayer game development.

---

## Part 1: World Architecture

### Two Worlds, One Application

```
┌─────────────────────────────────────────────────────────────────┐
│                    NETCODE WORLD ARCHITECTURE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    UNITY APPLICATION                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                                                           │  │
│  │  ┌─────────────────────┐   ┌─────────────────────┐       │  │
│  │  │    CLIENT WORLD     │   │    SERVER WORLD     │       │  │
│  │  ├─────────────────────┤   ├─────────────────────┤       │  │
│  │  │ • Input collection  │   │ • Authoritative sim │       │  │
│  │  │ • Prediction        │   │ • Spawning          │       │  │
│  │  │ • Rendering         │   │ • Damage/scoring    │       │  │
│  │  │ • Audio/VFX         │   │ • Connection mgmt   │       │  │
│  │  │ • UI                │   │                     │       │  │
│  │  └─────────────────────┘   └─────────────────────┘       │  │
│  │           │                         │                     │  │
│  │           └──────────┬──────────────┘                    │  │
│  │                      │                                    │  │
│  │               NETWORK LAYER                               │  │
│  │          (Ghosts, RPCs, Inputs)                          │  │
│  │                                                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  DEDICATED SERVER: Only Server World exists                     │
│  CLIENT: Both worlds exist (host) or only Client World          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### World Creation

```csharp
// From: Assets/Scripts/Gameplay/Mix/Multiplayer/Netcode/NetcodeBootstrap.cs

public class NetCodeBootstrap : ClientServerBootstrap
{
    public override bool Initialize(string defaultWorldName)
    {
        // In builds: Create appropriate worlds based on mode
        #if UNITY_SERVER
            // Dedicated server: only server world
            CreateServerWorld(defaultWorldName);
        #else
            // Client or host: create based on connection mode
            if (IsHosting)
            {
                CreateServerWorld(defaultWorldName);
                CreateClientWorld(defaultWorldName);
            }
            else
            {
                CreateClientWorld(defaultWorldName);
            }
        #endif
        
        return true;
    }
}
```

---

## Part 2: WorldSystemFilter

### Controlling Where Systems Run

The `WorldSystemFilter` attribute determines which world(s) a system runs in:

```csharp
// ═══════════════════════════════════════════════════════════════
// CLIENT-ONLY SYSTEMS
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
public partial struct ClientInputSystem : ISystem
{
    // Only exists in client world
    // Use for: Input collection, UI, audio, VFX
}


// ═══════════════════════════════════════════════════════════════
// SERVER-ONLY SYSTEMS
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerSpawnSystem : ISystem
{
    // Only exists in server world
    // Use for: Spawning, authoritative game logic
}


// ═══════════════════════════════════════════════════════════════
// THIN CLIENT (for testing)
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ThinClientSimulation)]
public partial struct ThinClientSystem : ISystem
{
    // Only in thin client (lightweight test clients)
}


// ═══════════════════════════════════════════════════════════════
// MULTIPLE WORLDS
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation | 
                   WorldSystemFilterFlags.ThinClientSimulation)]
public partial class ClientAndThinSystem : SystemBase
{
    // Runs on both client and thin client
}
```

### Predicted Systems (Both Worlds)

For prediction to work, the same logic must run on both client and server:

```csharp
// This system runs in BOTH client and server worlds
// It's part of the prediction simulation
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct MovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Identical logic on client (prediction) and server (authoritative)
        state.Dependency = new MoveJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime
        }.ScheduleParallel(state.Dependency);
    }
}
```

---

## Part 3: Assembly Organization

### Megacity Metro Assembly Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    ASSEMBLY STRUCTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Megacity.Gameplay.Client                                        │
│  ├── Reference: Megacity.Gameplay (Mix)                         │
│  ├── Systems that only run on client                            │
│  └── Platform: Both (but filtered by WorldSystemFilter)         │
│                                                                  │
│  Megacity.Gameplay.Server                                        │
│  ├── Reference: Megacity.Gameplay (Mix)                         │
│  ├── Systems that only run on server                            │
│  └── Platform: Both (but filtered by WorldSystemFilter)         │
│                                                                  │
│  Megacity.Gameplay (Mix)                                         │
│  ├── Reference: Unity.Entities, Unity.NetCode                   │
│  ├── Shared components and predicted systems                    │
│  └── Platform: Both                                             │
│                                                                  │
│  Megacity.Authoring                                              │
│  ├── Reference: Megacity.Gameplay (Mix)                         │
│  ├── Baker classes (editor-only runtime)                        │
│  └── Platform: Editor only (excluded from builds)               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### File Organization

```
Assets/Scripts/
├── Gameplay/
│   ├── Client/                    # Client-only systems
│   │   ├── Audio/
│   │   ├── Camera/
│   │   ├── Player/
│   │   │   └── PlayerVehicleInputSystem.cs
│   │   ├── Netcode/
│   │   │   └── ClientInGame.cs
│   │   └── UI/
│   │
│   ├── Server/                    # Server-only systems
│   │   ├── Netcode/
│   │   │   └── ServerInGame.cs
│   │   └── Shooting/
│   │       └── ShootingServerSystem.cs
│   │
│   └── Mix/                       # Shared/predicted systems
│       ├── Player/
│       │   ├── PlayerMovementSystem.cs
│       │   └── Jobs/
│       │       └── PlayerVehicleJobs.cs
│       ├── Shooting/
│       │   ├── ShootingSystem.cs
│       │   └── Jobs/
│       │       └── LaserJob.cs
│       └── Multiplayer/
│           └── Netcode/
│               └── NetcodeBootstrap.cs
│
├── Components/                    # Shared data definitions
│   └── Gameplay/
│       ├── Player/
│       ├── Vehicle/
│       └── Traffic/
│
└── Authoring/                     # Baker classes
    ├── Player/
    └── Traffic/
```

---

## Part 4: Client Architecture

### Client Responsibilities

```
┌─────────────────────────────────────────────────────────────────┐
│                    CLIENT WORLD FLOW                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  INPUT PHASE                                                     │
│  ───────────                                                     │
│  1. Collect keyboard/mouse/gamepad input                        │
│  2. Store in IInputComponentData                                │
│  3. Send to server via netcode                                  │
│                                                                  │
│  PREDICTION PHASE                                                │
│  ────────────────                                                │
│  4. Run prediction systems with local input                     │
│  5. Update local entity state (predicted)                       │
│  6. May rollback and resimulate on misprediction                │
│                                                                  │
│  PRESENTATION PHASE                                              │
│  ─────────────────                                               │
│  7. Apply visual smoothing                                       │
│  8. Update camera                                               │
│  9. Play audio                                                  │
│  10. Spawn VFX                                                  │
│  11. Update UI                                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Client System Example

```csharp
// From: Assets/Scripts/Gameplay/Client/Netcode/ClientInGame.cs

/// <summary>
/// Client-side initialization and per-frame setup.
/// </summary>
[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation | 
                   WorldSystemFilterFlags.ThinClientSimulation)]
public partial struct ClientInGame : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        // Wait for connection before doing anything
        state.RequireForUpdate<NetworkId>();
    }

    public void OnUpdate(ref SystemState state)
    {
        var ecb = SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);

        // Register custom smoothing for prediction corrections
        var smoothingRW = SystemAPI.GetSingletonRW<GhostPredictionSmoothing>();
        smoothingRW.ValueRW.RegisterSmoothingAction<LocalTransform>(
            EntityManager.GetComponentTypeHandle<LocalTransform>(true),
            MegacityMetroSmoothingAction.Action);

        // Mark new connections as "in game"
        foreach (var (networkId, entity) in
            SystemAPI.Query<RefRO<NetworkId>>()
                .WithNone<NetworkStreamInGame>()
                .WithEntityAccess())
        {
            ecb.AddComponent<NetworkStreamInGame>(entity);
        }
    }
}
```

---

## Part 5: Server Architecture

### Server Responsibilities

```
┌─────────────────────────────────────────────────────────────────┐
│                    SERVER WORLD FLOW                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CONNECTION PHASE                                                │
│  ────────────────                                                │
│  1. Accept new connections                                       │
│  2. Spawn player entities for connections                       │
│  3. Set up ghost ownership                                      │
│                                                                  │
│  SIMULATION PHASE                                                │
│  ────────────────                                                │
│  4. Receive client inputs                                       │
│  5. Run authoritative simulation                                │
│  6. Apply damage, update scores                                 │
│  7. Handle respawning                                           │
│                                                                  │
│  REPLICATION PHASE                                               │
│  ─────────────────                                               │
│  8. Send ghost updates to clients                               │
│  9. Handle relevancy/importance                                 │
│  10. Manage bandwidth                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Server System Example

```csharp
// From: Assets/Scripts/Gameplay/Server/Netcode/ServerInGame.cs

/// <summary>
/// Server-side player spawning and management.
/// </summary>
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerInGame : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<PlayerSpawner>();
        state.RequireForUpdate<SpawnPointElement>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var prefab = SystemAPI.GetSingleton<PlayerSpawner>().Player;
        var spawnPoints = SystemAPI.GetSingletonBuffer<SpawnPointElement>();
        var random = new Unity.Mathematics.Random((uint)SystemAPI.Time.ElapsedTime);

        var ecb = SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);

        // Spawn player for each new connection
        foreach (var (networkId, entity) in
            SystemAPI.Query<RefRO<NetworkId>>()
                .WithNone<NetworkStreamInGame>()
                .WithEntityAccess())
        {
            // Choose spawn position
            int spawnIndex = random.NextInt(0, spawnPoints.Length);
            float3 spawnPos = spawnPoints[spawnIndex].Value;

            // Instantiate player ghost
            Entity player = ecb.Instantiate(prefab);

            // Set position
            ecb.SetComponent(player, LocalTransform.FromPosition(spawnPos));

            // Link to connection (for ownership)
            ecb.SetComponent(player, new GhostOwner 
            { 
                NetworkId = networkId.ValueRO.Value 
            });

            // Mark connection as in-game
            ecb.AddComponent<NetworkStreamInGame>(entity);

            // Set as command target
            ecb.SetComponent(entity, new CommandTarget { targetEntity = player });
        }
    }
}
```

---

## Part 6: Shared Code (Mix)

### What Goes in Mix?

```
┌─────────────────────────────────────────────────────────────────┐
│                    MIX ASSEMBLY CONTENT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  COMPONENTS (Always shared)                                      │
│  ──────────                                                      │
│  • VehicleHealth, VehicleLaser, VehicleMovementState            │
│  • PlayerVehicleInput, PlayerVehicleSettings                    │
│  • All IComponentData definitions                               │
│                                                                  │
│  PREDICTED SYSTEMS                                               │
│  ────────────────                                                │
│  • MovementSystem (same on client and server)                   │
│  • ShootingSystem (same on client and server)                   │
│  • Any system in PredictedSimulationSystemGroup                 │
│                                                                  │
│  SHARED UTILITIES                                                │
│  ────────────────                                                │
│  • Math helpers                                                 │
│  • Constants                                                    │
│  • Extension methods                                            │
│                                                                  │
│  BAKERS (Shared authoring logic)                                 │
│  ──────                                                          │
│  • All Baker classes                                            │
│  • Blob asset creation                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Example: Shared Predicted System

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/ShootingSystem.cs

/// <summary>
/// Laser targeting and energy management.
/// Runs identically on client (prediction) and server (authoritative).
/// </summary>
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
[BurstCompile]
public partial struct ShootingSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<NetworkTime>();
        state.RequireForUpdate<PhysicsWorldHistorySingleton>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var netTime = SystemAPI.GetSingleton<NetworkTime>();
        
        state.Dependency = new LaserJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime,
            PredictingTick = netTime.ServerTick,
            CollisionHistory = SystemAPI.GetSingleton<PhysicsWorldHistorySingleton>(),
            PhysicsWorld = SystemAPI.GetSingleton<PhysicsWorldSingleton>().PhysicsWorld,
            HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true),
        }.ScheduleParallel(state.Dependency);
    }
}
```

---

## Part 7: Common Patterns

### Pattern 1: Client Visual, Server Logic

```csharp
// ═══════════════════════════════════════════════════════════════
// SERVER: Authoritative death logic
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerDeathSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
        {
            if (health.ValueRO.Value <= 0 && health.ValueRO.IsDead == 0)
            {
                health.ValueRW.IsDead = 1;  // Authoritative death
            }
        }
    }
}

// ═══════════════════════════════════════════════════════════════
// CLIENT: Death VFX
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial struct ClientDeathVFXSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // React to synchronizeddeath state
        foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
        {
            if (health.ValueRO.IsDead == 1 && health.ValueRO._DeathFXState == 0)
            {
                SpawnDeathExplosion();
                health.ValueRW._DeathFXState = 1;  // Local state (not synced)
            }
        }
    }
}
```

### Pattern 2: Server-Only Scoring

```csharp
// Score changes only on server
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ScoreSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var scorerAspect in SystemAPI.Query<PlayerScoreAspect>())
        {
            // Server updates score
            // Automatically synced to clients via GhostField
        }
    }
}
```

---

## Summary

### World Filter Quick Reference

| Filter | Use For |
|--------|---------|
| `ClientSimulation` | Input, UI, audio, VFX |
| `ServerSimulation` | Spawning, authoritative logic |
| `ThinClientSimulation` | Lightweight test clients |
| `PredictedSimulationSystemGroup` | Movement, shooting (both) |

### Assembly Organization

| Assembly | Contains | Platform |
|----------|----------|----------|
| Mix | Components, predicted systems | Both |
| Client | Client-only systems | Client only |
| Server | Server-only systems | Server only |
| Authoring | Bakers | Editor |

### Checklist

- [ ] Components in Mix assembly
- [ ] Predicted systems in Mix with appropriate group
- [ ] Client visuals filtered to ClientSimulation
- [ ] Server logic filtered to ServerSimulation
- [ ] No client-only code in server builds

---

## What's Next

**Next Chapter**: [07 - Prediction and Interpolation](07_prediction_and_interpolation.md)

We'll explore how prediction and interpolation create responsive gameplay.
