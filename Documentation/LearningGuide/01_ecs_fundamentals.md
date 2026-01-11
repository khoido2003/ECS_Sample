# Chapter 01: ECS Fundamentals - Complete Guide

## Overview

This chapter provides a comprehensive introduction to Entity Component System (ECS) architecture, covering not just what ECS is, but deeply exploring **why** it exists, **how** it works internally, and **when** to use different patterns. By the end, you'll have a solid theoretical foundation and practical understanding.

> [!NOTE]
> This chapter focuses on concepts. Later chapters show how Megacity Metro implements these concepts in production code.

---

## Part 1: The Problem ECS Solves

### The Traditional Approach: Object-Oriented Programming

In traditional Unity development with `MonoBehaviour`, you create objects that combine **data and behavior**:

```csharp
// Traditional Unity approach
public class Enemy : MonoBehaviour
{
    // Data
    public float health = 100f;
    public float speed = 5f;
    public float damage = 10f;
    
    // Behavior
    void Update()
    {
        Move();
        Attack();
        CheckDeath();
    }
    
    void Move() { /* movement logic */ }
    void Attack() { /* attack logic */ }
    void CheckDeath() { /* death logic */ }
}
```

**This works well for:**
- Small-to-medium projects
- Rapidly prototyping
- Simple game logic
- When performance isn't critical

**But problems emerge at scale:**

```
Problem 1: MEMORY LAYOUT
─────────────────────────────────────────────────────────────────
Traditional: Objects scattered in memory

Memory:  [Enemy1][Tree][Enemy2][Rock][Player][Enemy3][Bullet][Enemy4]
              ↑
              Reading enemies jumps around memory (cache misses)

ECS: Same component types stored together

Memory:  [Enemy1Health][Enemy2Health][Enemy3Health][Enemy4Health]
              ↑
              Sequential reads (cache friendly)
─────────────────────────────────────────────────────────────────

Problem 2: THE DIAMOND PROBLEM
─────────────────────────────────────────────────────────────────
What if you need a FlyingEnemy that's also a SwimmingEnemy?

class FlyingEnemy : Enemy { void Fly(); }
class SwimmingEnemy : Enemy { void Swim(); }
class FlyingSwimmingEnemy : ??? { /* Can't inherit from both! */ }

OOP Solution: Interfaces, composition (gets complex)
ECS Solution: Just add both Flying and Swimming components
─────────────────────────────────────────────────────────────────

Problem 3: UPDATING SCATTERED OBJECTS
─────────────────────────────────────────────────────────────────
1000 enemies, each with their own Update():

Frame update:
  Enemy1.Update() → Cache miss, load Enemy1
  Enemy2.Update() → Cache miss, load Enemy2
  ... (1000 cache misses)

ECS:
  foreach (enemy health): → Load contiguous block
    process              → CPU prefetch works!
─────────────────────────────────────────────────────────────────
```

### The ECS Solution

ECS separates concerns into three distinct parts:

```
┌─────────────────────────────────────────────────────────────────┐
│                    ENTITY COMPONENT SYSTEM                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ENTITY          COMPONENT           SYSTEM                    │
│   ──────          ─────────           ──────                    │
│   "Who"           "What"              "How"                     │
│                                                                  │
│   Identity        Data                Behavior                  │
│   (just an ID)    (pure struct)       (processes data)          │
│                                                                  │
│   Entity 1        Health: 100         HealthSystem:             │
│   Entity 2        Speed: 5            - finds all with Health   │
│   Entity 3        Damage: 10          - processes each          │
│                                                                  │
│   No data!        No behavior!        No data!                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: Entities

### What is an Entity?

An **Entity** is just a unique identifier—nothing more. Think of it as a row number in a spreadsheet or a primary key in a database.

```csharp
// Internally, an Entity is essentially:
public struct Entity
{
    public int Index;    // Which slot
    public int Version;  // Generation (to detect stale references)
}
```

### Creating Entities

**At Edit Time (Baking):**
Most entities are created during the baking process from GameObjects:

```csharp
// In a Baker class
Entity vehicleEntity = GetEntity(authoring.gameObject, TransformUsageFlags.Dynamic);
```

**At Runtime:**
```csharp
// Single entity
Entity entity = EntityManager.CreateEntity();

// With components
Entity entity = EntityManager.CreateEntity(typeof(VehicleHealth), typeof(LocalTransform));

// From prefab (common for spawning)
Entity prefab = SystemAPI.GetSingleton<PlayerSpawner>().Player;
Entity spawned = EntityManager.Instantiate(prefab);

// Using EntityCommandBuffer (deferred, safer)
var ecb = new EntityCommandBuffer(Allocator.Temp);
Entity entity = ecb.CreateEntity();
ecb.AddComponent(entity, new VehicleHealth { Value = 100 });
ecb.Playback(EntityManager);
ecb.Dispose();
```

### Entity Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                       ENTITY LIFECYCLE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CREATION                                                        │
│  ├── Baking (subscene conversion)                               │
│  ├── EntityManager.CreateEntity()                               │
│  ├── EntityManager.Instantiate(prefab)                          │
│  └── EntityCommandBuffer.CreateEntity()                         │
│                                                                  │
│  MODIFICATION                                                    │
│  ├── Add/Remove components → Changes archetype                 │
│  ├── Set component values → No archetype change                │
│  └── Enable/Disable components → Filtered from queries         │
│                                                                  │
│  DESTRUCTION                                                     │
│  ├── EntityManager.DestroyEntity()                              │
│  └── EntityCommandBuffer.DestroyEntity()                        │
│                                                                  │
│  After destruction:                                              │
│  └── Entity.Index recycled, Entity.Version incremented         │
│      (stale references detected)                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Entities Have No Meaning Without Components

```csharp
// This entity is useless - it has no data!
Entity empty = EntityManager.CreateEntity();

// This entity represents a player:
Entity player = EntityManager.CreateEntity();
EntityManager.AddComponent(player, new VehicleHealth { Value = 100 });
EntityManager.AddComponent(player, new PlayerScore { Kills = 0 });
EntityManager.AddComponent(player, new LocalTransform { Position = float3.zero });

// The COMPONENTS define what the entity IS
```

---

## Part 3: Components

### What is a Component?

A **Component** is pure data—a struct with fields, no methods (or only computed properties). It implements one of several interfaces:

```csharp
// Standard component - most common
public struct VehicleHealth : IComponentData
{
    public float Value;
    public byte IsDead;
}

// Buffer element - for variable-length per-entity data
public struct SpawnPointElement : IBufferElementData
{
    public float3 Value;
}

// Shared component - same value groups entities in same chunk
public struct SharedRenderMesh : ISharedComponentData
{
    public Mesh Mesh;
    public Material Material;
}

// Tag component - no data, just for filtering
public struct TrafficEnabled : IComponentData { }  // Empty!

// Cleanup component - survives entity destruction momentarily
public struct CleanupData : ICleanupComponentData
{
    public Entity RelatedEntity;
}

// Enableable component - can be disabled without removal
public struct OptionalFeature : IComponentData, IEnableableComponent
{
    public float Value;
}
```

### Component Size and Memory

Components live in **chunks** (16KB blocks). Smaller components = more entities per chunk = better performance.

```
┌─────────────────────────────────────────────────────────────────┐
│                         CHUNK (16KB)                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Chunk stores entities with SAME archetype:                     │
│  [LocalTransform, VehicleHealth, VehicleLaser]                  │
│                                                                  │
│  Layout (simplified):                                            │
│  ┌─────────────────────────────────────────────────┐           │
│  │ Entity IDs:    [E1] [E2] [E3] [E4] [E5] ...    │           │
│  ├─────────────────────────────────────────────────┤           │
│  │ LocalTransform: [T1] [T2] [T3] [T4] [T5] ...   │ (28 bytes) │
│  ├─────────────────────────────────────────────────┤           │
│  │ VehicleHealth:  [H1] [H2] [H3] [H4] [H5] ...   │ (12 bytes) │
│  ├─────────────────────────────────────────────────┤           │
│  │ VehicleLaser:   [L1] [L2] [L3] [L4] [L5] ...   │ (64 bytes) │
│  └─────────────────────────────────────────────────┘           │
│                                                                  │
│  Entities per chunk ≈ 16KB / (28 + 12 + 64) = ~154 entities    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Archetypes

An **Archetype** is a unique combination of component types. Entities with the same archetype are stored together.

```csharp
// These entities have DIFFERENT archetypes:
Entity playerEntity;   // [LocalTransform, VehicleHealth, VehicleLaser, PlayerScore]
Entity trafficEntity;  // [LocalTransform, VehiclePathing, TrafficConfig]
Entity spawnerEntity;  // [PlayerSpawner, SpawnPointElement buffer]

// They're stored in different chunks for optimal memory access
```

**Archetype Changes:**
```csharp
// Adding/removing components CHANGES the archetype
EntityManager.AddComponent<Shield>(entity);
// Entity is MOVED to a new chunk with the new archetype!

// This is why structural changes are expensive
// Use EntityCommandBuffer to batch them
```

### Component Guidelines

| Guideline | Reason |
|-----------|--------|
| Keep components small | More entities per chunk |
| Single responsibility | One component = one concept |
| Prefer value types | Managed types can't use Burst |
| Use `byte` for bools | `bool` isn't blittable for networking |
| Include units in names | `SpeedMetersPerSecond` not `Speed` |

---

## Part 4: Systems

### What is a System?

A **System** is code that processes entities with specific components. It contains behavior but no persistent data.

```csharp
// Modern ISystem (struct, Burst-compatible)
public partial struct HealthSystem : ISystem
{
    public void OnCreate(ref SystemState state) 
    { 
        // Called once when system is created
    }
    
    public void OnUpdate(ref SystemState state) 
    { 
        // Called every frame (if requirements met)
    }
    
    public void OnDestroy(ref SystemState state) 
    { 
        // Called when system is destroyed
    }
}

// Legacy SystemBase (class, more features)
public partial class LegacySystem : SystemBase
{
    protected override void OnUpdate()
    {
        // ...
    }
}
```

### System Update Order

Systems run in a deterministic order controlled by **System Groups** and attributes:

```csharp
// System groups define update order
[UpdateInGroup(typeof(InitializationSystemGroup))]  // Runs early
public partial struct EarlySystem : ISystem { }

[UpdateInGroup(typeof(SimulationSystemGroup))]      // Main update (default)
public partial struct MainSystem : ISystem { }

[UpdateInGroup(typeof(PresentationSystemGroup))]    // Runs late
public partial struct LateSystem : ISystem { }

// Explicit ordering within a group
[UpdateBefore(typeof(OtherSystem))]
public partial struct FirstSystem : ISystem { }

[UpdateAfter(typeof(OtherSystem))]
public partial struct LastSystem : ISystem { }
```

**Built-in System Groups:**
```
BeginInitializationEntityCommandBufferSystem
├── InitializationSystemGroup
EndInitializationEntityCommandBufferSystem

BeginSimulationEntityCommandBufferSystem
├── SimulationSystemGroup
│   ├── TransformSystemGroup
│   ├── ... (user systems)
│   └── LateSimulationSystemGroup
EndSimulationEntityCommandBufferSystem

BeginPresentationEntityCommandBufferSystem
├── PresentationSystemGroup
EndPresentationEntityCommandBufferSystem
```

### Querying Entities

Systems find entities using **queries**:

```csharp
public void OnUpdate(ref SystemState state)
{
    // Method 1: SystemAPI.Query (preferred for iteration)
    foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
    {
        health.ValueRW.Value -= 1f;
    }
    
    // Method 2: With multiple components
    foreach (var (health, laser, entity) in 
        SystemAPI.Query<RefRW<VehicleHealth>, RefRO<VehicleLaser>>()
            .WithEntityAccess())
    {
        // Access both components and the entity
    }
    
    // Method 3: With filters
    foreach (var health in 
        SystemAPI.Query<RefRW<VehicleHealth>>()
            .WithAll<Simulate>()           // Must have
            .WithNone<Disabled>()          // Must NOT have
            .WithAny<Player, Enemy>())     // At least one
    {
        // Filtered results
    }
}
```

### RequireForUpdate

Systems can skip updates when required data is missing:

```csharp
public void OnCreate(ref SystemState state)
{
    // System won't update until TrafficConfig singleton exists
    state.RequireForUpdate<TrafficConfig>();
    
    // System won't update until at least one entity has VehicleHealth
    state.RequireForUpdate<VehicleHealth>();
}
```

---

## Part 5: Jobs

### What is a Job?

A **Job** is a unit of work that can execute on any thread. Jobs enable parallel processing across CPU cores.

```csharp
// IJobEntity - easiest for entity processing
[BurstCompile]  // Enables Burst compilation
public partial struct MoveJob : IJobEntity
{
    public float DeltaTime;
    
    public void Execute(ref LocalTransform transform, in VehicleMovement movement)
    {
        transform.Position += movement.Direction * movement.Speed * DeltaTime;
    }
}

// Schedule the job
state.Dependency = new MoveJob 
{ 
    DeltaTime = SystemAPI.Time.DeltaTime 
}.ScheduleParallel(state.Dependency);
```

### Job Types

| Type | Use Case | Parallelism |
|------|----------|-------------|
| `IJobEntity` | Process entities matching query | Per-entity or per-chunk |
| `IJob` | Single task | Single-threaded |
| `IJobParallelFor` | Process array elements | Per-element |
| `IJobChunk` | Process chunks directly | Per-chunk |

### Scheduling Jobs

```csharp
// Parallel: Each entity processed independently
state.Dependency = job.ScheduleParallel(state.Dependency);

// Sequential: Must be sequential for some reason
state.Dependency = job.Schedule(state.Dependency);

// Job dependencies ensure order
var handleA = jobA.ScheduleParallel(state.Dependency);
var handleB = jobB.ScheduleParallel(handleA);  // B runs after A
state.Dependency = handleB;
```

### Burst Compilation

**Burst** transforms C# into highly optimized native code:

```csharp
[BurstCompile]  // THIS IS IMPORTANT!
public partial struct OptimizedJob : IJobEntity
{
    public void Execute(ref LocalTransform transform)
    {
        // This code is compiled to SIMD instructions
        transform.Position.y += 1f;
    }
}
```

**Burst Restrictions:**
- No managed types (`string`, `class`, arrays)
- No `try/catch`
- No virtual methods
- Use `Unity.Mathematics` instead of `System.Math`

---

## Part 6: Worlds

### What is a World?

A **World** is an isolated container of entities and systems. Multiple worlds can exist simultaneously.

```csharp
// Default world (usually)
World defaultWorld = World.DefaultGameObjectInjectionWorld;

// In networked games (Megacity Metro):
World clientWorld = ClientServerBootstrap.ClientWorld;
World serverWorld = ClientServerBootstrap.ServerWorld;

// Creating custom world
World customWorld = new World("My Custom World");
```

### World Types in Netcode

```
┌─────────────────────────────────────────────────────────────────┐
│                        NETCODE WORLDS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CLIENT WORLD                    SERVER WORLD                   │
│  ─────────────                   ─────────────                   │
│  - Local player input           - Authoritative state           │
│  - Prediction simulation        - All player data               │
│  - Rendering                    - Game logic                    │
│  - Audio                        - Damage calculation            │
│  - UI                           - Spawning                      │
│                                                                  │
│  Systems filtered with:         Systems filtered with:          │
│  [WorldSystemFilter(            [WorldSystemFilter(             │
│    ClientSimulation)]             ServerSimulation)]            │
│                                                                  │
│  SHARED (Both Worlds):                                          │
│  ───────────────────                                            │
│  - Prediction code                                              │
│  - Movement physics                                             │
│  - Shooting (predicted)                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### World System Filter

```csharp
// Runs only on client
[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
public partial struct ClientOnlySystem : ISystem { }

// Runs only on server
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerOnlySystem : ISystem { }

// Runs on both (for prediction)
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct PredictedSystem : ISystem { }
```

---

## Part 7: EntityCommandBuffer

### What is an EntityCommandBuffer?

An **EntityCommandBuffer (ECB)** records structural changes for later playback. This is crucial because:
1. Structural changes can't happen during iteration
2. Jobs can't directly modify EntityManager
3. Batching changes is more efficient

```csharp
public void OnUpdate(ref SystemState state)
{
    // Get ECB from system
    var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
        .CreateCommandBuffer(state.WorldUnmanaged);
    
    foreach (var (health, entity) in 
        SystemAPI.Query<RefRO<VehicleHealth>>()
            .WithEntityAccess())
    {
        if (health.ValueRO.Value <= 0)
        {
            // Can't destroy during iteration! Use ECB.
            ecb.DestroyEntity(entity);
        }
    }
    
    // ECB plays back at EndSimulationEntityCommandBufferSystem
}
```

### ECB Operations

```csharp
var ecb = new EntityCommandBuffer(Allocator.TempJob);

// Create
Entity e = ecb.CreateEntity();
ecb.Instantiate(prefab);

// Modify
ecb.AddComponent<NewComponent>(entity);
ecb.RemoveComponent<OldComponent>(entity);
ecb.SetComponent(entity, new VehicleHealth { Value = 100 });

// Buffers
var buffer = ecb.AddBuffer<SpawnPointElement>(entity);
buffer.Add(new SpawnPointElement { Value = point });

// Destroy
ecb.DestroyEntity(entity);

// Playback (applies all changes)
ecb.Playback(EntityManager);
ecb.Dispose();  // Always dispose!
```

### ECB System Singletons

```csharp
// Play back at beginning of simulation
var ecbBegin = SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
    .CreateCommandBuffer(state.WorldUnmanaged);

// Play back at end of simulation (most common)
var ecbEnd = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
    .CreateCommandBuffer(state.WorldUnmanaged);
```

---

## Part 8: Singletons

### What is a Singleton?

A **Singleton** is a component type that has exactly one instance in the world. Used for global state.

```csharp
// Define singleton component
public struct TrafficConfig : IComponentData
{
    public float GlobalCarSpeed;
    public int MaxVehicles;
}

// Access singleton
var config = SystemAPI.GetSingleton<TrafficConfig>();
float speed = config.GlobalCarSpeed;

// Modify singleton
var configRW = SystemAPI.GetSingletonRW<TrafficConfig>();
configRW.ValueRW.GlobalCarSpeed = 2.0f;

// Check if exists
if (SystemAPI.HasSingleton<TrafficConfig>())
{
    // ...
}

// Try-get pattern
if (SystemAPI.TryGetSingleton<NetworkTime>(out var netTime))
{
    // Use netTime
}
```

### Creating Singletons

```csharp
// During baking (one authoring component in scene)
public class TrafficConfigBaker : Baker<TrafficConfigAuthoring>
{
    public override void Bake(TrafficConfigAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.None);
        AddComponent(entity, new TrafficConfig { /* ... */ });
    }
}

// At runtime
EntityManager.CreateSingleton(new GameState { Level = 1 });

// Singleton buffer
Entity singletonEntity = EntityManager.CreateSingletonBuffer<PlayerConnectedElement>();
```

---

## Part 9: Aspects

### What is an Aspect?

An **Aspect** groups related component references for convenient, type-safe access.

```csharp
public readonly partial struct PlayerScoreAspect : IAspect
{
    public readonly Entity Self;
    
    readonly RefRW<PlayerScore> m_Score;
    readonly RefRO<PlayerName> m_Name;
    readonly RefRO<GhostOwner> m_NetworkId;
    
    // Computed properties
    public int Kills => m_Score.ValueRO.Kills;
    public FixedString64Bytes Name => m_Name.ValueRO.Name;
    public int NetworkId => m_NetworkId.ValueRO.NetworkId;
    
    // Methods that modify data
    public void AddKill() => m_Score.ValueRW.Kills++;
}

// Usage in system
foreach (var player in SystemAPI.Query<PlayerScoreAspect>())
{
    Debug.Log($"{player.Name}: {player.Kills} kills");
    player.AddKill();
}
```

---

## Part 10: Putting It All Together

### The ECS Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    FRAME UPDATE FLOW                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. INITIALIZATION PHASE                                         │
│     ├── Input systems collect input                             │
│     └── Store in components (PlayerVehicleInput)                │
│                                                                  │
│  2. SIMULATION PHASE                                             │
│     ├── Movement systems read input                             │
│     ├── Update physics velocity                                 │
│     ├── Shooting systems detect targets                         │
│     ├── Damage systems apply damage (server)                    │
│     └── Score systems update kills (server)                     │
│                                                                  │
│  3. TRANSFORM UPDATE                                             │
│     └── LocalTransform → LocalToWorld                           │
│                                                                  │
│  4. PRESENTATION PHASE                                           │
│     ├── Rendering system                                        │
│     ├── Audio system                                            │
│     └── UI update                                               │
│                                                                  │
│  5. ECB PLAYBACK                                                 │
│     └── Structural changes applied                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Example: Complete System

```csharp
using Unity.Entities;
using Unity.Burst;
using Unity.Collections;
using Unity.Mathematics;

/// <summary>
/// Regenerates health for entities with HealthRegen component.
/// </summary>
[UpdateInGroup(typeof(SimulationSystemGroup))]
public partial struct HealthRegenSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        // Only run if there are entities to process
        state.RequireForUpdate<HealthRegen>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float deltaTime = SystemAPI.Time.DeltaTime;
        
        // Option 1: Direct iteration (simple cases)
        foreach (var (health, regen) in 
            SystemAPI.Query<RefRW<VehicleHealth>, RefRO<HealthRegen>>())
        {
            if (health.ValueRO.IsDead == 0)  // Only if alive
            {
                health.ValueRW.Value = math.min(
                    health.ValueRO.Value + regen.ValueRO.Rate * deltaTime,
                    100f);  // Cap at max
            }
        }
        
        // Option 2: Job (for more complex cases)
        // new HealthRegenJob { DeltaTime = deltaTime }.ScheduleParallel();
    }
}

[BurstCompile]
public partial struct HealthRegenJob : IJobEntity
{
    public float DeltaTime;
    
    [BurstCompile]
    public void Execute(ref VehicleHealth health, in HealthRegen regen)
    {
        if (health.IsDead == 0)
        {
            health.Value = math.min(health.Value + regen.Rate * DeltaTime, 100f);
        }
    }
}
```

---

## Summary

### Concept Quick Reference

| Concept | What It Is | Key Point |
|---------|-----------|-----------|
| **Entity** | Unique ID | Just an integer, no data |
| **Component** | Pure data struct | No methods, implements IComponentData |
| **System** | Processing logic | Queries entities, transforms data |
| **Job** | Parallel work unit | Burst-compiled for performance |
| **World** | Container | Holds entities and systems |
| **Archetype** | Component combination | Entities grouped by archetype |
| **Chunk** | 16KB memory block | Stores entities of same archetype |
| **ECB** | Deferred commands | For structural changes |
| **Singleton** | Global state | Single instance per component type |
| **Aspect** | Component grouping | Convenient multi-component access |

### When to Use What

| Need | Solution |
|------|----------|
| Store data on entity | Component |
| Process entities | System + Query |
| Parallel processing | IJobEntity |
| Single global value | Singleton component |
| Variable-length list | Dynamic Buffer |
| Shared immutable data | Blob Asset |
| Deferred changes | EntityCommandBuffer |
| Group components | Aspect |
| Filter entities | Tag component |

---

## Exercises

### Exercise 1: Component Design
Design components for a simple turret that:
- Has health
- Rotates to track targets
- Fires projectiles

<details>
<summary>Solution</summary>

```csharp
// Health
public struct TurretHealth : IComponentData
{
    public float Value;
}

// Targeting
public struct TurretTargeting : IComponentData
{
    public Entity CurrentTarget;
    public float DetectionRange;
    public float RotationSpeed;
}

// Weapon
public struct TurretWeapon : IComponentData
{
    public Entity ProjectilePrefab;
    public float FireRate;
    public float LastFireTime;
}
```
</details>

### Exercise 2: System Design
Write a system that finds the nearest enemy for each turret.

### Exercise 3: Identify the Pattern
What ECS patterns are used in this code?

```csharp
foreach (var (health, entity) in 
    SystemAPI.Query<RefRW<VehicleHealth>>()
        .WithAll<Simulate>()
        .WithNone<Immunity>()
        .WithEntityAccess())
{
    if (health.ValueRO.Value <= DeathThreshold)
    {
        ecb.AddComponent<Dead>(entity);
        ecb.RemoveComponent<Simulate>(entity);
    }
}
```

<details>
<summary>Answer</summary>

1. **Query filtering** - `WithAll`, `WithNone`
2. **Tag component (implied)** - `Dead`, `Simulate`
3. **EntityCommandBuffer** - Deferred structural changes
4. **Constant** - `DeathThreshold`
5. **Guard pattern** - Check health before acting
</details>

---

## What's Next

**Next Chapter**: [02 - Entity & Component Structure](02_entity_component_structure.md)

We'll dive deep into component design, types, and real examples from Megacity Metro.
