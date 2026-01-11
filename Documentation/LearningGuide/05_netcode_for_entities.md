# Chapter 05: Netcode for Entities - Complete Guide

## Overview

This chapter provides comprehensive coverage of Unity's Netcode for Entities package, the foundation for multiplayer ECS games. We'll explore server-authoritative architecture, ghost synchronization, input handling, and the patterns that make Megacity Metro support 150+ concurrent players.

> [!IMPORTANT]
> Netcode for Entities is built specifically for ECS. It synchronizes *component data* between server and clients, not objects or transforms.

---

## Part 1: Server-Authoritative Architecture

### Why Server Authority?

In multiplayer games, someone must be the "source of truth" for game state:

```
┌─────────────────────────────────────────────────────────────────┐
│                  AUTHORITY MODELS                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PEER-TO-PEER (No central authority)                            │
│  ────────────────────────────────────                            │
│  Client A says: "I'm at position (10, 0, 5)"                    │
│  Client B says: "I'm at position (20, 0, 10)"                   │
│  Client A says: "I shot Client B!"                              │
│  Client B says: "No you didn't, I was behind cover!"           │
│                                                                  │
│  Problems: Cheating, desync, disputes                           │
│                                                                  │
│                                                                  │
│  SERVER-AUTHORITATIVE (Server is truth)                         │
│  ──────────────────────────────────────                          │
│  Client A sends: "I want to move forward"                       │
│  Server calculates: "Client A is now at (10, 0, 5)"             │
│  Server broadcasts: "Everyone, Client A is at (10, 0, 5)"       │
│                                                                  │
│  Benefits: Anti-cheat, consistency, single truth                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### How Netcode Implements This

```
┌─────────────────────────────────────────────────────────────────┐
│                NETCODE FOR ENTITIES FLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CLIENT                              SERVER                      │
│  ──────                              ──────                      │
│                                                                  │
│  1. Collect Input                                                │
│     [W key pressed]                                              │
│            │                                                     │
│            ▼                                                     │
│  2. Store in IInputComponentData                                 │
│     [Acceleration = 1.0]                                         │
│            │                                                     │
│            └──────────────────────► 3. Server receives input     │
│                                         [Acceleration = 1.0]     │
│                                                │                 │
│                                                ▼                 │
│                                     4. Server simulates          │
│                                        Position += velocity      │
│                                                │                 │
│            ◄───────────────────────────────────┘                │
│            │                                                     │
│  5. Client receives AUTHORITATIVE state                         │
│     [Position = (10, 0, 5)]                                      │
│                                                                  │
│  Meanwhile, client PREDICTED the same thing locally             │
│  If prediction matches → smooth gameplay                        │
│  If prediction differs → correction (smoothing)                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Ghosts - Network Replicated Entities

### What is a Ghost?

A **Ghost** is an entity whose component data is replicated from server to clients. The server owns the authoritative state; clients receive copies.

```csharp
// This prefab becomes a Ghost when:
// 1. It has GhostComponent (via authoring or GhostAuthoringComponent)
// 2. It's instantiated on the server
// 3. Server sends it to clients

Entity prefab = SystemAPI.GetSingleton<PlayerSpawner>().Player;
Entity ghost = EntityManager.Instantiate(prefab);  // Born on server, replicated to clients
```

### Ghost Prefab Setup

```csharp
// From: Assets/Scripts/Authoring/Player/PlayerVehicleControllerAuthoring.cs

public class PlayerVehicleControllerAuthoring : MonoBehaviour
{
    // Inspector-visible fields for gameplay tuning
    public float acceleration = 60f;
    public float maxSpeed = 100f;
    public float laserDamage = 25f;
    // ... more settings
}

public class PlayerVehicleControllerBaker : Baker<PlayerVehicleControllerAuthoring>
{
    public override void Bake(PlayerVehicleControllerAuthoring authoring)
    {
        // Get entity with TransformUsageFlags.Dynamic for moving objects
        var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
        
        // Add components that will be synchronized
        AddComponent(entity, new VehicleLaser
        {
            DamagePerSecond = authoring.laserDamage,
            Energy = 100f,
        });
        
        AddComponent(entity, new VehicleHealth
        {
            Value = 100f,
        });
        
        // Add input component for command synchronization
        AddComponent(entity, new PlayerVehicleInput());
        
        // Settings (not networked - same on all clients)
        AddComponent(entity, new PlayerVehicleSettings
        {
            Acceleration = authoring.acceleration,
            MaxSpeed = authoring.maxSpeed,
        });
    }
}
```

### Ghost Ownership

```csharp
/// <summary>
/// Links a ghost entity to its owning network connection.
/// </summary>
public struct GhostOwner : IComponentData
{
    /// <summary>Network connection ID that owns this ghost.</summary>
    public int NetworkId;
}

// Server sets this when spawning player's ghost
ecb.SetComponent(playerGhost, new GhostOwner 
{ 
    NetworkId = networkId.ValueRO.Value 
});

// Client can check if they own a ghost
bool isLocalPlayer = ghost.GhostOwner.NetworkId == localConnectionId;
```

---

## Part 3: GhostField - Component Synchronization

### What Gets Synchronized?

Only fields marked with `[GhostField]` are sent across the network:

```csharp
public struct VehicleHealth : IComponentData
{
    // ═══════════════════════════════════════════════════════════
    // SYNCHRONIZED FIELDS
    // ═══════════════════════════════════════════════════════════
    
    [GhostField(Quantization = 1000)]  // Synced with 3 decimal precision
    public float Value;
    
    [GhostField]  // Synced with default quantization
    public byte IsDead;
    
    [GhostField]  // Synced
    public float LookAtEnemyDegrees;
    
    
    // ═══════════════════════════════════════════════════════════
    // LOCAL-ONLY FIELDS (NOT SYNCHRONIZED)
    // ═══════════════════════════════════════════════════════════
    
    public float _deathTimer;      // Client-only visual timer
    public byte _DeathFXState;     // Client-only VFX state
}
```

### GhostField Parameters

```csharp
[GhostField(
    Quantization = 1000,             // Precision: 10 = 1 decimal, 1000 = 3 decimals
    Smoothing = SmoothingAction.Interpolate, // How to smooth changes
    MaxSmoothingDistance = 0,        // Distance to teleport instead of smooth
    SubType = GhostFieldSubType.None // Special handling for certain types
)]
public float Value;
```

### Quantization Explained

Quantization reduces bandwidth by limiting precision:

```
┌─────────────────────────────────────────────────────────────────┐
│                      QUANTIZATION                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Original value: 123.456789                                      │
│                                                                  │
│  Quantization = 1:                                               │
│    Stored as int: 123                                            │
│    Received as: 123.0                                            │
│    Precision: ±0.5                                               │
│    Bytes: 4 (int)                                                │
│                                                                  │
│  Quantization = 10:                                              │
│    Stored as int: 1235                                           │
│    Received as: 123.5                                            │
│    Precision: ±0.05                                              │
│    Bytes: 4 (int)                                                │
│                                                                  │
│  Quantization = 1000:                                            │
│    Stored as int: 123457                                         │
│    Received as: 123.457                                          │
│    Precision: ±0.0005                                            │
│    Bytes: 4 (int)                                                │
│                                                                  │
│  Higher quantization = more precision but same bytes             │
│  Very high values may overflow! Use appropriate range.           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Component-Level Ghost Settings

```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleMovementState.cs

[GhostComponent(
    PrefabType = GhostPrefabType.All,           // Include in all ghost types
    SendTypeOptimization = GhostSendType.All,   // Send to all clients
    OwnerSendType = SendToOwnerType.SendToOwner // Also send to owner (for prediction)
)]
public struct VehicleMovementState : IComponentData
{
    [GhostField] public float PitchRadians;
    [GhostField] public float YawRadians;
    [GhostField] public float RollRadians;
    
    public float2 LastLookVelocity;  // Not synced - local smoothing only
}
```

---

## Part 4: Input Synchronization

### IInputComponentData

For predicted gameplay, input must be synchronized reliably:

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/Input/PlayerVehicleInput.cs

/// <summary>
/// Player input data sent from client to server.
/// Also used locally for client-side prediction.
/// </summary>
public struct PlayerVehicleInput : IInputComponentData
{
    /// <summary>Mouse/stick movement for aiming.</summary>
    public float2 LookVelocity;
    
    /// <summary>Forward/backward movement (-1 to 1).</summary>
    public float Acceleration;
    
    /// <summary>Whether the fire button is pressed.</summary>
    public bool Shoot;
}
```

### Input Collection System

```csharp
// From: Assets/Scripts/Gameplay/Client/Player/PlayerVehicleInputSystem.cs

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation | 
                   WorldSystemFilterFlags.ThinClientSimulation)]
[UpdateInGroup(typeof(GhostInputSystemGroup))]
public partial class PlayerVehicleInputSystemBase : SystemBase
{
    protected override void OnUpdate()
    {
        // Only process if we have a local player
        if (!SystemAPI.TryGetSingleton<CommandTarget>(out var target))
            return;
        if (target.targetEntity == Entity.Null)
            return;
        
        // Get input buffer on the controlled entity
        var inputBuffer = SystemAPI.GetBuffer<InputBufferData<PlayerVehicleInput>>(
            target.targetEntity);
        
        // Collect input from hardware
        var input = new PlayerVehicleInput
        {
            LookVelocity = new float2(
                Input.GetAxis("Mouse X") * sensitivity,
                Input.GetAxis("Mouse Y") * sensitivity * (invertY ? -1 : 1)
            ),
            Acceleration = Input.GetAxis("Vertical"),
            Shoot = Input.GetButton("Fire1")
        };
        
        // Add to input buffer (sent to server, used for prediction)
        inputBuffer.AddCommandData(input);
    }
}
```

### Input Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                      INPUT FLOW                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CLIENT SIDE:                                                    │
│  ────────────                                                    │
│  1. Hardware input (keyboard, mouse, gamepad)                   │
│  2. PlayerVehicleInputSystem collects                           │
│  3. Stored in InputBufferData<PlayerVehicleInput>               │
│  4. Used locally for PREDICTION                                 │
│  5. Sent to server automatically                                │
│                                                                  │
│  SERVER SIDE:                                                    │
│  ────────────                                                    │
│  1. Receives InputBufferData from client                        │
│  2. Runs same simulation systems                                │
│  3. Produces AUTHORITATIVE state                                │
│  4. Sends state back as ghost updates                           │
│                                                                  │
│  TICK SYNCHRONIZATION:                                           │
│  ─────────────────────                                          │
│  Client and server simulate the SAME tick with the SAME input   │
│  This allows prediction to match authoritative state            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 5: Predicted vs Interpolated Ghosts

### Two Replication Modes

```
┌─────────────────────────────────────────────────────────────────┐
│              PREDICTED vs INTERPOLATED GHOSTS                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PREDICTED (Owner's Ghost)                                       │
│  ─────────────────────────                                       │
│  • Client simulates AHEAD of server                             │
│  • Uses local input immediately                                 │
│  • Feels responsive (no input lag)                              │
│  • May need correction when server disagrees                    │
│  • Used for: Local player, owned entities                       │
│                                                                  │
│  Timeline:                                                       │
│  Server Tick:  [100][101][102][103]                             │
│  Client Tick:  [100][101][102][103][104][105][106] ← Ahead!     │
│                                        ↑                         │
│                                  Client predicts here           │
│                                                                  │
│  ─────────────────────────────────────────────────────────────  │
│                                                                  │
│  INTERPOLATED (Other Players' Ghosts)                           │
│  ────────────────────────────────────                            │
│  • Client shows past server state                               │
│  • Smoothly interpolates between snapshots                      │
│  • Always smooth (no jitter)                                    │
│  • Slight delay (interpolation buffer)                          │
│  • Used for: Other players, non-owned entities                  │
│                                                                  │
│  Timeline:                                                       │
│  Server Tick:  [100][101][102][103][104]                        │
│  Client Shows:  [100][101]                 ← Behind             │
│                     ↑                                            │
│              Interpolating between snapshots                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### The Simulate Tag

Entities being predicted have the `Simulate` component:

```csharp
// Predicted systems use this filter
[WithAll(typeof(Simulate))]
public partial struct PredictedMovementJob : IJobEntity
{
    public void Execute(ref LocalTransform transform, in PlayerVehicleInput input)
    {
        // Only runs on entities being predicted/simulated
    }
}

// Or in query
foreach (var transform in 
    SystemAPI.Query<RefRW<LocalTransform>>()
        .WithAll<Simulate>())
{
    // Only predicted entities
}
```

### Handling Interpolated Entities

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

// This job handles interpolated (non-predicted) entities
[WithNone(typeof(Simulate))]  // Only interpolated
[WithAll(typeof(GhostInstance))]  // Must be a ghost
[BurstCompile]
internal partial struct InterpolatedVehicleRotationJob : IJobEntity
{
    [BurstCompile]
    private void Execute(
        ref LocalTransform transform,
        in VehicleMovementState vehicleMovementState)
    {
        // For interpolated entities, just apply the received rotation
        // (the rotation data was already interpolated by netcode)
        transform.Rotation = vehicleMovementState.GetTargetRotation();
    }
}
```

---

## Part 6: System Organization

### World System Filter

Netcode creates separate worlds for client and server:

```csharp
// ═══════════════════════════════════════════════════════════════
// CLIENT-ONLY SYSTEMS
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
public partial struct ClientInputSystem : ISystem
{
    // Only runs on client
    // Collects input, updates UI, plays audio
}


// ═══════════════════════════════════════════════════════════════
// SERVER-ONLY SYSTEMS
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerSpawnSystem : ISystem
{
    // Only runs on server
    // Spawns players, applies authoritative damage
}


// ═══════════════════════════════════════════════════════════════
// SHARED PREDICTED SYSTEMS
// ═══════════════════════════════════════════════════════════════

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct MovementSystem : ISystem
{
    // Runs on BOTH client and server
    // Client: for prediction
    // Server: for authoritative state
}
```

### Prediction System Group

```csharp
// Systems in PredictedSimulationSystemGroup run:
// - On server: Once per tick (authoritative)
// - On client: Potentially MULTIPLE times per frame (rollback/resimulate)

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct ShootingSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // This might run 2-10 times per frame on client during rollback!
        // Use only deterministic logic
        // Don't spawn VFX here (would duplicate)
    }
}
```

### Client/Server In-Game Systems

```csharp
// From: Assets/Scripts/Gameplay/Client/Netcode/ClientInGame.cs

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
        
        // Register custom smoothing for predictions
        var smoothingRW = SystemAPI.GetSingletonRW<GhostPredictionSmoothing>();
        smoothingRW.ValueRW.RegisterSmoothingAction<LocalTransform>(
            EntityManager.GetComponentTypeHandle<LocalTransform>(true),
            MegacityMetroSmoothingAction.Action);
        
        // Mark connections as "in game"
        foreach (var (netId, entity) in 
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

## Part 7: Spawning Network Entities

### Server-Side Spawning

Only the server spawns ghosts. Clients receive them automatically:

```csharp
// From: Assets/Scripts/Gameplay/Server/Netcode/ServerInGame.cs

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerInGame : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        var prefab = SystemAPI.GetSingleton<PlayerSpawner>().Player;
        var spawnPoints = SystemAPI.GetSingletonBuffer<SpawnPointElement>();
        
        var ecb = SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);
        
        // For each new connection without a player
        foreach (var (netId, entity) in 
            SystemAPI.Query<RefRO<NetworkId>>()
                .WithNone<NetworkStreamInGame>()
                .WithEntityAccess())
        {
            // 1. Choose spawn position
            float3 spawnPos = SelectSpawnPoint(spawnPoints, random);
            
            // 2. Instantiate player ghost
            Entity player = ecb.Instantiate(prefab);
            
            // 3. Set initial position
            ecb.SetComponent(player, new LocalTransform
            {
                Position = spawnPos,
                Rotation = quaternion.identity,
                Scale = 1f
            });
            
            // 4. Link ghost to connection (for ownership)
            ecb.SetComponent(player, new GhostOwner 
            { 
                NetworkId = netId.ValueRO.Value 
            });
            
            // 5. Mark connection as in-game
            ecb.AddComponent<NetworkStreamInGame>(entity);
            
            // 6. Set this as the command target
            ecb.SetComponent(entity, new CommandTarget 
            { 
                targetEntity = player 
            });
        }
    }
}
```

### CommandTarget

Links a network connection to the entity it controls:

```csharp
public struct CommandTarget : IComponentData
{
    /// <summary>The ghost entity controlled by this connection.</summary>
    public Entity targetEntity;
}

// Client reads this to know which entity is "theirs"
var commandTarget = SystemAPI.GetSingleton<CommandTarget>();
Entity localPlayer = commandTarget.targetEntity;
```

---

## Part 8: Network Time and Ticks

### Understanding Ticks

Netcode uses a fixed-tick simulation:

```csharp
// Get current network time
var netTime = SystemAPI.GetSingleton<NetworkTime>();

// Server tick (authoritative)
NetworkTick serverTick = netTime.ServerTick;

// Prediction tick (where client is simulating)
NetworkTick predictingTick = netTime.PredictingTick;

// Interpolation tick (for interpolated entities)
NetworkTick interpolationTick = netTime.InterpolationTick;
```

### Tick Rate

Default: 60 ticks/second (not tied to frame rate)

```
Frame Rate: 144 FPS, Tick Rate: 60
─────────────────────────────────────────────────────────────────

Frame 1 (0.0ms):   Tick 100, Tick 101
Frame 2 (6.9ms):   Tick 101, Tick 102  
Frame 3 (13.8ms):  Tick 102
Frame 4 (20.7ms):  Tick 103, Tick 104
...

Multiple ticks may run per frame, or frames may pass without ticks
Simulation is consistent regardless of frame rate
```

---

## Part 9: Ghost Importance and Relevancy

### Importance Scaling

For large player counts, not all ghosts need updates equally:

```csharp
// From: Assets/Scripts/Gameplay/Server/Netcode/ServerInGame.cs

public void OnUpdate(ref SystemState state)
{
    // Configure ghost importance based on distance
    var ghostImportance = SystemAPI.GetSingletonRW<GhostImportance>();
    var importanceData = ghostImportance.ValueRW;
    
    // Function to scale importance by distance
    importanceData.GhostConnectionComponentType = 
        ComponentType.ReadOnly<GhostConnectionPosition>();
    importanceData.ScaleImportanceFunction = 
        GhostRelevancyFunctions.ScaleImportanceByDistance;
    
    ghostImportance.ValueRW = importanceData;
}

// Update each connection's position for relevancy
[BurstCompile]
partial struct UpdateConnectionPositionJob : IJobEntity
{
    public void Execute(
        in CommandTarget commandTarget,
        ref GhostConnectionPosition position)
    {
        if (commandTarget.targetEntity != Entity.Null)
        {
            // Update connection's "view position" 
            position.Position = PlayerPositionLookup[commandTarget.targetEntity].Position;
        }
    }
}
```

---

## Part 10: Common Patterns

### Pattern 1: Server-Only Logic

```csharp
// Damage should only be applied authoritatively on server
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct DamageSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
        {
            // Server-only authoritative damage
            if (health.ValueRO.Value <= 0 && health.ValueRO.IsDead == 0)
            {
                health.ValueRW.IsDead = 1;
            }
        }
    }
}
```

### Pattern 2: Predicted Logic

```csharp
// Movement runs on both client and server
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct MovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Runs on both client (prediction) and server (authoritative)
        foreach (var (input, transform) in 
            SystemAPI.Query<RefRO<PlayerVehicleInput>, RefRW<LocalTransform>>()
                .WithAll<Simulate>())
        {
            // Deterministic movement calculation
        }
    }
}
```

### Pattern 3: Client-Only Visuals

```csharp
// VFX only on client (don't duplicate during prediction rollback)
[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial struct VFXSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Only runs once per frame on client
        // Safe to spawn VFX here
    }
}
```

---

## Summary

### Netcode Quick Reference

| Concept | Purpose |
|---------|---------|
| **Ghost** | Network-replicated entity |
| **GhostField** | Marks field for replication |
| **GhostOwner** | Links ghost to owning connection |
| **CommandTarget** | Links connection to controlled entity |
| **IInputComponentData** | Synchronized input |
| **Simulate** | Tag for predicted entities |
| **PredictedSimulationSystemGroup** | Systems for prediction |

### World Filter Reference

| Filter | Runs On | Use For |
|--------|---------|---------|
| `ClientSimulation` | Client only | Input, UI, audio |
| `ServerSimulation` | Server only | Spawning, authoritative logic |
| `PredictedSimulationSystemGroup` | Both (for prediction) | Movement, shooting |

### Checklist for Netcode Components

- [ ] Add `[GhostField]` to synced fields
- [ ] Use `byte` instead of `bool` for ghost fields
- [ ] Set appropriate `Quantization`
- [ ] Separate synced and local-only fields
- [ ] Use `Simulate` filter for predicted logic

---

## Exercises

### Exercise 1: Which System Runs Where?

For each system, identify where it should run:

1. Player input collection
2. Position synchronization
3. Kill scoring
4. Laser VFX spawning
5. Shooting prediction

<details>
<summary>Solution</summary>

1. **Client only** - `[WorldSystemFilter(ClientSimulation)]`
2. **Both** - `[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]`
3. **Server only** - `[WorldSystemFilter(ServerSimulation)]`
4. **Client only** - `[WorldSystemFilter(ClientSimulation)]`
5. **Both** - `[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]`
</details>

### Exercise 2: Design Synced Component

Design a component for tracking player ammo with appropriate ghost fields:

<details>
<summary>Solution</summary>

```csharp
public struct PlayerAmmo : IComponentData
{
    // Synced: Everyone needs to know ammo count
    [GhostField(Quantization = 1)]  // Whole numbers only
    public int CurrentAmmo;
    
    [GhostField(Quantization = 1)]
    public int MaxAmmo;
    
    // Not synced: Server doesn't care about reload UI
    public float ReloadTimer;  // Client UI only
}
```
</details>

---

## What's Next

**Next Chapter**: [06 - Client/Server Architecture](06_client_server_architecture.md)

We'll explore how to organize code for client/server separation.
