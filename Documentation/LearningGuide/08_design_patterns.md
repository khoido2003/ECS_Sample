# Chapter 08: Design Patterns in ECS - Complete Guide

## Overview

This chapter provides an in-depth exploration of design patterns adapted for Entity Component System architecture. We'll cover not just the "how" but the "why" - understanding when and why to use each pattern, common mistakes to avoid, and how these patterns differ from their Object-Oriented counterparts.

> [!IMPORTANT]
> Design patterns in ECS are fundamentally different from OOP patterns. Many classic patterns like Singleton, Factory, or Strategy need to be completely reimagined for data-oriented design.

---

## Part 1: Understanding Patterns in Data-Oriented Design

### Why Patterns Differ in ECS

In Object-Oriented Programming (OOP), patterns focus on **object relationships** and **behavior inheritance**:

```
OOP Mindset:
┌─────────────────────────────────────────────────────────────────┐
│  Objects = Data + Behavior (methods)                            │
│  Patterns focus on: Inheritance, Polymorphism, Encapsulation   │
│  Goal: Model real-world objects                                 │
└─────────────────────────────────────────────────────────────────┘
```

In Data-Oriented Design (DOD), patterns focus on **data layout** and **transformation**:

```
DOD Mindset:
┌─────────────────────────────────────────────────────────────────┐
│  Data = Pure data structures (no behavior)                      │
│  Behavior = Systems that transform data                         │
│  Patterns focus on: Data flow, Memory layout, Parallelism      │
│  Goal: Maximize throughput and cache efficiency                 │
└─────────────────────────────────────────────────────────────────┘
```

### The Fundamental Shift

| OOP Concept | ECS Equivalent | Key Difference |
|-------------|----------------|----------------|
| Class with methods | Component + System | Behavior separated from data |
| Inheritance | Composition | Add/remove components, not inherit |
| Interface | Query filters | Match by data presence, not contract |
| Singleton class | Singleton component | Just data, no global instance |
| Factory method | Spawner system | ECB-based entity creation |
| Observer pattern | Query + Tag | No callbacks, query-based |

---

## Part 2: Structural Patterns

### Pattern 1: Aspect Pattern

#### What It Is
An **Aspect** is a struct that groups related component references together, providing a clean API for accessing and modifying a cohesive set of data.

#### The Problem It Solves

**Without Aspects** (cluttered, error-prone):
```csharp
// ❌ Problem: Repeated queries, hard to maintain
public partial struct LeaderboardSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (score, name, networkId, platform, entity) in 
            SystemAPI.Query<
                RefRW<PlayerScore>, 
                RefRO<PlayerName>,
                RefRO<GhostOwner>,
                RefRO<PlayerPlatform>>()
            .WithEntityAccess())
        {
            // Must remember to access each component correctly
            int kills = score.ValueRO.Kills;
            string displayName = name.ValueRO.Name.ToString();
            int netId = networkId.ValueRO.NetworkId;
            
            // Error-prone: What if we forget a component?
            // Hard to test: Need to mock 4 different components
        }
    }
}
```

**With Aspects** (clean, encapsulated):
```csharp
// ✅ Solution: Aspect encapsulates complexity
public partial struct LeaderboardSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var player in SystemAPI.Query<PlayerScoreAspect>())
        {
            // Clean, intention-revealing API
            int kills = player.Kills;
            string displayName = player.Name.ToString();
            int netId = player.NetworkId;
        }
    }
}
```

#### Complete Implementation

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/PlayerScoreAspect.cs

/// <summary>
/// Groups all player scoring-related data for convenient access.
/// Use this when you need to read or modify player score, identity, and network info together.
/// </summary>
public readonly partial struct PlayerScoreAspect : IAspect
{
    // The entity this aspect refers to
    public readonly Entity Self;
    
    // Read-Write: We may modify score
    readonly RefRW<PlayerScore> m_Value;
    
    // Read-Only: Identity doesn't change
    readonly RefRO<PlayerPlatform> m_Platform;
    readonly RefRO<PlayerName> m_Name;
    readonly RefRO<GhostOwner> m_GhostOwnerComponent;

    // === Computed Properties ===
    
    /// <summary>
    /// The platform this player is on (PC, Mobile, Console).
    /// </summary>
    public int Platform => m_Platform.ValueRO.Value;
    
    /// <summary>
    /// Number of kills this player has achieved.
    /// </summary>
    public int Kills => m_Value.ValueRW.Kills;
    
    /// <summary>
    /// Player's display name.
    /// </summary>
    public FixedString64Bytes Name => m_Name.ValueRO.Name;
    
    /// <summary>
    /// Displayed score value (rounded for UI).
    /// </summary>
    public int Value => (int)math.trunc(m_Value.ValueRO.Value / 10f);
    
    /// <summary>
    /// Network connection ID for this player.
    /// </summary>
    public int NetworkId => m_GhostOwnerComponent.ValueRO.NetworkId;

    // === Methods ===
    
    /// <summary>
    /// Marks this player as the local player for UI highlighting.
    /// </summary>
    public void SetIsLocalPlayer(ref Entity localPlayerRefEntity)
    {
        m_Value.ValueRW.IsLocalPlayer = Self.Equals(localPlayerRefEntity);
    }
    
    /// <summary>
    /// Awards points to this player.
    /// </summary>
    public void AddScore(float points)
    {
        m_Value.ValueRW.Value += points;
    }
    
    /// <summary>
    /// Records a kill for this player.
    /// </summary>
    public void AddKill()
    {
        m_Value.ValueRW.Kills += 1;
    }
}
```

#### When to Use Aspects

**✅ Use When:**
- Multiple systems need the same component combination
- You want to encapsulate computed properties
- The component group represents a cohesive concept
- You need testable, mockable interfaces

**❌ Avoid When:**
- Only one system uses the combination
- The components aren't logically related
- You need maximum performance (aspects add slight overhead)

#### Common Mistakes

```csharp
// ❌ Mistake 1: Putting logic that should be in a system
public readonly partial struct BadAspect : IAspect
{
    readonly RefRW<VehicleHealth> m_Health;
    
    public void TakeDamage(float amount, ref EntityCommandBuffer ecb)
    {
        m_Health.ValueRW.Value -= amount;
        if (m_Health.ValueRW.Value <= 0)
        {
            ecb.DestroyEntity(Self);  // Side effects don't belong here!
        }
    }
}

// ✅ Correct: Aspect just provides data access
public readonly partial struct GoodAspect : IAspect
{
    readonly RefRW<VehicleHealth> m_Health;
    
    public float Health 
    { 
        get => m_Health.ValueRO.Value;
        set => m_Health.ValueRW.Value = value;
    }
    
    public bool IsDead => m_Health.ValueRO.Value <= 0;
}

// System handles the side effects
public partial struct DamageSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        var ecb = new EntityCommandBuffer(Allocator.Temp);
        foreach (var (aspect, entity) in SystemAPI.Query<GoodAspect>().WithEntityAccess())
        {
            if (aspect.IsDead)
                ecb.DestroyEntity(entity);
        }
        ecb.Playback(state.EntityManager);
    }
}
```

---

### Pattern 2: Blob Asset Pattern

#### What It Is
A **Blob Asset** is an immutable, Burst-compatible data structure that can be shared across many entities without duplication.

#### The Problem It Solves

**Without Blob Assets** (memory waste):
```csharp
// ❌ Problem: Every road entity duplicates the path data
public struct Road : IComponentData
{
    // If you have 100 road sections, each struct is duplicated per entity
    public float3 P0, P1, P2, P3;
    public float Width, Height;
    public float MinSpeed, MaxSpeed;
    // ... many more fields
}

// 1000 vehicles on same road = 1000 copies of road data!
```

**With Blob Assets** (efficient sharing):
```csharp
// ✅ Solution: All entities share a reference to immutable data
public struct RoadSectionBlobRef : IComponentData
{
    public BlobAssetReference<RoadSectionBlob> Data;  // Just a pointer!
}

// 1000 vehicles = 1000 small pointers + 1 shared blob
```

#### Complete Implementation

**Step 1: Define the Blob Structure**
```csharp
// From: Assets/Scripts/Components/Gameplay/Traffic/TrafficComponents.cs

/// <summary>
/// Immutable blob containing all road sections for a road.
/// Shared by all vehicles on this road.
/// </summary>
public struct RoadSectionBlob
{
    // BlobArray is a special array type for blobs
    public BlobArray<RoadSection> RoadSections;
}

/// <summary>
/// Single road section (Bezier curve segment).
/// </summary>
public struct RoadSection
{
    public int sortIndex;
    public float width, height;
    public float minSpeed, maxSpeed;
    
    // Cubic Bezier control points
    public float3 p0, p1, p2, p3;
    
    public float arcLength;
    public int occupationLimit;
    public int linkNext;  // -1 for end, index for continuation
}
```

**Step 2: Create the Blob During Baking**
```csharp
public class RoadBaker : Baker<RoadAuthoring>
{
    public override void Bake(RoadAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
        
        // Create blob
        var blobRef = CreateRoadSectionBlob(authoring);
        AddComponent(entity, new RoadSectionBlobRef { Data = blobRef });
    }
    
    private BlobAssetReference<RoadSectionBlob> CreateRoadSectionBlob(
        RoadAuthoring authoring)
    {
        // Step 1: Create a builder
        using var builder = new BlobBuilder(Allocator.Temp);
        
        // Step 2: Create root of the blob
        ref var root = ref builder.ConstructRoot<RoadSectionBlob>();
        
        // Step 3: Allocate arrays
        var spline = authoring.Spline.Spline;
        int knotCount = spline.Count;
        var sections = builder.Allocate(ref root.RoadSections, knotCount);
        
        // Step 4: Fill in data
        for (int i = 0; i < knotCount; i++)
        {
            var knot = spline[i];
            var nextKnot = spline[(i + 1) % knotCount];
            
            sections[i] = new RoadSection
            {
                sortIndex = i,
                width = authoring.Width,
                height = authoring.Height,
                minSpeed = authoring.MinSpeed,
                maxSpeed = authoring.MaxSpeed,
                p0 = knot.Position,
                p1 = knot.Position + knot.TangentOut,
                p2 = nextKnot.Position + nextKnot.TangentIn,
                p3 = nextKnot.Position,
                arcLength = CalculateArcLength(knot, nextKnot),
                linkNext = (i + 1) % knotCount
            };
        }
        
        // Step 5: Create immutable reference (IMPORTANT: Persistent allocator!)
        return builder.CreateBlobAssetReference<RoadSectionBlob>(
            Allocator.Persistent);
    }
}
```

**Step 3: Use the Blob in Systems**
```csharp
[BurstCompile]
public partial struct TrafficMoveJob : IJobEntity
{
    public void Execute(
        ref VehiclePathing pathing,
        ref LocalTransform transform,
        in RoadSectionBlobRef roadBlobRef)
    {
        // Access blob (no copy, just pointer dereference)
        ref var blob = ref roadBlobRef.Data.Value;
        
        // Access array element
        ref var section = ref blob.RoadSections[pathing.RoadIndex];
        
        // Use the data
        float3 position = EvaluateBezier(
            section.p0, section.p1, section.p2, section.p3,
            pathing.Progress);
        
        transform.Position = position;
    }
}
```

#### Memory Comparison

```
Scenario: 1000 vehicles on 10 roads, each road has 20 sections

WITHOUT BLOBS:
  Road data per section: ~100 bytes
  Total: 1000 vehicles × 100 bytes = 100,000 bytes
  
WITH BLOBS:
  Reference per vehicle: 8 bytes (pointer)
  Blob per road: 20 sections × 100 bytes = 2,000 bytes
  Total: 1000 × 8 + 10 × 2000 = 28,000 bytes
  
SAVINGS: 72% memory reduction!
```

#### Common Mistakes

```csharp
// ❌ Mistake 1: Trying to modify blob data
public void Execute(in RoadSectionBlobRef blobRef)
{
    ref var blob = ref blobRef.Data.Value;
    blob.RoadSections[0].width = 20f;  // COMPILE ERROR: Blobs are immutable!
}

// ❌ Mistake 2: Creating blob with wrong allocator
var blobRef = builder.CreateBlobAssetReference<Data>(Allocator.Temp);
// This will be disposed after the frame, causing crashes!

// ✅ Correct: Use Persistent for blobs that outlive the frame
var blobRef = builder.CreateBlobAssetReference<Data>(Allocator.Persistent);

// ❌ Mistake 3: Forgetting to dispose (if not using Baker)
BlobAssetReference<Data> myBlob;
// Memory leak! Blobs must be disposed when no longer needed

// ✅ Correct: Baker handles disposal automatically, or manually dispose
myBlob.Dispose();
```

---

### Pattern 3: Buffer Element Pattern

#### What It Is
A **Dynamic Buffer** provides variable-length, per-entity storage like a list, backed by `IBufferElementData` elements.

#### The Problem It Solves

**Without Buffers** (inflexible, wasteful):
```csharp
// ❌ Problem: Fixed-size arrays waste memory or limit functionality
public struct Inventory : IComponentData
{
    public Entity Item0, Item1, Item2, Item3, Item4;  // Max 5 items always
    public int ItemCount;
}
// Entity with 1 item wastes 4 entity slots
// Entity with 6 items... impossible!
```

**With Buffers** (flexible, efficient):
```csharp
// ✅ Solution: Dynamic size per entity
public struct InventoryItem : IBufferElementData
{
    public Entity Item;
}
// Entity with 1 item uses 1 slot
// Entity with 100 items uses 100 slots
```

#### Complete Implementation Patterns

**Pattern A: Simple Value Buffer**
```csharp
// Used for: Spawn points, waypoints, hit points
public struct SpawnPointElement : IBufferElementData
{
    public float3 Value;
}

// Usage:
var buffer = SystemAPI.GetBuffer<SpawnPointElement>(spawnerEntity);
float3 randomPoint = buffer[random.NextInt(buffer.Length)].Value;
```

**Pattern B: Entity Reference Buffer**
```csharp
// Used for: Ignore lists, child entities, targets
public struct WeaponShotIgnoredEntity : IBufferElementData
{
    public Entity Value;
}

// Usage in job:
public void Execute(
    in Entity entity,
    in DynamicBuffer<WeaponShotIgnoredEntity> ignoredEntities)
{
    foreach (var ignored in ignoredEntities)
    {
        if (targetEntity == ignored.Value)
            return;  // Skip this target
    }
}
```

**Pattern C: Complex Data Buffer**
```csharp
// From: Assets/Scripts/Utils/NetcodeExtensions/Components/PlayerName.cs

// Used for: Player connections, leaderboard entries
public struct PlayerConnectedElement : IBufferElementData
{
    public FixedString64Bytes Name;
    public FixedString64Bytes UASId;
    public Entity Value;
    public int NetworkID;
}

// Usage:
var playerBuffer = SystemAPI.GetSingletonBuffer<PlayerConnectedElement>();
foreach (var player in playerBuffer)
{
    Debug.Log($"Player {player.Name} (ID: {player.NetworkID})");
}
```

#### Buffer Operations

```csharp
// Getting buffers
var buffer = SystemAPI.GetBuffer<SpawnPointElement>(entity);

// Adding elements
buffer.Add(new SpawnPointElement { Value = new float3(0, 0, 0) });

// Removing elements
buffer.RemoveAt(index);
buffer.RemoveAtSwapBack(index);  // Faster but changes order

// Clearing
buffer.Clear();

// Capacity management
buffer.EnsureCapacity(100);  // Pre-allocate
int capacity = buffer.Capacity;

// Converting to array (for jobs that need NativeArray)
using var array = buffer.ToNativeArray(Allocator.Temp);

// Resizing
buffer.ResizeUninitialized(50);
```

#### When to Use Buffers vs Other Patterns

| Need | Use | Why |
|------|-----|-----|
| 0-100 items per entity | Buffer | Built-in, efficient |
| 100+ items, rarely changes | Blob Asset | Memory efficient |
| Same data for many entities | Blob Asset | Shared, immutable |
| Data changes frequently | Buffer | Mutable, per-entity |
| Fixed small count | Multiple components | Simpler access |

---

## Part 3: Behavioral Patterns

### Pattern 4: Singleton Pattern

#### What It Is
A **Singleton Component** ensures exactly one entity in the world has a particular component, providing global state access.

#### The Problem It Solves

**Without Singletons** (error-prone):
```csharp
// ❌ Problem: Query might return 0 or multiple entities
foreach (var config in SystemAPI.Query<RefRO<TrafficConfig>>())
{
    // What if there are 0 configs? Silently does nothing.
    // What if there are 2? Uses first one, ignores second.
}
```

**With Singletons** (explicit, safe):
```csharp
// ✅ Solution: Explicit singleton access with clear errors
var config = SystemAPI.GetSingleton<TrafficConfig>();
// Throws if 0 or 2+ entities have TrafficConfig
```

#### Creating Singletons

**Method 1: During Baking**
```csharp
public class TrafficConfigBaker : Baker<TrafficConfigAuthoring>
{
    public override void Bake(TrafficConfigAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.None);
        
        // This entity becomes a singleton because there's only one
        // TrafficConfigAuthoring in the scene
        AddComponent(entity, new TrafficConfig
        {
            GlobalCarSpeed = authoring.globalCarSpeed,
            MaxVehiclesTotal = authoring.maxVehiclesTotal,
        });
    }
}
```

**Method 2: At Runtime**
```csharp
public void OnCreate(ref SystemState state)
{
    // Create singleton entity programmatically
    state.EntityManager.CreateSingleton(new GameState
    {
        CurrentLevel = 1,
        Score = 0
    });
}
```

**Method 3: Singleton Buffer**
```csharp
// For variable-length global data
public void OnCreate(ref SystemState state)
{
    var singletonEntity = state.EntityManager.CreateSingletonBuffer<PlayerConnectedElement>();
}

// Usage:
var playerBuffer = SystemAPI.GetSingletonBuffer<PlayerConnectedElement>();
```

#### Accessing Singletons Safely

```csharp
public void OnUpdate(ref SystemState state)
{
    // Method 1: Direct access (throws if missing)
    var config = SystemAPI.GetSingleton<TrafficConfig>();
    
    // Method 2: Try-get (safe, returns false if missing)
    if (SystemAPI.TryGetSingleton<NetworkTime>(out var netTime))
    {
        // Use netTime
    }
    
    // Method 3: Write access
    var rw = SystemAPI.GetSingletonRW<GhostPredictionSmoothing>();
    rw.ValueRW.RegisterSmoothingAction(...);
    
    // Method 4: Get the entity itself
    Entity configEntity = SystemAPI.GetSingletonEntity<TrafficConfig>();
    
    // Method 5: Check existence
    bool hasConfig = SystemAPI.HasSingleton<TrafficConfig>();
}
```

#### Common Singletons in Megacity Metro

| Singleton | Purpose | Access Pattern |
|-----------|---------|----------------|
| `TrafficConfig` | Traffic settings | Read-only |
| `NetworkTime` | Server tick info | Read-only |
| `PlayerSpawner` | Spawn prefabs | Read-only |
| `ControlSettings` | Input config | Read-write |
| `GhostPredictionSmoothing` | Network smoothing | Read-write |
| `GameLoadInfo` | Loading progress | Read-write |

#### Anti-Pattern: Overusing Singletons

```csharp
// ❌ Anti-pattern: Everything as singleton
struct PlayerHealthSingleton : IComponentData { float Value; }
struct PlayerPositionSingleton : IComponentData { float3 Value; }
struct PlayerScoreSingleton : IComponentData { int Value; }
// This defeats the purpose of ECS! One entity should have all player data.

// ✅ Correct: Player data on player entity
struct VehicleHealth : IComponentData { float Value; }
struct PlayerScore : IComponentData { int Value; }
// LocalTransform for position
// All on the same player entity
```

---

### Pattern 5: Tag Component Pattern

#### What It Is
A **Tag Component** is an empty `IComponentData` struct used purely for filtering entities in queries.

#### The Problem It Solves

**Without Tags** (ambiguous):
```csharp
// ❌ Problem: How do we know traffic is enabled?
if (trafficConfig.EnabledFlag == true)  // Extra data, extra checks
```

**With Tags** (clear, efficient):
```csharp
// ✅ Solution: Presence of tag IS the answer
[WithAll(typeof(TrafficEnabled))]
public partial struct TrafficJob : IJobEntity { }
// Job only runs if TrafficEnabled component exists
```

#### Implementation

```csharp
// Define tag (empty struct)
public struct TrafficEnabled : IComponentData { }
public struct NameAssigned : IComponentData { }
public struct IsLocalPlayer : IComponentData { }
public struct IsDead : IComponentData { }

// Add conditionally during baking
if (authoring.enableTraffic)
{
    AddComponent<TrafficEnabled>(entity);
}

// Or at runtime
if (shouldEnable)
{
    ecb.AddComponent<TrafficEnabled>(entity);
}
else
{
    ecb.RemoveComponent<TrafficEnabled>(entity);
}
```

#### Using Tags in Queries

```csharp
// Include entities with tag
foreach (var config in SystemAPI.Query<RefRO<TrafficConfig>>()
    .WithAll<TrafficEnabled>())
{
    // Only runs if traffic is enabled
}

// Exclude entities with tag
foreach (var health in SystemAPI.Query<RefRO<VehicleHealth>>()
    .WithNone<IsDead>())
{
    // Only living entities
}

// Check if entity has tag
if (state.EntityManager.HasComponent<TrafficEnabled>(entity))
{
    // Traffic is enabled
}
```

#### Benefits Over Boolean Fields

```csharp
// ❌ Boolean in component
public struct TrafficConfig : IComponentData
{
    public bool IsEnabled;  // Still processes component even when false
}

// ✅ Tag component
public struct TrafficEnabled : IComponentData { }
// Entity not even in query when tag is missing = zero cost
```

**Performance Comparison:**
- Boolean: Query returns ALL entities with component, then filters
- Tag: Query only returns entities WITH the tag (archetype-level filtering)

---

### Pattern 6: Request/Response Pattern

#### What It Is
A pattern where one system adds a "request" component, another system processes it and removes it, optionally adding a "response" component.

#### The Problem It Solves

**Without Request Pattern** (coupled):
```csharp
// ❌ Problem: Tight coupling between systems
public partial struct SetNameSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Directly modifying player - what if multiple systems want to?
        // Order issues, race conditions, unclear responsibility
    }
}
```

**With Request Pattern** (decoupled):
```csharp
// ✅ Solution: Explicit request/response flow
// 1. Client adds request
// 2. Server processes request
// 3. Server removes request (done)
```

#### Implementation

**Step 1: Define Request Component**
```csharp
/// <summary>
/// Request to set player's display name.
/// Added by UI system, processed by network system.
/// </summary>
public struct SetPlayerNameRequest : IComponentData
{
    public FixedString64Bytes Name;
    public int Platform;
}
```

**Step 2: Add Request from UI/Client**
```csharp
public partial struct UISystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        if (playerSubmittedName)
        {
            var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
                .CreateCommandBuffer(state.WorldUnmanaged);
            
            // Add request to player entity
            ecb.AddComponent(playerEntity, new SetPlayerNameRequest
            {
                Name = submittedName,
                Platform = GetPlatform()
            });
        }
    }
}
```

**Step 3: Process Request**
```csharp
[UpdateInGroup(typeof(SimulationSystemGroup))]
public partial struct ProcessPlayerNameRequestSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);
        
        foreach (var (request, entity) in 
            SystemAPI.Query<RefRO<SetPlayerNameRequest>>()
                .WithEntityAccess())
        {
            // Validate request
            if (request.ValueRO.Name.Length == 0)
            {
                // Invalid request, just remove it
                ecb.RemoveComponent<SetPlayerNameRequest>(entity);
                continue;
            }
            
            // Process: Update actual components
            ecb.SetComponent(entity, new PlayerName { Name = request.ValueRO.Name });
            ecb.SetComponent(entity, new PlayerPlatform { Value = request.ValueRO.Platform });
            ecb.AddComponent<NameAssigned>(entity);  // Response: Mark as complete
            
            // Remove request (it's been processed)
            ecb.RemoveComponent<SetPlayerNameRequest>(entity);
        }
    }
}
```

#### Variations

**Persistent Request (keep processing):**
```csharp
// Never removed, continuously processed
public struct DamageOverTimeRequest : IComponentData
{
    public float DamagePerSecond;
}
```

**Request with Response Entity:**
```csharp
// Response on different entity than request
public struct SpawnRequest : IComponentData
{
    public Entity Prefab;
    public float3 Position;
}

// After processing, spawned entity exists - that IS the response
```

**Request Buffer (queue multiple):**
```csharp
public struct InputCommand : IBufferElementData
{
    public int CommandType;
    public float3 Target;
}

// Process all commands in order
var commands = SystemAPI.GetBuffer<InputCommand>(entity);
foreach (var cmd in commands)
{
    Process(cmd);
}
commands.Clear();  // All processed
```

---

## Part 4: Creational Patterns

### Pattern 7: Spawner Pattern

#### What It Is
A centralized system for creating entities at runtime using prefab references stored in singleton or regular components.

#### The Problem It Solves

**Without Spawner Pattern** (scattered):
```csharp
// ❌ Problem: Entity creation code everywhere
// System A creates players
// System B creates projectiles
// System C creates effects
// No coordination, no pooling, hard to track
```

**With Spawner Pattern** (organized):
```csharp
// ✅ Solution: Centralized spawning with clear responsibility
// PlayerSpawner only spawns players
// ProjectileSpawner only spawns projectiles
// Clear ownership and easier debugging
```

#### Implementation

**Step 1: Define Spawner Component**
```csharp
// From: Assets/Scripts/Components/Gameplay/Player/PlayerSpawner.cs

public struct PlayerSpawner : IComponentData
{
    public Entity Player;        // Multiplayer prefab
    public Entity SinglePlayer;  // Single-player prefab
}
```

**Step 2: Set Up During Baking**
```csharp
// From: Assets/Scripts/Authoring/Player/PlayerSpawnerAuthoring.cs

public class PlayerSpawnerAuthoring : MonoBehaviour
{
    public GameObject Player;
    public GameObject SinglePlayer;

    public class PlayerSpawnerBaker : Baker<PlayerSpawnerAuthoring>
    {
        public override void Bake(PlayerSpawnerAuthoring authoring)
        {
            var entity = GetEntity(authoring.gameObject, TransformUsageFlags.None);
            var player = GetEntity(authoring.Player, TransformUsageFlags.Dynamic);
            var singlePlayer = GetEntity(authoring.SinglePlayer, TransformUsageFlags.Dynamic);

            AddComponent(entity, new PlayerSpawner 
            { 
                Player = player, 
                SinglePlayer = singlePlayer 
            });
        }
    }
}
```

**Step 3: Spawn System**
```csharp
// From: Assets/Scripts/Gameplay/Server/Netcode/ServerInGame.cs (simplified)

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct PlayerSpawnSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<PlayerSpawner>();
        state.RequireForUpdate<SpawnPointElement>();
    }

    public void OnUpdate(ref SystemState state)
    {
        var prefab = SystemAPI.GetSingleton<PlayerSpawner>().Player;
        var spawnPoints = SystemAPI.GetSingletonBuffer<SpawnPointElement>();
        
        var ecb = SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);
        
        foreach (var (netId, entity) in 
            SystemAPI.Query<RefRO<NetworkId>>()
                .WithNone<NetworkStreamInGame>()
                .WithEntityAccess())
        {
            // Pick spawn point
            float3 spawnPos = SelectSpawnPoint(spawnPoints);
            
            // Instantiate prefab
            Entity player = ecb.Instantiate(prefab);
            
            // Configure spawned entity
            ecb.SetComponent(player, new LocalTransform 
            { 
                Position = spawnPos, 
                Rotation = quaternion.identity, 
                Scale = 1f 
            });
            ecb.SetComponent(player, new GhostOwner { NetworkId = netId.ValueRO.Value });
            
            // Mark connection as in-game
            ecb.AddComponent<NetworkStreamInGame>(entity);
            ecb.SetComponent(entity, new CommandTarget { targetEntity = player });
        }
    }
}
```

### Pattern 8: Prefab Pool Pattern

#### What It Is
When you have multiple prefab types (variants), store references in separate entities or buffers for random/weighted selection.

#### Implementation

```csharp
// From: Assets/Scripts/Authoring/Traffic/TrafficConfigAuthoring.cs

// Create an entity for each prefab variant
for (int j = 0; j < authoring.vehiclePrefabs.Count; j++)
{
    Entity vehiclePrefab = CreateAdditionalEntity(TransformUsageFlags.Dynamic);
    var prefabEntity = GetEntity(authoring.vehiclePrefabs[j], TransformUsageFlags.Dynamic);
    
    AddComponent(vehiclePrefab, new VehiclePrefabRef
    {
        VehiclePrefab = prefabEntity,
    });
}

// At runtime, query all prefabs and pick randomly
public void SpawnRandomVehicle(ref SystemState state)
{
    // Collect all available prefabs
    using var prefabs = new NativeList<Entity>(Allocator.Temp);
    foreach (var prefabRef in SystemAPI.Query<RefRO<VehiclePrefabRef>>())
    {
        prefabs.Add(prefabRef.ValueRO.VehiclePrefab);
    }
    
    // Pick random
    int index = random.NextInt(prefabs.Length);
    Entity prefab = prefabs[index];
    
    // Spawn
    ecb.Instantiate(prefab);
}
```

---

## Part 5: Data Organization Patterns

### Pattern 9: Configuration vs State Separation

#### The Principle
Separate **configuration** (set once, never changes) from **state** (changes during gameplay).

#### Implementation

```csharp
// CONFIGURATION: Set during baking, read-only during gameplay
public struct PlayerVehicleSettings : IComponentData
{
    public float Acceleration;        // Doesn't change
    public float MaxSpeed;            // Doesn't change
    public float SteeringSpeed;       // Doesn't change
    public float MaxPitchAngle;       // Doesn't change
}

// STATE: Modified every frame
[GhostComponent]  // Needs network sync
public struct VehicleMovementState : IComponentData
{
    [GhostField] public float PitchRadians;    // Changes constantly
    [GhostField] public float YawRadians;      // Changes constantly
    [GhostField] public float RollRadians;     // Changes constantly
}
```

#### Benefits

1. **Network Efficiency**: Only sync state, not config
2. **Memory Layout**: Config rarely accessed = better cache for state
3. **Clarity**: Clear which data changes and which is fixed
4. **Testing**: Easy to test systems with known config

---

### Pattern 10: Input → Processing → Output Separation

#### The Principle
Organize data flow as: **Input → Processing → Output**

#### Implementation

```csharp
// INPUT: Raw data from hardware/network
public struct PlayerVehicleInput : IInputComponentData
{
    public float2 LookVelocity;  // From mouse/controller
    public float Acceleration;    // From keyboard/controller
    public bool Shoot;            // From button press
}

// PROCESSING: Intermediate state during simulation
public struct VehicleMovementState : IComponentData
{
    public float PitchRadians;
    public float YawRadians;
    public float RollRadians;
    public float2 LastLookVelocity;  // For smoothing
}

// OUTPUT: Results that affect other systems/rendering
public struct VehicleHealth : IComponentData
{
    public float Value;
    public byte IsDead;
}

// The flow:
// Input → MoveJob → MovementState
// MovementState → RotationJob → LocalTransform
// Input (Shoot) → LaserJob → VehicleLaser.DetectedTarget
// LaserJob output → DamageJob → VehicleHealth
```

---

## Part 6: Anti-Patterns

### Anti-Pattern 1: God Component

```csharp
// ❌ BAD: One component does everything
public struct Vehicle : IComponentData
{
    // Health system
    public float Health, MaxHealth, HealthRegen;
    
    // Movement system
    public float Speed, MaxSpeed, Acceleration;
    
    // Weapon system
    public float LaserEnergy, LaserDamage, LaserRange;
    
    // Scoring system
    public int Score, Kills, Deaths;
    
    // Network data
    public int NetworkId, TeamId;
    
    // Visual data
    public float3 LaserStartPos, LaserEndPos;
    public bool ShowLaser;
}

// Problems:
// - Can't query just health without loading everything
// - Single change rebuilds entire archetype
// - Hard to reason about responsibilities
```

```csharp
// ✅ GOOD: Focused components
public struct VehicleHealth : IComponentData { public float Value; }
public struct VehicleMovement : IComponentData { public float Speed; }
public struct VehicleLaser : IComponentData { public float Energy; }
public struct PlayerScore : IComponentData { public int Kills; }

// Benefits:
// - Query exactly what you need
// - Change one aspect without affecting others
// - Clear ownership of data
```

### Anti-Pattern 2: Logic in Components

```csharp
// ❌ BAD: Components with methods
public struct Health : IComponentData
{
    public float Value;
    public float MaxValue;
    
    public void TakeDamage(float amount)
    {
        Value = math.max(0, Value - amount);
    }
    
    public void Heal(float amount)
    {
        Value = math.min(MaxValue, Value + amount);
    }
    
    public bool IsDead => Value <= 0;
}

// Problems:
// - Not Burst compatible (methods)
// - Logic scattered (where's respawn logic?)
// - Hard to extend (what if armor reduces damage?)
```

```csharp
// ✅ GOOD: Pure data components + system logic
public struct VehicleHealth : IComponentData
{
    public float Value;
}

[BurstCompile]
public partial struct DamageSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // All damage logic in one place
        // Can check armor, immunity, etc.
        // Fully Burst compiled
    }
}
```

### Anti-Pattern 3: Circular Dependencies

```csharp
// ❌ BAD: System A depends on B, B depends on A
[UpdateAfter(typeof(SystemB))]
public partial struct SystemA : ISystem { }

[UpdateAfter(typeof(SystemA))]  // Circular!
public partial struct SystemB : ISystem { }
```

```csharp
// ✅ GOOD: Clear data flow
InputSystem → ProcessingSystem → OutputSystem
// Each system depends on previous, no cycles
```

---

## Part 7: Exercises

### Exercise 1: Implement an Aspect
Create a `VehicleCombatAspect` that groups:
- `VehicleHealth` (read-write)
- `VehicleLaser` (read-only)
- `Immunity` (read-only)

Add a property `CanTakeDamage` that returns true if health > 0 and immunity expired.

<details>
<summary>Solution</summary>

```csharp
public readonly partial struct VehicleCombatAspect : IAspect
{
    public readonly Entity Self;
    readonly RefRW<VehicleHealth> m_Health;
    readonly RefRO<VehicleLaser> m_Laser;
    readonly RefRO<Immunity> m_Immunity;
    
    public float Health
    {
        get => m_Health.ValueRO.Value;
        set => m_Health.ValueRW.Value = value;
    }
    
    public bool IsShooting => m_Laser.ValueRO.IsShooting;
    public float LaserEnergy => m_Laser.ValueRO.Energy;
    
    public bool CanTakeDamage => 
        m_Health.ValueRO.Value > 0 && 
        m_Immunity.ValueRO.Counter <= 0;
}
```
</details>

### Exercise 2: Design a Power-up System
Design the component structure for a power-up system with:
- Power-ups as entities in the world
- Different types (health, speed, damage)
- Collection by player contact
- Timed effects

<details>
<summary>Solution</summary>

```csharp
// Power-up entity components
public struct PowerUp : IComponentData
{
    public enum Type { Health, Speed, Damage }
    public Type PowerUpType;
    public float Value;
    public float Duration;  // 0 for instant
}

// Tag for types (optional, for filtering)
public struct HealthPowerUp : IComponentData { }
public struct SpeedPowerUp : IComponentData { }
public struct DamagePowerUp : IComponentData { }

// Active effect on player
public struct SpeedBoostEffect : IComponentData
{
    public float Multiplier;
    public float RemainingTime;
}

public struct DamageBoostEffect : IComponentData
{
    public float Multiplier;
    public float RemainingTime;
}

// Systems:
// 1. CollisionDetectionSystem - detects player/powerup overlap
// 2. PowerUpCollectionSystem - applies effect, destroys powerup
// 3. EffectTickdownSystem - reduces RemainingTime, removes expired
```
</details>

### Exercise 3: Refactor This Code
Refactor this anti-pattern code into proper ECS patterns:

```csharp
// Current (bad) code
public struct Enemy : IComponentData
{
    public float Health, Speed;
    public int State; // 0=Idle, 1=Patrol, 2=Chase
    public Entity Target;
    public float3 PatrolPoint1, PatrolPoint2;
    public float AttackTimer;
}
```

<details>
<summary>Solution</summary>

```csharp
// Health separate (used by damage system)
public struct EnemyHealth : IComponentData
{
    public float Value;
}

// Movement config
public struct EnemyMovement : IComponentData
{
    public float Speed;
}

// State as tag components (only one at a time)
public struct StateIdle : IComponentData { }
public struct StatePatrol : IComponentData { }
public struct StateChase : IComponentData 
{
    public Entity Target;
}

// Patrol data (only needed when patrolling)
public struct PatrolPath : IComponentData
{
    public float3 Point1;
    public float3 Point2;
    public byte CurrentPoint;  // 0 or 1
}

// Attack data (only needed when in chase/attack)
public struct AttackCooldown : IComponentData
{
    public float RemainingTime;
}

// State transitions via adding/removing tags
ecb.RemoveComponent<StateIdle>(entity);
ecb.AddComponent(entity, new StateChase { Target = player });
```
</details>

---

## Summary

### Pattern Quick Reference

| Pattern | Use When | Example |
|---------|----------|---------|
| **Aspect** | Multiple systems need same component group | `PlayerScoreAspect` |
| **Blob Asset** | Large immutable shared data | `RoadSectionBlob` |
| **Buffer** | Variable-length per-entity data | `SpawnPointElement` |
| **Singleton** | One instance of global data | `TrafficConfig` |
| **Tag** | Filtering without data | `TrafficEnabled` |
| **Request/Response** | Deferred operations | `SetPlayerNameRequest` |
| **Spawner** | Entity creation | `PlayerSpawner` |
| **Config/State Separation** | Unchanging vs changing data | Settings vs MovementState |

### Decision Flow

```
Need data access pattern?
├── Multiple systems, same components → Aspect
├── Large shared immutable data → Blob Asset
├── Variable per-entity list → Buffer
└── Single global value → Singleton

Need behavior pattern?
├── Remove after processing → Request/Response
├── Toggle feature → Tag Component
└── Create entities → Spawner

Organizing data?
├── Never changes → Config component
├── Changes often → State component
└── From external source → Input component
```

---

## What's Next

**Next Chapter**: [09 - Clean Code Principles](09_clean_code_principles.md)

We'll explore how SOLID principles and professional coding standards apply to ECS development.
