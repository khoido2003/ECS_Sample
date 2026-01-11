# Chapter 16: Glossary

## Overview

This chapter provides a comprehensive reference of terms, concepts, and abbreviations used throughout this learning guide and in Unity ECS development.

---

## A

### Archetype
A unique combination of component types. All entities with the same set of components share the same archetype. Archetypes determine memory layout and query matching.

```csharp
// Entities with these components share an archetype:
// [LocalTransform, VehicleHealth, VehicleLaser]
```

### Aspect
A struct that groups related component references for convenient access. Implements `IAspect`.

```csharp
public readonly partial struct PlayerScoreAspect : IAspect
{
    readonly RefRW<PlayerScore> m_Score;
    public int Kills => m_Score.ValueRO.Kills;
}
```

### Authoring Component
A `MonoBehaviour` that defines how a GameObject converts to an Entity during baking.

---

## B

### Baker
A class that converts authoring components to ECS components during baking. Inherits from `Baker<T>`.

```csharp
public class MyBaker : Baker<MyAuthoring>
{
    public override void Bake(MyAuthoring authoring) { }
}
```

### Baking
The process of converting GameObjects and MonoBehaviours to Entities and Components. Happens at build time or when entering Play mode in a subscene.

### Blob Asset
Immutable, Burst-compatible data that can be shared across entities. Created with `BlobBuilder`.

```csharp
public struct RoadSectionBlobRef : IComponentData
{
    public BlobAssetReference<RoadSectionBlob> Data;
}
```

### Burst Compiler
A compiler that transforms C# code into highly optimized native machine code. Essential for ECS performance.

```csharp
[BurstCompile]
public partial struct MyJob : IJobEntity { }
```

---

## C

### Chunk
A 16KB block of memory containing entities of the same archetype. Components are stored contiguously within chunks for cache efficiency.

### Client Simulation
The world that runs on the player's machine for local gameplay.

### CommandBuffer (ECB)
Entity Command Buffer. Defers structural changes (add/remove components, create/destroy entities) for later playback.

```csharp
var ecb = new EntityCommandBuffer(Allocator.Temp);
ecb.AddComponent<MyTag>(entity);
ecb.Playback(EntityManager);
```

### Component
Pure data attached to entities. Implements `IComponentData`, `IBufferElementData`, or similar interfaces.

```csharp
public struct VehicleHealth : IComponentData
{
    public float Value;
}
```

---

## D

### DynamicBuffer
Variable-length array attached to an entity. Elements implement `IBufferElementData`.

```csharp
var buffer = EntityManager.GetBuffer<SpawnPointElement>(entity);
buffer.Add(new SpawnPointElement { Value = position });
```

### DOTS
Data-Oriented Technology Stack. Unity's high-performance framework including ECS, Jobs, Burst, and Mathematics.

---

## E

### ECS
Entity Component System. An architectural pattern separating data (Components) from behavior (Systems) with identity (Entities).

### Entity
A unique identifier (integer) representing a game object in ECS. Has no inherent data—data comes from attached components.

```csharp
Entity player = EntityManager.CreateEntity();
```

### EntityCommandBuffer
See **CommandBuffer (ECB)**.

### EntityManager
Primary API for creating, modifying, and destroying entities and their components.

### EntityQuery
Specifies which entities a system operates on based on component types.

```csharp
var query = SystemAPI.QueryBuilder()
    .WithAll<VehicleHealth>()
    .WithNone<Disabled>()
    .Build();
```

---

## G

### Ghost
An entity replicated from server to clients via Netcode. The server owns the authoritative state.

### GhostComponent
Attribute marking a component for ghost replication.

```csharp
[GhostComponent]
public struct VehicleMovementState : IComponentData { }
```

### GhostField
Attribute marking specific fields within a component for network synchronization.

```csharp
[GhostField(Quantization = 1000)]
public float Energy;
```

### GhostOwner
Component linking a ghost entity to its owning network connection.

---

## I

### IAspect
Interface for Aspect types that group component references.

### IBufferElementData
Interface for elements stored in dynamic buffers.

```csharp
public struct SpawnPointElement : IBufferElementData
{
    public float3 Value;
}
```

### IComponentData
Interface for standard ECS components (value types with data).

```csharp
public struct VehicleHealth : IComponentData
{
    public float Value;
}
```

### IInputComponentData
Interface for input components synchronized in Netcode.

```csharp
public struct PlayerVehicleInput : IInputComponentData
{
    public float Acceleration;
}
```

### IJobEntity
Job interface for processing entities matching implicit queries.

```csharp
[BurstCompile]
public partial struct MoveJob : IJobEntity
{
    public void Execute(ref LocalTransform transform) { }
}
```

### ISystem
Interface for Burst-compatible systems (structs).

```csharp
public partial struct MySystem : ISystem
{
    public void OnUpdate(ref SystemState state) { }
}
```

### Interpolation
Smoothing technique for displaying remote entities between network snapshots.

---

## J

### Job
A unit of work that can execute on any thread. Burst-compiled for performance.

### JobHandle
Token representing a scheduled job. Used for dependency management.

```csharp
JobHandle handle = job.Schedule(state.Dependency);
state.Dependency = handle;
```

---

## L

### Lag Compensation
Technique to handle network latency in hit detection. Uses historical physics world state.

```csharp
CollisionHistory.GetCollisionWorldFromTick(tick, delay, ref world, out collisionWorld);
```

### LocalTransform
Component storing entity position, rotation, and scale.

### Lookup (ComponentLookup)
Random-access to components by entity reference.

```csharp
var healthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true);
```

---

## M

### Managed Component
Component containing managed types (classes, arrays). Not Burst-compatible.

### Mix Assembly
Assembly containing code shared between client and server (predicted systems).

---

## N

### NativeArray
Unmanaged fixed-size array usable in Burst jobs.

```csharp
var array = new NativeArray<float3>(100, Allocator.TempJob);
```

### NativeList
Unmanaged resizable list usable in Burst jobs.

### Netcode for Entities
Unity package for networked ECS gameplay with ghosts and prediction.

### NetworkId
Component identifying a network connection.

---

## P

### Prediction
Client-side simulation of gameplay before server confirmation arrives. Provides responsive gameplay despite latency.

### PredictedSimulationSystemGroup
System group for predicted gameplay logic (runs on both client and server).

---

## Q

### Quantization
Reducing precision of networked values to save bandwidth.

```csharp
[GhostField(Quantization = 1000)]  // 3 decimal places
public float Value;
```

### Query
See **EntityQuery**.

---

## R

### RefRO / RefRW
Wrappers for read-only and read-write component access in queries.

```csharp
foreach (var (health, entity) in SystemAPI.Query<RefRW<VehicleHealth>>().WithEntityAccess())
{
    health.ValueRW.Value -= 1f;
}
```

### RequireForUpdate
System method that prevents updates until specified components exist.

```csharp
state.RequireForUpdate<PlayerSpawner>();
```

---

## S

### Server Authoritative
Architecture where the server is the source of truth for game state.

### Server Simulation
The world running on the dedicated server.

### SharedComponent
Component where entities with the same value share the same chunk.

### Simulate
Tag component added to entities that should be simulated (predicted ghosts).

```csharp
[WithAll(typeof(Simulate))]
public partial struct MoveJob : IJobEntity { }
```

### Singleton
A component type with exactly one instance in the world.

```csharp
var config = SystemAPI.GetSingleton<TrafficConfig>();
```

### Smoothing
Correction of prediction errors over time to avoid visual snapping.

### Subscene
A scene converted to entities during baking. Enables streaming and parallel loading.

### System
Code that processes entities with specific components. Implements `ISystem` or extends `SystemBase`.

### SystemAPI
Static class for querying components and singletons in systems.

```csharp
foreach (var health in SystemAPI.Query<RefRO<VehicleHealth>>()) { }
```

### SystemBase
Base class for managed systems. Prefer `ISystem` for new code.

### SystemState
State object passed to `ISystem` methods for world access.

---

## T

### Tag Component
Empty component used for filtering entities.

```csharp
public struct TrafficEnabled : IComponentData { }  // No fields
```

### Tick
Single simulation step. Network games run at fixed tick rate (e.g., 60 ticks/second).

### TransformUsageFlags
Flags specifying how transforms should be handled during baking.

```csharp
GetEntity(authoring, TransformUsageFlags.Dynamic);
```

---

## U

### UGS
Unity Gaming Services. Cloud services for multiplayer, matchmaking, authentication.

### UpdateInGroup
Attribute controlling which system group a system runs in.

```csharp
[UpdateInGroup(typeof(SimulationSystemGroup))]
public partial struct MySystem : ISystem { }
```

---

## W

### World
Container for entities and systems. Multiple worlds can exist (e.g., ClientWorld, ServerWorld).

```csharp
World clientWorld = ClientServerBootstrap.ClientWorld;
```

### WorldSystemFilter
Attribute controlling which world types a system runs in.

```csharp
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerInGame : ISystem { }
```

---

## Abbreviations

| Abbreviation | Meaning |
|--------------|---------|
| **DOTS** | Data-Oriented Technology Stack |
| **ECS** | Entity Component System |
| **ECB** | Entity Command Buffer |
| **UGS** | Unity Gaming Services |
| **HPC#** | High Performance C# (Burst subset) |
| **SIMD** | Single Instruction, Multiple Data |
| **SRP** | Single Responsibility Principle |
| **OCP** | Open/Closed Principle |
| **LSP** | Liskov Substitution Principle |
| **ISP** | Interface Segregation Principle |
| **DIP** | Dependency Inversion Principle |

---

## Quick Reference Tables

### Component Interfaces

| Interface | Purpose | Example |
|-----------|---------|---------|
| `IComponentData` | Standard component | `VehicleHealth` |
| `IBufferElementData` | Buffer element | `SpawnPointElement` |
| `ISharedComponentData` | Shared grouping | `RenderMesh` |
| `ICleanupComponentData` | Cleanup tracking | `CleanupTag` |
| `IEnableableComponent` | Togglable | `Disabled` |
| `IInputComponentData` | Network input | `PlayerVehicleInput` |

### System Interfaces

| Interface | Type | Burst | Recommended |
|-----------|------|-------|-------------|
| `ISystem` | struct | ✅ | ✅ Yes |
| `SystemBase` | class | ⚠️ | Legacy |

### Job Interfaces

| Interface | Purpose | Scheduling |
|-----------|---------|------------|
| `IJobEntity` | Process entities | `ScheduleParallel` |
| `IJob` | Single work unit | `Schedule` |
| `IJobParallelFor` | Array processing | `Schedule(length)` |

### Allocator Types

| Allocator | Lifetime | Speed |
|-----------|----------|-------|
| `Temp` | Single frame | Fastest |
| `TempJob` | Job duration | Fast |
| `Persistent` | Until disposed | Slower |

---

## See Also

- [Unity DOTS Documentation](https://docs.unity3d.com/Packages/com.unity.entities@latest)
- [Netcode for Entities](https://docs.unity3d.com/Packages/com.unity.netcode@latest)
- [Unity Physics](https://docs.unity3d.com/Packages/com.unity.physics@latest)
- [Burst Compiler](https://docs.unity3d.com/Packages/com.unity.burst@latest)

---

## Navigation

**[← Back to README](README.md)**

**Previous Chapter**: [15 - Assembly Organization](15_assembly_organization.md)
