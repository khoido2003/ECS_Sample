# Chapter 13: Traffic System Deep Dive

## Overview

This chapter explores the NPC traffic system that populates Megacity Metro with thousands of AI-controlled vehicles following spline-based paths.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      TRAFFIC SYSTEM                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │   ROAD SETUP    │───▶│    SPAWNING     │───▶│  MOVEMENT   │ │
│  │   (Baking)      │    │   (Runtime)     │    │  (Runtime)  │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
│                                                                  │
│  Unity Splines ──▶ RoadSectionBlob ──▶ VehiclePathing           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Traffic Components

### TrafficConfig (Singleton)

```csharp
// From: Assets/Scripts/Components/Gameplay/Traffic/TrafficComponents.cs

public struct TrafficConfig : IComponentData
{
    public float GlobalCarSpeed;           // Speed multiplier
    public int MaxVehiclesPerRoad;         // Per-road limit
    public int MaxVehiclesTotal;           // Global limit (10000)
    public float LaneOffsetScale;          // Lane width
    public float BankingMax;               // Max banking angle
    public float MinDistanceBetweenVehicles;  // Min spacing
    public float MaxDistanceBetweenVehicles;  // Max spacing
}

// Tag component
public struct TrafficEnabled : IComponentData { }
```

### Road Components

```csharp
// Road definition
public struct Road : IComponentData { }

// Reference to blob asset with road sections
public struct RoadSectionBlobRef : IComponentData
{
    public BlobAssetReference<RoadSectionBlob> Data;
}

// Blob containing all road sections
public struct RoadSectionBlob
{
    public BlobArray<RoadSection> RoadSections;
}

// Individual road section (Bezier curve)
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

### Vehicle Components

```csharp
// Vehicle prefab reference
public struct VehiclePrefabRef : IComponentData
{
    public Entity VehiclePrefab;
}

// Vehicle path state
public struct VehiclePathing : IComponentData
{
    public int RoadIndex;      // Which road
    public int LaneIndex;      // Which lane
    public float Speed;        // Current speed
    public float Progress;     // 0-1 along current section
    public float YOffset;      // Vertical offset
}

// Spawner component
public struct Spawner : IComponentData
{
    public Entity RoadEntity;
    public int SpawnedCount;
    public float TimeSinceSpawn;
}
```

### Traffic Constants

```csharp
public static class VehicleConstants
{
    public const float VehicleLength = 3.5f;
    public const float VehicleWidth = 1.95f;
    public const float VehicleHeight = 2.0f;
    public const float VehicleBuffer = 0.5f;
    public const float SpeedVariation = 0.15f;
    public const int NumLanes = 4;
}
```

---

## Road Setup (Baking)

### RoadAuthoring

```csharp
public class RoadAuthoring : MonoBehaviour
{
    public SplineContainer Spline;  // Unity Splines
    public float Width = 10f;
    public float Height = 5f;
    public float MinSpeed = 20f;
    public float MaxSpeed = 40f;

    public class RoadBaker : Baker<RoadAuthoring>
    {
        public override void Bake(RoadAuthoring authoring)
        {
            var entity = GetEntity(authoring, TransformUsageFlags.Dynamic);
            
            // Add road marker
            AddComponent<Road>(entity);
            
            // Create blob asset from spline
            var blobRef = CreateRoadSectionBlob(authoring);
            AddComponent(entity, new RoadSectionBlobRef { Data = blobRef });
            
            // Add spawner for this road
            AddComponent(entity, new Spawner 
            { 
                RoadEntity = entity 
            });
        }
        
        private BlobAssetReference<RoadSectionBlob> CreateRoadSectionBlob(
            RoadAuthoring authoring)
        {
            var spline = authoring.Spline.Spline;
            int knotCount = spline.Count;
            
            using var builder = new BlobBuilder(Allocator.Temp);
            ref var root = ref builder.ConstructRoot<RoadSectionBlob>();
            var sections = builder.Allocate(ref root.RoadSections, knotCount);
            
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
                    
                    // Cubic Bezier from spline
                    p0 = knot.Position,
                    p1 = knot.Position + knot.TangentOut,
                    p2 = nextKnot.Position + nextKnot.TangentIn,
                    p3 = nextKnot.Position,
                    
                    arcLength = CalculateArcLength(knot, nextKnot),
                    linkNext = (i + 1) % knotCount
                };
            }
            
            return builder.CreateBlobAssetReference<RoadSectionBlob>(
                Allocator.Persistent);
        }
    }
}
```

### TrafficConfigAuthoring

```csharp
// From: Assets/Scripts/Authoring/Traffic/TrafficConfigAuthoring.cs

public class TrafficConfigAuthoring : MonoBehaviour
{
    public bool enableTraffic = true;
    public float globalCarSpeed = 1.0f;
    public int maxVehiclesPerRoad = 1000;
    public int maxVehiclesTotal = 10000;
    public float laneOffsetScale = 4;
    public float bankingMax = 0.3f;
    public float minDistanceBetweenVehicles = 30;
    public float maxDistanceBetweenVehicles = 200;
    public List<GameObject> vehiclePrefabs;

    public class Baker : Baker<TrafficConfigAuthoring>
    {
        public override void Bake(TrafficConfigAuthoring authoring)
        {
            // Create prefab reference entities
            for (int j = 0; j < authoring.vehiclePrefabs.Count; j++)
            {
                Entity vehiclePrefab = CreateAdditionalEntity(TransformUsageFlags.Dynamic);
                var prefabEntity = GetEntity(authoring.vehiclePrefabs[j], TransformUsageFlags.Dynamic);
                
                AddComponent(vehiclePrefab, new VehiclePrefabRef
                {
                    VehiclePrefab = prefabEntity,
                });
            }

            // Main config entity
            var entity = GetEntity(authoring.gameObject, TransformUsageFlags.Dynamic);
            
            AddComponent(entity, new TrafficConfig
            {
                GlobalCarSpeed = authoring.globalCarSpeed,
                MaxVehiclesPerRoad = authoring.maxVehiclesPerRoad,
                MaxVehiclesTotal = authoring.maxVehiclesTotal,
                // ... other fields
            });

            // Conditional enable
            if (authoring.enableTraffic)
            {
                AddComponent<TrafficEnabled>(entity);
            }
        }
    }
}
```

---

## Spawning System

### TrafficSpawnerSystem

```csharp
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation | 
                   WorldSystemFilterFlags.LocalSimulation)]
public partial struct TrafficSpawnerSystem : ISystem
{
    private NativeList<Entity> m_VehiclePrefabs;

    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<TrafficConfig>();
        state.RequireForUpdate<TrafficEnabled>();
        m_VehiclePrefabs = new NativeList<Entity>(Allocator.Persistent);
    }

    public void OnUpdate(ref SystemState state)
    {
        var config = SystemAPI.GetSingleton<TrafficConfig>();
        
        // Collect available prefabs
        m_VehiclePrefabs.Clear();
        foreach (var prefabRef in SystemAPI.Query<RefRO<VehiclePrefabRef>>())
        {
            m_VehiclePrefabs.Add(prefabRef.ValueRO.VehiclePrefab);
        }
        
        if (m_VehiclePrefabs.Length == 0) return;
        
        var ecb = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
            .CreateCommandBuffer(state.WorldUnmanaged);
        
        // Spawn on each road
        foreach (var (spawner, roadBlobRef, entity) in 
            SystemAPI.Query<RefRW<Spawner>, RefRO<RoadSectionBlobRef>>()
                .WithEntityAccess())
        {
            ref var blob = ref roadBlobRef.ValueRO.Data.Value;
            
            // Check limits
            if (spawner.ValueRO.SpawnedCount >= config.MaxVehiclesPerRoad)
                continue;
            
            // Spawn interval
            spawner.ValueRW.TimeSinceSpawn += SystemAPI.Time.DeltaTime;
            if (spawner.ValueRO.TimeSinceSpawn < 0.1f)  // 10 per second max
                continue;
            
            // Random prefab
            int prefabIndex = random.NextInt(m_VehiclePrefabs.Length);
            Entity prefab = m_VehiclePrefabs[prefabIndex];
            
            // Create vehicle
            Entity vehicle = ecb.Instantiate(prefab);
            
            // Set initial position
            ref var firstSection = ref blob.RoadSections[0];
            float3 startPos = firstSection.p0;
            int lane = random.NextInt(VehicleConstants.NumLanes);
            
            ecb.SetComponent(vehicle, new VehiclePathing
            {
                RoadIndex = 0,
                LaneIndex = lane,
                Speed = random.NextFloat(firstSection.minSpeed, firstSection.maxSpeed),
                Progress = 0f
            });
            
            ecb.SetComponent(vehicle, LocalTransform.FromPosition(startPos));
            
            spawner.ValueRW.SpawnedCount++;
            spawner.ValueRW.TimeSinceSpawn = 0;
        }
    }
}
```

---

## Movement System

### TrafficMovementSystem

```csharp
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation | 
                   WorldSystemFilterFlags.LocalSimulation)]
public partial struct TrafficMovementSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        var config = SystemAPI.GetSingleton<TrafficConfig>();
        
        var job = new TrafficMoveJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime,
            GlobalSpeed = config.GlobalCarSpeed,
            LaneOffset = config.LaneOffsetScale,
            BankingMax = config.BankingMax
        };
        
        state.Dependency = job.ScheduleParallel(state.Dependency);
    }
}

[BurstCompile]
public partial struct TrafficMoveJob : IJobEntity
{
    public float DeltaTime;
    public float GlobalSpeed;
    public float LaneOffset;
    public float BankingMax;

    public void Execute(
        ref VehiclePathing pathing,
        ref LocalTransform transform,
        in RoadSectionBlobRef roadBlobRef)
    {
        ref var blob = ref roadBlobRef.Data.Value;
        ref var section = ref blob.RoadSections[pathing.RoadIndex];
        
        // Advance along path
        float distance = pathing.Speed * GlobalSpeed * DeltaTime;
        pathing.Progress += distance / section.arcLength;
        
        // Move to next section if needed
        if (pathing.Progress >= 1f)
        {
            pathing.Progress -= 1f;
            pathing.RoadIndex = section.linkNext;
            
            if (pathing.RoadIndex < 0)
            {
                // End of road - loop to start
                pathing.RoadIndex = 0;
            }
        }
        
        // Calculate position on Bezier curve
        float t = pathing.Progress;
        float3 position = CatmullRom.Evaluate(
            section.p0, section.p1, section.p2, section.p3, t);
        
        // Calculate tangent for rotation
        float3 tangent = CatmullRom.EvaluateTangent(
            section.p0, section.p1, section.p2, section.p3, t);
        tangent = math.normalize(tangent);
        
        // Lane offset (perpendicular to tangent)
        float3 right = math.cross(math.up(), tangent);
        float lanePosition = (pathing.LaneIndex - 1.5f) * LaneOffset;
        position += right * lanePosition;
        
        // Height offset
        position.y += pathing.YOffset;
        
        // Apply transform
        transform.Position = position;
        transform.Rotation = quaternion.LookRotation(tangent, math.up());
    }
}
```

---

## Bezier Curve Mathematics

### CatmullRom Utilities

```csharp
public static class CatmullRom
{
    // Evaluate position on cubic Bezier
    public static float3 Evaluate(float3 p0, float3 p1, float3 p2, float3 p3, float t)
    {
        float t2 = t * t;
        float t3 = t2 * t;
        float mt = 1f - t;
        float mt2 = mt * mt;
        float mt3 = mt2 * mt;
        
        return p0 * mt3 + 
               p1 * 3f * mt2 * t + 
               p2 * 3f * mt * t2 + 
               p3 * t3;
    }
    
    // Evaluate tangent (derivative)
    public static float3 EvaluateTangent(float3 p0, float3 p1, float3 p2, float3 p3, float t)
    {
        float t2 = t * t;
        float mt = 1f - t;
        float mt2 = mt * mt;
        
        return (p1 - p0) * 3f * mt2 +
               (p2 - p1) * 6f * mt * t +
               (p3 - p2) * 3f * t2;
    }
    
    // Estimate arc length (for speed calculation)
    public static float EstimateArcLength(float3 p0, float3 p1, float3 p2, float3 p3, int samples = 10)
    {
        float length = 0f;
        float3 prev = p0;
        
        for (int i = 1; i <= samples; i++)
        {
            float t = (float)i / samples;
            float3 current = Evaluate(p0, p1, p2, p3, t);
            length += math.distance(prev, current);
            prev = current;
        }
        
        return length;
    }
}
```

---

## Performance Considerations

### Why Traffic Works at Scale

1. **Blob Assets**: Road data shared across all vehicles
2. **Simple Physics**: No collision - just path following
3. **Parallel Jobs**: Each vehicle independent
4. **Client-Side Only Visuals**: Server doesn't render

### Optimization Techniques

```csharp
// Use in for read-only access
public void Execute(
    ref VehiclePathing pathing,
    in RoadSectionBlobRef roadBlobRef)  // in = ReadOnly
{
    ref var blob = ref roadBlobRef.Data.Value;  // No copy
}

// Burst-compatible math
float3 position = CatmullRom.Evaluate(...);  // SIMD optimized

// Parallel scheduling
state.Dependency = job.ScheduleParallel(state.Dependency);  // Uses all cores
```

---

## Traffic Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                      BAKING PHASE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Unity Spline ──▶ RoadBaker ──▶ RoadSectionBlob                 │
│                                    │                             │
│                       ┌────────────┴────────────┐               │
│                       ▼                         ▼               │
│              BlobArray<RoadSection>      Spawner Component      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      RUNTIME PHASE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  TrafficSpawnerSystem                                           │
│  ├── Check vehicle limits                                       │
│  ├── Select random prefab                                       │
│  ├── Instantiate vehicle                                        │
│  └── Initialize VehiclePathing                                  │
│                                                                  │
│  TrafficMovementSystem                                          │
│  ├── Advance Progress by Speed × DeltaTime                      │
│  ├── Evaluate Bezier for position                               │
│  ├── Calculate tangent for rotation                             │
│  └── Apply lane offset                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Summary

### Key Components

| Component | Purpose |
|-----------|---------|
| `TrafficConfig` | Global settings singleton |
| `Road` | Marks road entities |
| `RoadSectionBlobRef` | Reference to path data |
| `VehiclePathing` | Vehicle position on path |
| `Spawner` | Spawns vehicles on road |

### Key Systems

| System | Purpose |
|--------|---------|
| `TrafficSpawnerSystem` | Creates traffic vehicles |
| `TrafficMovementSystem` | Moves vehicles along paths |

### Performance Features

- Blob assets for shared data
- No physics simulation
- Parallel job execution
- Simple path following

---

## Exercises

### Exercise 1: Lane Changes
Design a system for vehicles to change lanes:
- What triggers a lane change?
- How to animate the transition?
- How to check lane availability?

### Exercise 2: Traffic Lights
Design traffic light intersections:
- Components needed?
- How to stop/start traffic?
- Timing system?

### Exercise 3: Collision Avoidance
Design simple collision avoidance:
- Speed adjustment when too close?
- How to query nearby vehicles efficiently?

---

## What's Next

**Next Chapter**: [14 - Unity Gaming Services](14_unity_gaming_services.md)

We'll explore the UGS integration for matchmaking and multiplayer services.
