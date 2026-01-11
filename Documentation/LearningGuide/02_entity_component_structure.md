# Chapter 02: Entity & Component Structure - Complete Guide

## Overview

This chapter provides comprehensive coverage of component design in Unity ECS. We'll explore all component types, design principles, real-world patterns from Megacity Metro, and common mistakes to avoid.

> [!NOTE]
> Good component design is the foundation of a maintainable ECS codebase. Time invested here pays dividends throughout development.

---

## Part 1: Component Types

Unity ECS provides several component interfaces for different use cases:

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPONENT TYPE HIERARCHY                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  IComponentData (Most Common)                                    │
│  ├── Standard components with data fields                       │
│  └── Network-syncable with [GhostField]                         │
│                                                                  │
│  IBufferElementData                                              │
│  ├── Variable-length arrays per entity                          │
│  └── Example: SpawnPointElement[], PlayerConnectedElement[]     │
│                                                                  │
│  ISharedComponentData                                            │
│  ├── Shared value groups entities in same chunk                 │
│  └── Example: SharedRenderMesh (all entities with same mesh)    │
│                                                                  │
│  ICleanupComponentData                                           │
│  ├── Survives entity destruction                                │
│  └── Used for cleanup logic                                     │
│                                                                  │
│  IEnableableComponent                                            │
│  ├── Can be toggled without archetype change                    │
│  └── Filtered from queries when disabled                        │
│                                                                  │
│  Tag Components (Empty IComponentData)                           │
│  ├── No data, just for filtering                                │
│  └── Example: TrafficEnabled, IsLocalPlayer                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 2: IComponentData - Standard Components

### Basic Structure

```csharp
using Unity.Entities;
using Unity.NetCode;

/// <summary>
/// Standard component for vehicle health state.
/// </summary>
public struct VehicleHealth : IComponentData
{
    // Simple value types
    public float Value;
    public float MaxValue;
    
    // Avoid bool - use byte for network compatibility
    public byte IsDead;  // 0 = alive, 1 = dead
    
    // For networking, use GhostField
    [GhostField(Quantization = 1000)]
    public float NetworkedValue;
}
```

### Field Types

| Type | Burst-Safe | Networkable | Notes |
|------|------------|-------------|-------|
| `int`, `float`, `byte` | ✅ | ✅ | Prefer primitives |
| `bool` | ✅ | ❌ | Use `byte` instead |
| `float2/3/4` | ✅ | ✅ | Unity.Mathematics |
| `quaternion` | ✅ | ✅ | Unity.Mathematics |
| `Entity` | ✅ | ⚠️ | Special network handling |
| `FixedString64Bytes` | ✅ | ✅ | Burst-safe strings |
| `string` | ❌ | ❌ | Never use |
| Arrays/Lists | ❌ | ❌ | Use DynamicBuffer |

### Real Examples from Megacity Metro

**Example 1: VehicleHealth**
```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleHealth.cs

/// <summary>
/// Stores vehicle health state for damage and death logic.
/// Network-synchronized for multiplayer consistency.
/// </summary>
public struct VehicleHealth : IComponentData
{
    /// <summary>Current health (0-100).</summary>
    [GhostField(Quantization = 1000)] 
    public float Value;
    
    /// <summary>Death flag (0=alive, 1=dead). Uses byte for network.</summary>
    [GhostField] 
    public byte IsDead;
    
    /// <summary>Direction to attacker for UI damage indicator.</summary>
    [GhostField] 
    public float LookAtEnemyDegrees;
    
    // Internal state (not networked)
    public float _deathTimer;
    public byte _DeathFXState;
}
```

**Example 2: PlayerVehicleSettings**
```csharp
// Configuration component - set once during baking, never changes
public struct PlayerVehicleSettings : IComponentData
{
    // Movement tuning
    public float Acceleration;
    public float MaxSpeed;
    public float SteeringSpeed;
    
    // Physics behavior
    public float RollReturnSharpness;
    public float MaxPitchAngle;
    public float MaxRollAngle;
    
    // Feel tuning
    public float LookVelocitySharpness;
    public float TargetFollowSharpness;
}
```

**Example 3: VehicleMovementState**
```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleMovementState.cs

/// <summary>
/// Mutable state for vehicle rotation. Updated every frame.
/// Contains computed methods for convenience.
/// </summary>
[GhostComponent]  // Mark entire component for replication
public struct VehicleMovementState : IComponentData
{
    // Rotation state (networked for prediction)
    [GhostField] public float PitchRadians;
    [GhostField] public float YawRadians;
    [GhostField] public float RollRadians;
    
    // Smoothing state
    public float2 LastLookVelocity;

    /// <summary>
    /// Calculates the target rotation quaternion from current angles.
    /// </summary>
    /// <remarks>
    /// Computed property is fine - no state change, just calculation.
    /// </remarks>
    public quaternion GetTargetRotation()
    {
        var pitchQuat = quaternion.AxisAngle(math.right(), PitchRadians);
        var yawQuat = quaternion.AxisAngle(math.up(), YawRadians);
        var rollQuat = quaternion.AxisAngle(math.forward(), RollRadians);
        return math.mul(yawQuat, math.mul(pitchQuat, rollQuat));
    }
}
```

---

## Part 3: IBufferElementData - Dynamic Arrays

### When to Use Buffers

Use `IBufferElementData` when you need:
- Variable number of items per entity
- Per-entity lists that grow/shrink
- Collections that don't need sharing

### Buffer Structure

```csharp
// Define element type
public struct SpawnPointElement : IBufferElementData
{
    public float3 Value;
}

// The DynamicBuffer is the actual collection
DynamicBuffer<SpawnPointElement> buffer = EntityManager.GetBuffer<SpawnPointElement>(entity);
```

### Real Examples

**Example 1: Spawn Points**
```csharp
// Simple value buffer
[InternalBufferCapacity(16)]  // Initial capacity (stored inline)
public struct SpawnPointElement : IBufferElementData
{
    public float3 Value;
}

// Usage
var spawnPoints = SystemAPI.GetSingletonBuffer<SpawnPointElement>();
float3 randomPoint = spawnPoints[random.NextInt(spawnPoints.Length)].Value;
```

**Example 2: Player Connection List**
```csharp
// From: Assets/Scripts/Utils/NetcodeExtensions/Components/PlayerName.cs

/// <summary>
/// Tracks all connected players on the server.
/// Used for leaderboard and player management.
/// </summary>
public struct PlayerConnectedElement : IBufferElementData
{
    public FixedString64Bytes Name;       // Player display name
    public FixedString64Bytes UASId;      // Unity Auth Service ID
    public Entity Value;                   // Player entity reference
    public int NetworkID;                  // Network connection ID
}

// Usage
var playerBuffer = SystemAPI.GetSingletonBuffer<PlayerConnectedElement>();
foreach (var player in playerBuffer)
{
    Debug.Log($"Player {player.Name} connected (ID: {player.NetworkID})");
}
```

**Example 3: Ignored Entities for Raycasting**
```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleLaser.cs

/// <summary>
/// Entities to ignore during laser raycasting (e.g., self, team).
/// </summary>
public struct WeaponShotIgnoredEntity : IBufferElementData
{
    public Entity Value;
}

// Usage in raycast job
public void Execute(
    in DynamicBuffer<WeaponShotIgnoredEntity> ignoredEntities,
    ref VehicleLaser laser)
{
    // Check if target should be ignored
    foreach (var ignored in ignoredEntities)
    {
        if (targetEntity == ignored.Value)
            return;  // Skip this target
    }
}
```

### Buffer Operations

```csharp
// ═══════════════════════════════════════════════════════════════
// GETTING BUFFERS
// ═══════════════════════════════════════════════════════════════

// From query
foreach (var buffer in SystemAPI.Query<DynamicBuffer<SpawnPointElement>>())
{
    // Process buffer
}

// From entity
var buffer = SystemAPI.GetBuffer<SpawnPointElement>(entity);

// Singleton buffer
var singletonBuffer = SystemAPI.GetSingletonBuffer<PlayerConnectedElement>();


// ═══════════════════════════════════════════════════════════════
// MODIFYING BUFFERS
// ═══════════════════════════════════════════════════════════════

// Add elements
buffer.Add(new SpawnPointElement { Value = new float3(1, 2, 3) });

// Insert at index
buffer.Insert(0, new SpawnPointElement { Value = float3.zero });

// Remove
buffer.RemoveAt(index);
buffer.RemoveAtSwapBack(index);  // Faster, changes order

// Clear
buffer.Clear();

// Resize
buffer.ResizeUninitialized(10);
buffer.Resize(10, NativeArrayOptions.ClearMemory);


// ═══════════════════════════════════════════════════════════════
// READING BUFFERS
// ═══════════════════════════════════════════════════════════════

// Index access
var element = buffer[0];

// Iteration
foreach (var element in buffer)
{
    // Process
}

// As NativeArray (for jobs)
using var array = buffer.ToNativeArray(Allocator.Temp);
```

### Buffer Capacity

```csharp
// ═══════════════════════════════════════════════════════════════
// INTERNAL VS EXTERNAL CAPACITY
// ═══════════════════════════════════════════════════════════════

// Small capacity: stored inline in chunk (faster)
[InternalBufferCapacity(8)]  // 8 elements inline
public struct SmallBuffer : IBufferElementData
{
    public float Value;
}

// Large capacity: stored in separate heap allocation
[InternalBufferCapacity(128)]  // Can hold 128 inline, more on heap
public struct LargeBuffer : IBufferElementData
{
    public float Value;
}

// If you exceed InternalBufferCapacity, buffer moves to heap
// This is automatic but costly - set capacity appropriately
```

---

## Part 4: Tag Components

### What Are Tags?

Tag components are empty structs used purely for filtering:

```csharp
// No fields - just a marker
public struct TrafficEnabled : IComponentData { }
public struct IsLocalPlayer : IComponentData { }
public struct Simulate : IComponentData { }
public struct Disabled : IComponentData { }
```

### Why Use Tags?

```csharp
// ═══════════════════════════════════════════════════════════════
// PATTERN 1: Feature Toggle
// ═══════════════════════════════════════════════════════════════

// Tag determines if traffic runs
public struct TrafficEnabled : IComponentData { }

// System only processes if tag exists
foreach (var config in 
    SystemAPI.Query<RefRO<TrafficConfig>>()
        .WithAll<TrafficEnabled>())
{
    // Traffic processing
}

// Add/remove to enable/disable
ecb.AddComponent<TrafficEnabled>(configEntity);     // Enable
ecb.RemoveComponent<TrafficEnabled>(configEntity);  // Disable


// ═══════════════════════════════════════════════════════════════
// PATTERN 2: Entity Type Identification
// ═══════════════════════════════════════════════════════════════

public struct Player : IComponentData { }
public struct Enemy : IComponentData { }
public struct NPC : IComponentData { }

// Query specific types
[WithAll(typeof(Player))]
public partial struct PlayerOnlyJob : IJobEntity { }

[WithAll(typeof(Enemy))]
public partial struct EnemyOnlyJob : IJobEntity { }


// ═══════════════════════════════════════════════════════════════
// PATTERN 3: State Flags
// ═══════════════════════════════════════════════════════════════

public struct IsDead : IComponentData { }
public struct IsInvulnerable : IComponentData { }
public struct NameAssigned : IComponentData { }

// State transitions via add/remove
if (health.Value <= 0)
{
    ecb.AddComponent<IsDead>(entity);
    ecb.RemoveComponent<Simulate>(entity);
}
```

### Tag vs Boolean Field

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ ANTI-PATTERN: Boolean in component
// ═══════════════════════════════════════════════════════════════

public struct Vehicle : IComponentData
{
    public bool IsEnabled;  // Must load and check every entity
}

// Query returns ALL vehicles, then checks bool
foreach (var vehicle in SystemAPI.Query<RefRO<Vehicle>>())
{
    if (vehicle.ValueRO.IsEnabled)  // Runtime check
    {
        // Process
    }
}


// ═══════════════════════════════════════════════════════════════
// ✅ PATTERN: Tag component
// ═══════════════════════════════════════════════════════════════

public struct VehicleEnabled : IComponentData { }  // Tag

// Query only returns enabled vehicles (archetype-level filter)
foreach (var vehicle in 
    SystemAPI.Query<RefRO<Vehicle>>()
        .WithAll<VehicleEnabled>())
{
    // Only enabled vehicles here - no runtime check!
}
```

**Performance difference:**
- Boolean: Query matches all entities → filter at runtime
- Tag: Query matches only tagged entities → no load for non-matching

---

## Part 5: Shared Components

### What Are Shared Components?

`ISharedComponentData` groups entities with the same value into the same chunk:

```csharp
public struct SharedRenderMesh : ISharedComponentData
{
    public Mesh Mesh;
    public Material Material;
}

// All entities with same mesh/material are in same chunk
// Great for rendering batching
```

### When to Use

| Use Shared Component | Don't Use |
|---------------------|-----------|
| Few unique values | Many unique values |
| Values rarely change | Values change often |
| Grouping matters | Grouping not needed |

### Caution

Changing a shared component value causes entity to **move chunks**:

```csharp
// ⚠️ Expensive: Entity moves to new chunk
EntityManager.SetSharedComponent(entity, new SharedRenderMesh { /* different */ });
```

---

## Part 6: Enableable Components

### What Are Enableable Components?

Components that implement `IEnableableComponent` can be toggled without archetype change:

```csharp
public struct OptionalFeature : IComponentData, IEnableableComponent
{
    public float Value;
}

// Toggle without structural change
SystemAPI.SetComponentEnabled<OptionalFeature>(entity, false);

// Query respects enabled state
foreach (var feature in SystemAPI.Query<RefRO<OptionalFeature>>())
{
    // Only enabled components
}

// Query all (enabled and disabled)
foreach (var (feature, entity) in 
    SystemAPI.Query<RefRO<OptionalFeature>>()
        .WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)
        .WithEntityAccess())
{
    bool isEnabled = SystemAPI.IsComponentEnabled<OptionalFeature>(entity);
}
```

### When to Use

- When you need frequent enable/disable without chunk movement
- For temporary states (stunned, frozen, buffed)
- When the component should remain (for data preservation)

---

## Part 7: Component Design Principles

### Principle 1: Single Responsibility

Each component should represent **one concept**:

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Multi-purpose component
// ═══════════════════════════════════════════════════════════════

public struct Vehicle : IComponentData
{
    // Health concern
    public float Health;
    public float MaxHealth;
    
    // Movement concern
    public float Speed;
    public float MaxSpeed;
    
    // Combat concern  
    public float Damage;
    public float AttackRange;
}


// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Single responsibility
// ═══════════════════════════════════════════════════════════════

public struct VehicleHealth : IComponentData
{
    public float Value;
    public float MaxValue;
}

public struct VehicleMovement : IComponentData
{
    public float Speed;
    public float MaxSpeed;
}

public struct VehicleCombat : IComponentData
{
    public float Damage;
    public float Range;
}
```

### Principle 2: Configuration vs State Separation

Separate **unchanging configuration** from **mutable state**:

```csharp
// ═══════════════════════════════════════════════════════════════
// CONFIGURATION: Set during baking, never modified at runtime
// ═══════════════════════════════════════════════════════════════

/// <summary>
/// Vehicle settings configured during baking. Read-only at runtime.
/// </summary>
public struct PlayerVehicleSettings : IComponentData
{
    public float Acceleration;     // Never changes during play
    public float MaxSpeed;         // Never changes during play
    public float SteeringSpeed;    // Never changes during play
}


// ═══════════════════════════════════════════════════════════════
// STATE: Modified every frame during gameplay
// ═══════════════════════════════════════════════════════════════

/// <summary>
/// Vehicle movement state. Updated every frame.
/// </summary>
[GhostComponent]
public struct VehicleMovementState : IComponentData
{
    [GhostField] public float PitchRadians;   // Changes constantly
    [GhostField] public float YawRadians;     // Changes constantly
    [GhostField] public float RollRadians;    // Changes constantly
}
```

**Benefits:**
- Only state needs network sync (smaller packets)
- Systems can skip loading config when only reading state
- Clear which data is mutable

### Principle 3: Minimal Size

Smaller components = more entities per chunk = better cache performance:

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Bloated component
// ═══════════════════════════════════════════════════════════════

public struct PlayerData : IComponentData
{
    public FixedString512Bytes Bio;      // 512 bytes!
    public float3 Position;               // 12 bytes
    public float Health;                  // 4 bytes
    // Total: ~530 bytes per entity
    // Entities per chunk: 16384 / 530 ≈ 30 entities
}


// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Lean components
// ═══════════════════════════════════════════════════════════════

public struct PlayerHealth : IComponentData
{
    public float Value;  // 4 bytes
}
// Entities per chunk: 16384 / 4 ≈ 4000+ entities

// Put large data in blobs (shared) or separate rare-access components
public struct PlayerProfile : IComponentData
{
    public BlobAssetReference<PlayerBioBlob> Bio;  // 8 bytes (pointer)
}
```

### Principle 4: Network Awareness

Design for network from the start:

```csharp
// ═══════════════════════════════════════════════════════════════
// NETWORKED: These sync across network
// ═══════════════════════════════════════════════════════════════

public struct VehicleHealth : IComponentData
{
    [GhostField(Quantization = 1000)]  // 3 decimal places
    public float Value;
    
    [GhostField]  // Default quantization
    public byte IsDead;  // Must use byte, not bool!
}


// ═══════════════════════════════════════════════════════════════
// LOCAL-ONLY: Never synced
// ═══════════════════════════════════════════════════════════════

public struct VehicleVisuals : IComponentData
{
    public float TrailIntensity;     // Client visual only
    public float EngineSoundVolume;  // Client audio only
}
```

---

## Part 8: Input Components

### IInputComponentData

For player input that needs network prediction:

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/Input/PlayerVehicleInput.cs

/// <summary>
/// Player input synchronized for network prediction.
/// Client sends to server, used on both for prediction.
/// </summary>
public struct PlayerVehicleInput : IInputComponentData
{
    public float2 LookVelocity;   // Mouse/stick movement
    public float Acceleration;    // Gas/brake input
    public bool Shoot;            // Fire button
}
```

### Control Settings

User-configurable settings (not per-input):

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/Input/ControlSettings.cs

public struct ControlSettings : IComponentData
{
    public float MouseSensitivity;
    public bool InvertPitch;
    public bool UseAutoAim;
}
```

---

## Part 9: Aspects

### Grouping Related Components

Aspects provide convenient access to related components:

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/PlayerScoreAspect.cs

/// <summary>
/// Groups player scoring data for convenient access.
/// Encapsulates the complexity of multi-component access.
/// </summary>
public readonly partial struct PlayerScoreAspect : IAspect
{
    // The entity this aspect wraps
    public readonly Entity Self;
    
    // Component references (private, exposed via properties)
    readonly RefRW<PlayerScore> m_Value;
    readonly RefRO<PlayerPlatform> m_Platform;
    readonly RefRO<PlayerName> m_Name;
    readonly RefRO<GhostOwner> m_GhostOwnerComponent;

    // ═══════════════════════════════════════════════════════════
    // READ PROPERTIES
    // ═══════════════════════════════════════════════════════════
    
    public int Platform => m_Platform.ValueRO.Value;
    public int Kills => m_Value.ValueRO.Kills;
    public FixedString64Bytes Name => m_Name.ValueRO.Name;
    public int Value => (int)math.trunc(m_Value.ValueRO.Value / 10f);
    public int NetworkId => m_GhostOwnerComponent.ValueRO.NetworkId;

    // ═══════════════════════════════════════════════════════════
    // WRITE METHODS
    // ═══════════════════════════════════════════════════════════
    
    public void SetIsLocalPlayer(ref Entity localPlayerRefEntity)
    {
        m_Value.ValueRW.IsLocalPlayer = Self.Equals(localPlayerRefEntity);
    }
    
    public void AddScore(float points)
    {
        m_Value.ValueRW.Value += points;
    }
    
    public void AddKill()
    {
        m_Value.ValueRW.Kills += 1;
    }
}

// Usage
foreach (var player in SystemAPI.Query<PlayerScoreAspect>())
{
    if (player.Kills > 10)
    {
        player.AddScore(100);  // Clean API
    }
}
```

### When to Use Aspects

| Use Aspects | Use Raw Components |
|-------------|-------------------|
| Multiple systems use same combo | Single system |
| Want encapsulated API | Maximum performance |
| Group has computed properties | Simple data access |
| Reusing across codebase | One-off access |

---

## Part 10: Anti-Patterns

### Anti-Pattern 1: Logic in Components

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Methods that change state
// ═══════════════════════════════════════════════════════════════

public struct Health : IComponentData
{
    public float Value;
    
    public void TakeDamage(float amount)
    {
        Value -= amount;  // State change in component!
    }
    
    public void Heal(float amount)
    {
        Value = math.min(Value + amount, 100f);
    }
}

// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Data only, logic in systems
// ═══════════════════════════════════════════════════════════════

public struct VehicleHealth : IComponentData
{
    public float Value;
    
    // Computed properties are OK (no state change)
    public bool IsDead => Value <= 0;
}

// Logic in system
public partial struct DamageSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
        {
            health.ValueRW.Value -= damageAmount;
        }
    }
}
```

### Anti-Pattern 2: Managed Types

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Managed types (not Burst-compatible)
// ═══════════════════════════════════════════════════════════════

public struct BrokenComponent : IComponentData
{
    public string Name;          // ❌ Managed type
    public List<float> Values;   // ❌ Managed type
    public object Reference;     // ❌ Managed type
}

// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Value types only
// ═══════════════════════════════════════════════════════════════

public struct CorrectComponent : IComponentData
{
    public FixedString64Bytes Name;  // ✅ Blittable
    // Use DynamicBuffer for lists
}
```

### Anti-Pattern 3: Inheritance Thinking

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Trying to use inheritance
// ═══════════════════════════════════════════════════════════════

// Can't inherit components!
public struct FlyingEnemy : Enemy { }  // Compile error


// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Composition with components
// ═══════════════════════════════════════════════════════════════

// Base entity: [EnemyHealth, EnemyAI, LocalTransform]
// Flying enemy: [EnemyHealth, EnemyAI, LocalTransform, Flying]
// Swimming enemy: [EnemyHealth, EnemyAI, LocalTransform, Swimming]
// Both: [EnemyHealth, EnemyAI, LocalTransform, Flying, Swimming]

public struct Flying : IComponentData
{
    public float Altitude;
    public float MaxAltitude;
}

public struct Swimming : IComponentData
{
    public float Depth;
    public float MaxDepth;
}
```

---

## Summary

### Component Type Quick Reference

| Type | Use Case | Example |
|------|----------|---------|
| `IComponentData` | Standard data | `VehicleHealth` |
| `IBufferElementData` | Variable-length list | `SpawnPointElement` |
| Tag (empty) | Filtering | `TrafficEnabled` |
| `ISharedComponentData` | Grouping | `SharedRenderMesh` |
| `IEnableableComponent` | Toggle without move | `Stunned` |
| `IInputComponentData` | Predicted input | `PlayerVehicleInput` |

### Design Checklist

- [ ] Single responsibility per component
- [ ] Separate config from state
- [ ] Minimal component size
- [ ] Network-aware field types (`byte` not `bool`)
- [ ] Use tags for filtering
- [ ] Use buffers for lists
- [ ] No managed types
- [ ] No logic in components

---

## Exercises

### Exercise 1: Refactor This Component

```csharp
public struct Enemy : IComponentData
{
    public string Name;
    public float Health;
    public bool IsAlive;
    public float Speed;
    public List<Entity> Targets;
    public void TakeDamage(float d) { Health -= d; }
}
```

<details>
<summary>Solution</summary>

```csharp
// Separate components by responsibility
public struct EnemyHealth : IComponentData
{
    public float Value;
}

public struct EnemyMovement : IComponentData
{
    public float Speed;
}

public struct EnemyName : IComponentData
{
    public FixedString64Bytes Value;
}

// Use tag instead of boolean
public struct Dead : IComponentData { }

// Use buffer for targets
public struct EnemyTarget : IBufferElementData
{
    public Entity Value;
}

// Logic moved to system
public partial struct DamageSystem : ISystem { }
```
</details>

### Exercise 2: Design Components for Inventory
Design components for an inventory system with:
- Items that stack
- Equipment slots (weapon, armor, accessory)
- Weight limit

---

## What's Next

**Next Chapter**: [03 - Systems and Jobs](03_systems_and_jobs.md)

We'll explore how to process entities efficiently with systems, jobs, and Burst compilation.
