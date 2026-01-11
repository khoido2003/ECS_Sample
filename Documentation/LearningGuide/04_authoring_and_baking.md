# Chapter 04: Authoring and Baking - Complete Guide

## Overview

This chapter provides comprehensive coverage of Unity's baking system, which converts GameObjects (authoring) into Entities (runtime). We'll explore Baker classes, baking patterns, blob assets, and real examples from Megacity Metro.

> [!IMPORTANT]
> Baking is the bridge between designer-friendly GameObjects and performance-optimized Entities. Understanding this conversion is essential for ECS development.

---

## Part 1: The Baking Pipeline

### GameObjects to Entities

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE BAKING PIPELINE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  EDIT MODE (Authoring)              RUNTIME (Entities)          │
│  ─────────────────────              ─────────────────            │
│                                                                  │
│  ┌─────────────────────┐            ┌─────────────────────┐     │
│  │    SubScene         │            │    Entity World     │     │
│  │  ┌───────────────┐  │  BAKING   │                     │     │
│  │  │  GameObject   │  │  ──────►  │  Entity 1           │     │
│  │  │ + MonoBehaviour│  │           │  + IComponentData   │     │
│  │  │ + Transform   │  │           │  + LocalTransform   │     │
│  │  └───────────────┘  │           │                     │     │
│  └─────────────────────┘            └─────────────────────┘     │
│                                                                  │
│  MonoBehaviour              Baker              IComponentData    │
│  (Designer-friendly)   →    (Conversion)   →   (High-performance)│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### When Baking Happens

1. **Editor**: When SubScene is saved/modified
2. **Build**: During build process
3. **Result**: Serialized entity data (fast load at runtime)

---

## Part 2: Baker Basics

### Authoring Component + Baker

```csharp
// ═══════════════════════════════════════════════════════════════
// AUTHORING COMPONENT (MonoBehaviour)
// ═══════════════════════════════════════════════════════════════

/// <summary>
/// Inspector-visible settings for the player vehicle.
/// Designers interact with this in the editor.
/// </summary>
public class PlayerVehicleControllerAuthoring : MonoBehaviour
{
    [Header("Movement")]
    public float acceleration = 60f;
    public float maxSpeed = 100f;
    public float steeringSpeed = 1.5f;
    
    [Header("Combat")]
    public float laserDamage = 25f;
    public float laserRange = 100f;
    public float laserEnergy = 100f;
    
    [Header("Health")]
    public float maxHealth = 100f;
    public float immunityDuration = 3f;
}


// ═══════════════════════════════════════════════════════════════
// BAKER (Conversion Logic)
// ═══════════════════════════════════════════════════════════════

/// <summary>
/// Converts PlayerVehicleControllerAuthoring to ECS components.
/// </summary>
public class PlayerVehicleControllerBaker : Baker<PlayerVehicleControllerAuthoring>
{
    public override void Bake(PlayerVehicleControllerAuthoring authoring)
    {
        // Get entity for this GameObject
        var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
        
        // Add components with data from authoring
        AddComponent(entity, new PlayerVehicleSettings
        {
            Acceleration = authoring.acceleration,
            MaxSpeed = authoring.maxSpeed,
            SteeringSpeed = authoring.steeringSpeed,
        });
        
        AddComponent(entity, new VehicleLaser
        {
            DamagePerSecond = authoring.laserDamage,
            Range = authoring.laserRange,
            Energy = authoring.laserEnergy,
        });
        
        AddComponent(entity, new VehicleHealth
        {
            Value = authoring.maxHealth,
        });
        
        AddComponent(entity, new Immunity
        {
            Counter = authoring.immunityDuration,
        });
        
        // Add empty components (tags, input, state)
        AddComponent<PlayerVehicleInput>(entity);
        AddComponent<VehicleMovementState>(entity);
        AddComponent<PlayerScore>(entity);
    }
}
```

### TransformUsageFlags

Determines how transform data is baked:

```csharp
// ═══════════════════════════════════════════════════════════════
// TRANSFORM USAGE FLAGS
// ═══════════════════════════════════════════════════════════════

// Dynamic: Position, rotation, scale can change at runtime
var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
// Results in: LocalTransform, LocalToWorld

// Renderable: Has visual representation
var entity = GetEntity(authoring, TransformUsageFlags.Renderable);
// Results in: LocalToWorld for rendering

// None: No transform needed (pure data entity)
var entity = GetEntity(authoring, TransformUsageFlags.None);
// Results in: No transform components

// WorldSpace: Transform is in world space (no parent)
var entity = GetEntity(authoring, TransformUsageFlags.WorldSpace);

// ManualOverride: You'll set transform components manually
var entity = GetEntity(authoring, TransformUsageFlags.ManualOverride);

// Multiple flags can be combined
var entity = GetEntity(authoring, 
    TransformUsageFlags.Dynamic | TransformUsageFlags.Renderable);
```

---

## Part 3: Baker API

### Getting Entities

```csharp
public override void Bake(MyAuthoring authoring)
{
    // ═══════════════════════════════════════════════════════════
    // SELF
    // ═══════════════════════════════════════════════════════════
    
    // Entity for this GameObject
    var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
    
    
    // ═══════════════════════════════════════════════════════════
    // REFERENCED PREFABS
    // ═══════════════════════════════════════════════════════════
    
    // Entity for a prefab reference (becomes ghost prefab)
    if (authoring.playerPrefab != null)
    {
        Entity prefabEntity = GetEntity(authoring.playerPrefab, TransformUsageFlags.Dynamic);
        AddComponent(entity, new PlayerSpawner { Player = prefabEntity });
    }
    
    
    // ═══════════════════════════════════════════════════════════
    // CHILDREN
    // ═══════════════════════════════════════════════════════════
    
    // Get entities for child GameObjects
    var children = GetComponentsInChildren<Transform>();
    foreach (var child in children)
    {
        Entity childEntity = GetEntity(child, TransformUsageFlags.Dynamic);
        // Process children...
    }
}
```

### Adding Components

```csharp
public override void Bake(MyAuthoring authoring)
{
    var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
    
    // ═══════════════════════════════════════════════════════════
    // ADD WITH DATA
    // ═══════════════════════════════════════════════════════════
    
    AddComponent(entity, new VehicleHealth { Value = 100f });
    
    
    // ═══════════════════════════════════════════════════════════
    // ADD EMPTY (TAG OR DEFAULT)
    // ═══════════════════════════════════════════════════════════
    
    AddComponent<TrafficEnabled>(entity);  // Tag component
    AddComponent<PlayerScore>(entity);     // Defaults to zeros
    
    
    // ═══════════════════════════════════════════════════════════
    // ADD BUFFER
    // ═══════════════════════════════════════════════════════════
    
    // Create buffer and populate it
    var buffer = AddBuffer<SpawnPointElement>(entity);
    foreach (var point in authoring.spawnPoints)
    {
        buffer.Add(new SpawnPointElement { Value = point.position });
    }
    
    
    // ═══════════════════════════════════════════════════════════
    // ADD SHARED COMPONENT
    // ═══════════════════════════════════════════════════════════
    
    AddSharedComponent(entity, new SharedRenderMesh 
    { 
        Mesh = authoring.mesh,
        Material = authoring.material 
    });
}
```

### Dependencies

Declare dependencies on other data used during baking:

```csharp
public override void Bake(MyAuthoring authoring)
{
    // ═══════════════════════════════════════════════════════════
    // DEPEND ON COMPONENT
    // ═══════════════════════════════════════════════════════════
    
    // Baker re-runs if this component changes
    DependsOn(authoring.otherComponent);
    
    
    // ═══════════════════════════════════════════════════════════
    // DEPEND ON GAME OBJECT
    // ═══════════════════════════════════════════════════════════
    
    // Baker re-runs if the GameObject changes
    DependsOn(authoring.targetObject);
    
    
    // ═══════════════════════════════════════════════════════════
    // GET AND DEPEND
    // ═══════════════════════════════════════════════════════════
    
    // Combines GetComponent with DependsOn
    var renderer = GetComponent<MeshRenderer>();
    // Automatically depends on the renderer
}
```

---

## Part 4: Real-World Examples

### Example 1: Player Vehicle Baker

```csharp
// From: Assets/Scripts/Authoring/Player/PlayerVehicleControllerAuthoring.cs

public class PlayerVehicleControllerAuthoring : MonoBehaviour
{
    [Header("Movement Settings")]
    [Tooltip("Rate of speed increase when accelerating")]
    public float acceleration = 60f;
    
    [Tooltip("Maximum forward velocity")]
    public float maxSpeed = 100f;
    
    [Tooltip("How fast the vehicle can turn")]
    public float steeringSpeed = 1.5f;
    
    [Header("Visual Feel")]
    public float maxPitchAngle = 30f;
    public float maxRollAngle = 45f;
    public float rollReturnSharpness = 5f;
    public float lookVelocitySharpness = 10f;
    
    [Header("Combat")]
    public float laserDamagePerSecond = 25f;
    public float laserRange = 100f;
    public float laserEnergy = 100f;
    public float autoAimAngle = 5f;
    
    [Header("Health")]
    public float maxHealth = 100f;
    public float immunityDuration = 3f;
}

public class PlayerVehicleControllerBaker : Baker<PlayerVehicleControllerAuthoring>
{
    public override void Bake(PlayerVehicleControllerAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
        
        // Movement configuration
        AddComponent(entity, new PlayerVehicleSettings
        {
            Acceleration = authoring.acceleration,
            MaxSpeed = authoring.maxSpeed,
            MaxPitchAngle = math.radians(authoring.maxPitchAngle),
            MaxRollAngle = math.radians(authoring.maxRollAngle),
            RollReturnSharpness = authoring.rollReturnSharpness,
            LookVelocitySharpness = authoring.lookVelocitySharpness,
            SteeringSpeed = authoring.steeringSpeed,
        });
        
        // Combat configuration
        AddComponent(entity, new VehicleLaser
        {
            DamagePerSecond = authoring.laserDamagePerSecond,
            Range = authoring.laserRange,
            Energy = authoring.laserEnergy,
            AutoAimDegrees = authoring.autoAimAngle,
        });
        
        // Health and immunity
        AddComponent(entity, new VehicleHealth { Value = authoring.maxHealth });
        AddComponent(entity, new Immunity { Counter = authoring.immunityDuration });
        
        // Runtime state (initialized empty)
        AddComponent<PlayerVehicleInput>(entity);
        AddComponent<VehicleMovementState>(entity);
        AddComponent<PlayerScore>(entity);
        
        // Ignored weapon shot buffer (for self/team exclusion)
        AddBuffer<WeaponShotIgnoredEntity>(entity);
    }
}
```

### Example 2: Spawner Baker

```csharp
// From: Assets/Scripts/Authoring/Player/PlayerSpawnerAuthoring.cs

public class PlayerSpawnerAuthoring : MonoBehaviour
{
    [Header("Prefabs")]
    [Tooltip("Prefab to spawn for multiplayer players")]
    public GameObject playerPrefab;
    
    [Tooltip("Prefab for single-player mode")]
    public GameObject singlePlayerPrefab;
}

public class PlayerSpawnerBaker : Baker<PlayerSpawnerAuthoring>
{
    public override void Bake(PlayerSpawnerAuthoring authoring)
    {
        // Use TransformUsageFlags.None - spawner has no position
        var entity = GetEntity(authoring, TransformUsageFlags.None);
        
        // Convert prefab references to Entity references
        AddComponent(entity, new PlayerSpawner
        {
            Player = GetEntity(authoring.playerPrefab, TransformUsageFlags.Dynamic),
            SinglePlayer = GetEntity(authoring.singlePlayerPrefab, TransformUsageFlags.Dynamic),
        });
        
        // Add spawn points buffer from child transforms
        var buffer = AddBuffer<SpawnPointElement>(entity);
        foreach (Transform child in authoring.transform)
        {
            buffer.Add(new SpawnPointElement { Value = child.position });
        }
    }
}
```

### Example 3: Traffic Config Baker

```csharp
// From: Assets/Scripts/Authoring/Traffic/TrafficConfigAuthoring.cs

public class TrafficConfigAuthoring : MonoBehaviour
{
    [Header("Traffic Settings")]
    public float globalCarSpeed = 30f;
    public int maxVehicles = 1000;
    public float spawnInterval = 0.5f;
    
    [Header("Vehicle Prefabs")]
    public GameObject[] vehiclePrefabs;
}

public class TrafficConfigBaker : Baker<TrafficConfigAuthoring>
{
    public override void Bake(TrafficConfigAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.None);
        
        // Singleton config component
        AddComponent(entity, new TrafficConfig
        {
            GlobalCarSpeed = authoring.globalCarSpeed,
            MaxVehicles = authoring.maxVehicles,
            SpawnInterval = authoring.spawnInterval,
        });
        
        // Vehicle prefab references buffer
        var prefabBuffer = AddBuffer<VehiclePrefabRef>(entity);
        foreach (var prefab in authoring.vehiclePrefabs)
        {
            if (prefab != null)
            {
                prefabBuffer.Add(new VehiclePrefabRef 
                { 
                    Value = GetEntity(prefab, TransformUsageFlags.Dynamic) 
                });
            }
        }
        
        // Tag to enable traffic system
        AddComponent<TrafficEnabled>(entity);
    }
}
```

---

## Part 5: Blob Assets

### What Are Blob Assets?

Blob assets are immutable, shared data structures optimized for read-only access:

```
┌─────────────────────────────────────────────────────────────────┐
│                      BLOB ASSETS                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  REGULAR COMPONENT DATA:                                         │
│  ──────────────────────                                         │
│  Entity 1: [SplineData: point0, point1, point2, ...]  ← Copy    │
│  Entity 2: [SplineData: point0, point1, point2, ...]  ← Copy    │
│  Entity 3: [SplineData: point0, point1, point2, ...]  ← Copy    │
│  Memory: 3x the data!                                           │
│                                                                  │
│  BLOB ASSET:                                                     │
│  ──────────                                                      │
│  Blob: [SplineData: point0, point1, point2, ...]    ← ONE copy  │
│                ↑           ↑           ↑                         │
│  Entity 1: [Ref]     Entity 2: [Ref]    Entity 3: [Ref]         │
│  Memory: 1x data + 3 tiny references!                           │
│                                                                  │
│  Benefits:                                                       │
│  • Shared across entities (memory efficient)                    │
│  • Immutable (thread-safe, no sync needed)                      │
│  • Burst-compatible                                             │
│  • Cache-friendly (data is contiguous)                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Creating Blob Assets

```csharp
// ═══════════════════════════════════════════════════════════════
// BLOB DEFINITION
// ═══════════════════════════════════════════════════════════════

/// <summary>
/// Immutable spline data shared by traffic vehicles.
/// </summary>
public struct RoadSplineBlob
{
    public float TotalLength;
    public BlobArray<float3> Points;
    public BlobArray<float> Distances;
}


// ═══════════════════════════════════════════════════════════════
// COMPONENT WITH BLOB REFERENCE
// ═══════════════════════════════════════════════════════════════

public struct RoadSectionBlobRef : IComponentData
{
    public BlobAssetReference<RoadSplineBlob> Blob;
}


// ═══════════════════════════════════════════════════════════════
// BAKER CREATING BLOB
// ═══════════════════════════════════════════════════════════════

public class RoadAuthoring : MonoBehaviour
{
    public Transform[] waypoints;
}

public class RoadBaker : Baker<RoadAuthoring>
{
    public override void Bake(RoadAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.None);
        
        // Create blob builder (temporary allocation)
        var builder = new BlobBuilder(Allocator.Temp);
        
        // Get ref to root of blob
        ref RoadSplineBlob blob = ref builder.ConstructRoot<RoadSplineBlob>();
        
        // Allocate and fill array
        int pointCount = authoring.waypoints.Length;
        var pointsArray = builder.Allocate(ref blob.Points, pointCount);
        var distancesArray = builder.Allocate(ref blob.Distances, pointCount);
        
        float totalLength = 0;
        for (int i = 0; i < pointCount; i++)
        {
            pointsArray[i] = authoring.waypoints[i].position;
            
            if (i > 0)
            {
                totalLength += math.distance(pointsArray[i], pointsArray[i - 1]);
            }
            distancesArray[i] = totalLength;
        }
        blob.TotalLength = totalLength;
        
        // Create immutable reference
        var blobRef = builder.CreateBlobAssetReference<RoadSplineBlob>(Allocator.Persistent);
        
        // Register with baking system (for deduplication)
        AddBlobAsset(ref blobRef, out var hash);
        
        // Add component with blob reference
        AddComponent(entity, new RoadSectionBlobRef { Blob = blobRef });
        
        builder.Dispose();
    }
}
```

### Using Blob Assets at Runtime

```csharp
public void OnUpdate(ref SystemState state)
{
    foreach (var roadRef in SystemAPI.Query<RefRO<RoadSectionBlobRef>>())
    {
        // Access blob data (read-only)
        ref RoadSplineBlob blob = ref roadRef.ValueRO.Blob.Value;
        
        float length = blob.TotalLength;
        int pointCount = blob.Points.Length;
        
        // Iterate points
        for (int i = 0; i < blob.Points.Length; i++)
        {
            float3 point = blob.Points[i];
            float distance = blob.Distances[i];
        }
    }
}
```

---

## Part 6: Baking Patterns

### Pattern 1: Conditional Components

```csharp
public override void Bake(VehicleAuthoring authoring)
{
    var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
    
    // Always add base components
    AddComponent(entity, new VehicleHealth { Value = authoring.health });
    
    // Conditionally add features
    if (authoring.hasShield)
    {
        AddComponent(entity, new Shield { Value = authoring.shieldAmount });
    }
    
    if (authoring.canFly)
    {
        AddComponent(entity, new Flying { MaxAltitude = authoring.maxAltitude });
    }
    
    // Different entity archetype based on features!
}
```

### Pattern 2: Multi-Entity Baking

```csharp
public override void Bake(WeaponAuthoring authoring)
{
    // Main weapon entity
    var weaponEntity = GetEntity(authoring, TransformUsageFlags.Dynamic);
    AddComponent(weaponEntity, new Weapon { Damage = authoring.damage });
    
    // Create additional entities for projectile pool
    for (int i = 0; i < authoring.poolSize; i++)
    {
        var projectileEntity = CreateAdditionalEntity(TransformUsageFlags.Dynamic);
        AddComponent(projectileEntity, new Projectile 
        { 
            Owner = weaponEntity,
            Speed = authoring.projectileSpeed 
        });
        AddComponent<Disabled>(projectileEntity);  // Start inactive
    }
}
```

### Pattern 3: Hierarchy Baking

```csharp
public override void Bake(VehicleAuthoring authoring)
{
    var rootEntity = GetEntity(authoring, TransformUsageFlags.Dynamic);
    
    // Find and process child components
    var weapons = GetComponentsInChildren<WeaponAuthoring>();
    var weaponBuffer = AddBuffer<WeaponSlot>(rootEntity);
    
    foreach (var weapon in weapons)
    {
        // Each weapon gets its own entity
        var weaponEntity = GetEntity(weapon, TransformUsageFlags.Dynamic);
        
        // Store reference in parent's buffer
        weaponBuffer.Add(new WeaponSlot 
        { 
            WeaponEntity = weaponEntity,
            SlotIndex = weapon.slotIndex 
        });
    }
}
```

---

## Part 7: Baking Versions

### BakingVersion Attribute

Ensures baked data stays current when code changes:

```csharp
// From: Assets/Scripts/Authoring/Player/PlayerVehicleControllerAuthoring.cs

/// <summary>
/// Baker version forces re-bake when logic changes.
/// Increment when:
/// - Component layout changes
/// - Baking logic changes
/// - Field mappings change
/// </summary>
[BakingVersion("PlayerVehicle", 3)]  // Increment when baker changes!
public class PlayerVehicleControllerBaker : Baker<PlayerVehicleControllerAuthoring>
{
    public override void Bake(PlayerVehicleControllerAuthoring authoring)
    {
        // ...
    }
}
```

### When to Update Version

| Change | Update Version? |
|--------|-----------------|
| Component field added | ✅ Yes |
| Component field renamed | ✅ Yes |
| Baking logic changed | ✅ Yes |
| Authoring field added (unused) | ❌ No |
| Comments changed | ❌ No |

---

## Part 8: SubScenes

### What Are SubScenes?

SubScenes are Unity scenes that hold content for baking:

```
┌─────────────────────────────────────────────────────────────────┐
│                      SUBSCENE WORKFLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  MAIN SCENE (always loads)                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  • Camera                                                │    │
│  │  • Managers                                              │    │
│  │  • SubScene References                                   │    │
│  └─────────────────────────────────────────────────────────┘    │
│             ↓ references                                         │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  SUBSCENE A: Level Geometry                              │    │
│  │  • Buildings (baked to static entities)                 │    │
│  │  • Roads (baked with blob assets)                       │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  SUBSCENE B: Gameplay Prefabs                            │    │
│  │  • Player prefab (baked to ghost prefab)                │    │
│  │  • Traffic config (baked to singleton)                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### SubScene Loading

```csharp
// SubScene loading is automatic in most cases
// For manual control:

public class SubSceneLoadSystem : SystemBase
{
    protected override void OnUpdate()
    {
        // Check if SubScene is loaded
        foreach (var (sceneRef, entity) in 
            SystemAPI.Query<RefRO<SceneReference>>().WithEntityAccess())
        {
            bool isLoaded = SceneSystem.IsSceneLoaded(World.Unmanaged, entity);
            
            if (!isLoaded && shouldLoad)
            {
                SceneSystem.LoadSceneAsync(World.Unmanaged, entity);
            }
        }
    }
}
```

---

## Summary

### Baker Checklist

- [ ] Use `GetEntity` with appropriate `TransformUsageFlags`
- [ ] Use `AddComponent` for data components
- [ ] Use `AddBuffer` for variable-length data
- [ ] Use `DependsOn` for external dependencies
- [ ] Use `[BakingVersion]` for versioning
- [ ] Create blob assets for shared immutable data

### TransformUsageFlags Quick Reference

| Flag | Use For | Result |
|------|---------|--------|
| `None` | Pure data entities | No transform |
| `Dynamic` | Moving objects | LocalTransform |
| `Renderable` | Visual objects | LocalToWorld |
| `WorldSpace` | Root objects | World-space transform |

### Blob Asset Checklist

- [ ] Define blob struct with `BlobArray` for arrays
- [ ] Use `BlobBuilder` in baker
- [ ] Register with `AddBlobAsset` for deduplication
- [ ] Access with `ref blob.Value` at runtime

---

## Exercises

### Exercise 1: Create a Baker

Design an authoring component and baker for a turret with:
- Health points
- Rotation speed
- Detection range
- Projectile prefab reference

<details>
<summary>Solution</summary>

```csharp
public class TurretAuthoring : MonoBehaviour
{
    public float health = 100f;
    public float rotationSpeed = 90f;
    public float detectionRange = 50f;
    public GameObject projectilePrefab;
}

public class TurretBaker : Baker<TurretAuthoring>
{
    public override void Bake(TurretAuthoring authoring)
    {
        var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
        
        AddComponent(entity, new TurretHealth { Value = authoring.health });
        
        AddComponent(entity, new TurretConfig
        {
            RotationSpeed = math.radians(authoring.rotationSpeed),
            DetectionRange = authoring.detectionRange,
        });
        
        if (authoring.projectilePrefab != null)
        {
            AddComponent(entity, new TurretProjectile
            {
                Prefab = GetEntity(authoring.projectilePrefab, TransformUsageFlags.Dynamic)
            });
        }
        
        // State
        AddComponent<TurretTarget>(entity);
    }
}
```
</details>

---

## What's Next

**Next Chapter**: [05 - Netcode for Entities](05_netcode_for_entities.md)

We'll explore multiplayer networking with Netcode for Entities.
