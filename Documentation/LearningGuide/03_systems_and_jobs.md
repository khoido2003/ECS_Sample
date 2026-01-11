# Chapter 03: Systems and Jobs - Complete Guide

## Overview

This chapter provides comprehensive coverage of systems and jobs in Unity ECS. We'll explore system types, job interfaces, scheduling patterns, and how to write efficient, parallel code that leverages modern multi-core CPUs.

> [!IMPORTANT]
> Systems contain *behavior*, Jobs contain *work*. Understanding when to use each, and how to schedule them efficiently, is key to ECS performance.

---

## Part 1: Understanding Systems

### What is a System?

A **System** is code that processes entities. It contains no persistent data of its own—it transforms data stored in components.

```
┌─────────────────────────────────────────────────────────────────┐
│                   SYSTEM RESPONSIBILITY                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SYSTEMS DO:                           SYSTEMS DON'T:           │
│  ────────────                          ───────────────          │
│  • Query for entities                  • Store game state       │
│  • Read component data                 • Own any entities       │
│  • Write component data                • Have fields (usually)  │
│  • Schedule jobs                       • Persist between frames │
│  • Create/destroy entities via ECB                              │
│                                                                  │
│  Think of systems as VERBS:                                     │
│  "Move", "Shoot", "Damage", "Spawn"                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### System Types

| Type | Struct/Class | Burst | Recommended |
|------|--------------|-------|-------------|
| **ISystem** | struct | ✅ Full support | ✅ Modern choice |
| **SystemBase** | class | ⚠️ OnUpdate only | Legacy |

```csharp
// ═══════════════════════════════════════════════════════════════
// ISystem (RECOMMENDED)
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public partial struct ModernSystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state) 
    { 
        // Called once when system is created
    }
    
    [BurstCompile]
    public void OnUpdate(ref SystemState state) 
    { 
        // Called every frame (if requirements met)
    }
    
    [BurstCompile]
    public void OnDestroy(ref SystemState state) 
    { 
        // Called when system is destroyed
    }
}


// ═══════════════════════════════════════════════════════════════
// SystemBase (LEGACY - avoid in new code)
// ═══════════════════════════════════════════════════════════════

public partial class LegacySystem : SystemBase
{
    protected override void OnCreate() { }
    
    protected override void OnUpdate() 
    { 
        // Can use managed code, but limited Burst
    }
    
    protected override void OnDestroy() { }
}
```

---

## Part 2: System Lifecycle

### OnCreate

Called once when the system is first created:

```csharp
public void OnCreate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════════════
    // REQUIRE COMPONENTS
    // ═══════════════════════════════════════════════════════════
    
    // System won't update until these exist
    state.RequireForUpdate<TrafficConfig>();      // Need singleton
    state.RequireForUpdate<TrafficEnabled>();     // Need tag
    state.RequireForUpdate<VehicleHealth>();      // Need any entity with this
    
    
    // ═══════════════════════════════════════════════════════════
    // CUSTOM QUERIES
    // ═══════════════════════════════════════════════════════════
    
    // Build complex query to require
    var query = SystemAPI.QueryBuilder()
        .WithAll<VehicleHealth, Simulate>()
        .WithNone<Disabled>()
        .Build();
    state.RequireForUpdate(query);
    
    
    // ═══════════════════════════════════════════════════════════
    // ALLOCATE PERSISTENT DATA
    // ═══════════════════════════════════════════════════════════
    
    // Rarely needed, but possible
    // m_PersistentData = new NativeList<float3>(100, Allocator.Persistent);
}
```

### OnUpdate

Called every frame (if requirements are met):

```csharp
[BurstCompile]
public void OnUpdate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════════════
    // GET COMMON DATA
    // ═══════════════════════════════════════════════════════════
    
    float deltaTime = SystemAPI.Time.DeltaTime;
    var netTime = SystemAPI.GetSingleton<NetworkTime>();
    
    
    // ═══════════════════════════════════════════════════════════
    // ITERATE DIRECTLY (Simple cases)
    // ═══════════════════════════════════════════════════════════
    
    foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
    {
        health.ValueRW.Value -= deltaTime;
    }
    
    
    // ═══════════════════════════════════════════════════════════
    // SCHEDULE JOBS (Complex/parallel cases)
    // ═══════════════════════════════════════════════════════════
    
    state.Dependency = new MoveJob
    {
        DeltaTime = deltaTime
    }.ScheduleParallel(state.Dependency);
}
```

### OnDestroy

Called when system is destroyed (rare):

```csharp
public void OnDestroy(ref SystemState state)
{
    // Dispose any persistent allocations
    if (m_PersistentData.IsCreated)
    {
        m_PersistentData.Dispose();
    }
}
```

---

## Part 3: System Ordering

### Update Groups

Systems run in groups, in a specific order:

```
┌─────────────────────────────────────────────────────────────────┐
│                   DEFAULT SYSTEM GROUPS                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  BeginInitializationEntityCommandBufferSystem                   │
│  ├── InitializationSystemGroup ◄── Early setup                 │
│  EndInitializationEntityCommandBufferSystem                     │
│                                                                  │
│  BeginSimulationEntityCommandBufferSystem                       │
│  ├── SimulationSystemGroup ◄── Main gameplay (DEFAULT)          │
│  │   ├── TransformSystemGroup                                   │
│  │   ├── FixedStepSimulationSystemGroup                        │
│  │   └── LateSimulationSystemGroup                             │
│  EndSimulationEntityCommandBufferSystem                         │
│                                                                  │
│  BeginPresentationEntityCommandBufferSystem                     │
│  ├── PresentationSystemGroup ◄── Rendering, audio, UI          │
│  EndPresentationEntityCommandBufferSystem                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Specifying Group

```csharp
// ═══════════════════════════════════════════════════════════════
// UPDATE IN SPECIFIC GROUP
// ═══════════════════════════════════════════════════════════════

[UpdateInGroup(typeof(InitializationSystemGroup))]
public partial struct EarlySystem : ISystem { }

[UpdateInGroup(typeof(SimulationSystemGroup))]  // Default if not specified
public partial struct MainSystem : ISystem { }

[UpdateInGroup(typeof(PresentationSystemGroup))]
public partial struct LateSystem : ISystem { }


// ═══════════════════════════════════════════════════════════════
// NETCODE GROUPS
// ═══════════════════════════════════════════════════════════════

// For predicted gameplay (runs on client and server)
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct PredictedSystem : ISystem { }

// For ghost input handling
[UpdateInGroup(typeof(GhostInputSystemGroup))]
public partial struct InputSystem : ISystem { }
```

### Ordering Within Groups

```csharp
// ═══════════════════════════════════════════════════════════════
// UPDATE BEFORE/AFTER
// ═══════════════════════════════════════════════════════════════

[UpdateBefore(typeof(DamageSystem))]
public partial struct ShootingSystem : ISystem { }

[UpdateAfter(typeof(ShootingSystem))]
public partial struct DamageSystem : ISystem { }


// ═══════════════════════════════════════════════════════════════
// MULTIPLE CONSTRAINTS
// ═══════════════════════════════════════════════════════════════

[UpdateInGroup(typeof(SimulationSystemGroup))]
[UpdateAfter(typeof(InputSystem))]
[UpdateBefore(typeof(PhysicsSystemGroup))]
public partial struct MovementSystem : ISystem { }
```

### World System Filter

Controls which world types the system runs in:

```csharp
// ═══════════════════════════════════════════════════════════════
// CLIENT-ONLY
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
public partial struct ClientSystem : ISystem
{
    // Only runs on client world
    // Use for: Input, UI, audio, local VFX
}


// ═══════════════════════════════════════════════════════════════
// SERVER-ONLY
// ═══════════════════════════════════════════════════════════════

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ServerSystem : ISystem
{
    // Only runs on server world
    // Use for: Spawning, authoritative damage, scoring
}


// ═══════════════════════════════════════════════════════════════
// BOTH CLIENT AND SERVER (via group)
// ═══════════════════════════════════════════════════════════════

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct SharedSystem : ISystem
{
    // Runs on both for prediction
    // Use for: Movement, shooting prediction
}
```

---

## Part 4: Jobs

### Why Use Jobs?

Jobs enable parallel processing:

```
┌─────────────────────────────────────────────────────────────────┐
│              WITHOUT JOBS vs WITH JOBS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  WITHOUT JOBS (Main thread only):                               │
│  ─────────────────────────────────                               │
│  Core 0: [███████████████████████████████] 16ms                 │
│  Core 1: [                               ] idle                  │
│  Core 2: [                               ] idle                  │
│  Core 3: [                               ] idle                  │
│                                                                  │
│  WITH JOBS (Parallel):                                           │
│  ─────────────────────                                           │
│  Core 0: [████████] 4ms                                          │
│  Core 1: [████████] 4ms                                          │
│  Core 2: [████████] 4ms                                          │
│  Core 3: [████████] 4ms                                          │
│                                                                  │
│  Same work, 4x faster!                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### IJobEntity

The most common job type for ECS—processes entities matching an implicit query:

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]
[WithAll(typeof(Simulate))]  // Filter: only predicted entities
internal partial struct MoveJob : IJobEntity
{
    // ═══════════════════════════════════════════════════════════
    // JOB FIELDS - Data passed from system
    // ═══════════════════════════════════════════════════════════
    
    public float DeltaTime;  // Value type - copied to each worker
    
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;  // For random access
    
    
    // ═══════════════════════════════════════════════════════════
    // EXECUTE - Runs once per matching entity
    // ═══════════════════════════════════════════════════════════
    
    [BurstCompile]
    public void Execute(
        in PlayerVehicleInput input,           // in = ReadOnly
        in PlayerVehicleSettings settings,     // in = ReadOnly
        ref PhysicsVelocity velocity,          // ref = ReadWrite
        ref VehicleMovementState moveState,    // ref = ReadWrite
        in VehicleHealth health)               // in = ReadOnly
    {
        // Process one entity
        if (health.IsDead == 1)
        {
            velocity.Linear += -math.up() * 20f * DeltaTime;
            return;
        }
        
        // Movement calculation...
    }
}

// Scheduling the job
public void OnUpdate(ref SystemState state)
{
    state.Dependency = new MoveJob
    {
        DeltaTime = SystemAPI.Time.DeltaTime,
        ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true)
    }.ScheduleParallel(state.Dependency);
}
```

### Job Filters

Filter which entities the job processes:

```csharp
// ═══════════════════════════════════════════════════════════════
// WITH ALL - Must have all these components
// ═══════════════════════════════════════════════════════════════

[WithAll(typeof(Simulate), typeof(VehicleHealth))]
public partial struct OnlySimulatedVehiclesJob : IJobEntity
{
    public void Execute(ref LocalTransform transform) { }
}


// ═══════════════════════════════════════════════════════════════
// WITH NONE - Must NOT have these components
// ═══════════════════════════════════════════════════════════════

[WithNone(typeof(Disabled), typeof(IsDead))]
public partial struct OnlyActiveAliveJob : IJobEntity
{
    public void Execute(ref VehicleHealth health) { }
}


// ═══════════════════════════════════════════════════════════════
// WITH ANY - Must have at least one of these
// ═══════════════════════════════════════════════════════════════

[WithAny(typeof(Player), typeof(Enemy))]
public partial struct PlayersOrEnemiesJob : IJobEntity
{
    public void Execute(ref VehicleHealth health) { }
}


// ═══════════════════════════════════════════════════════════════
// CHANGE FILTER - Only chunks modified last frame
// ═══════════════════════════════════════════════════════════════

[WithChangeFilter(typeof(VehicleHealth))]
public partial struct OnlyChangedHealthJob : IJobEntity
{
    public void Execute(in VehicleHealth health) { }
}
```

### Other Job Types

```csharp
// ═══════════════════════════════════════════════════════════════
// IJob - Single task, no entities
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public struct CalculateTotalScoreJob : IJob
{
    [ReadOnly] public NativeArray<int> Scores;
    public NativeReference<int> TotalScore;
    
    public void Execute()
    {
        int total = 0;
        foreach (var score in Scores)
            total += score;
        TotalScore.Value = total;
    }
}


// ═══════════════════════════════════════════════════════════════
// IJobParallelFor - Process array in parallel
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public struct NormalizeVectorsJob : IJobParallelFor
{
    public NativeArray<float3> Vectors;
    
    public void Execute(int index)
    {
        Vectors[index] = math.normalize(Vectors[index]);
    }
}

// Schedule with count
job.Schedule(vectors.Length, 64);  // 64 = batch size


// ═══════════════════════════════════════════════════════════════
// IJobChunk - Process chunks directly (low-level control)
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public partial struct ChunkProcessJob : IJobChunk
{
    public ComponentTypeHandle<VehicleHealth> HealthHandle;
    
    public void Execute(in ArchetypeChunk chunk, int unfilteredChunkIndex, 
                        bool useEnabledMask, in v128 chunkEnabledMask)
    {
        var healths = chunk.GetNativeArray(ref HealthHandle);
        for (int i = 0; i < healths.Length; i++)
        {
            var health = healths[i];
            health.Value -= 1f;
            healths[i] = health;
        }
    }
}
```

---

## Part 5: Scheduling

### Schedule vs ScheduleParallel

```csharp
// ═══════════════════════════════════════════════════════════════
// SCHEDULE - Single-threaded (sequential)
// ═══════════════════════════════════════════════════════════════

// Use when:
// - Writing to ComponentLookup (other entities)
// - Accumulating results
// - Order matters

state.Dependency = new DamageJob
{
    HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(false)  // NOT ReadOnly
}.Schedule(state.Dependency);  // Single thread


// ═══════════════════════════════════════════════════════════════
// SCHEDULEPARALLEL - Multi-threaded (parallel)
// ═══════════════════════════════════════════════════════════════

// Use when:
// - Each entity is independent
// - All lookups are [ReadOnly]
// - No shared mutable state

state.Dependency = new MoveJob
{
    DeltaTime = deltaTime,
    ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true)  // ReadOnly
}.ScheduleParallel(state.Dependency);  // Parallel!
```

### Job Dependencies

```csharp
public void OnUpdate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════════════
    // CHAIN: A → B → C
    // ═══════════════════════════════════════════════════════════
    
    var handleA = new JobA().ScheduleParallel(state.Dependency);
    var handleB = new JobB().ScheduleParallel(handleA);
    var handleC = new JobC().ScheduleParallel(handleB);
    state.Dependency = handleC;
    
    
    // ═══════════════════════════════════════════════════════════
    // FORK: A → (B, C) parallel
    // ═══════════════════════════════════════════════════════════
    
    var handleA = new JobA().ScheduleParallel(state.Dependency);
    var handleB = new JobB().ScheduleParallel(handleA);
    var handleC = new JobC().ScheduleParallel(handleA);  // Same parent!
    state.Dependency = JobHandle.CombineDependencies(handleB, handleC);
    
    
    // ═══════════════════════════════════════════════════════════
    // JOIN: (B, C) → D
    // ═══════════════════════════════════════════════════════════
    
    var combined = JobHandle.CombineDependencies(handleB, handleC);
    var handleD = new JobD().ScheduleParallel(combined);
    state.Dependency = handleD;
}
```

### Never Call Complete()

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Blocking the main thread
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    var handle = new MoveJob().ScheduleParallel(state.Dependency);
    handle.Complete();  // ❌ Main thread WAITS here!
    
    // This is synchronous - no parallelism benefit
}


// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Let ECS manage completion
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    state.Dependency = new MoveJob().ScheduleParallel(state.Dependency);
    // Job runs in background, ECS completes when needed
}


// ═══════════════════════════════════════════════════════════════
// ⚠️ ACCEPTABLE: When you MUST have results NOW
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    using var results = new NativeArray<int>(100, Allocator.TempJob);
    new ComputeJob { Results = results }.Schedule(state.Dependency).Complete();
    
    // Need results for managed code that can't wait
    UpdateUIWithResults(results.ToArray());
}
```

---

## Part 6: ComponentLookup

### What is ComponentLookup?

`ComponentLookup` provides random access to components by entity:

```csharp
// In system:
var healthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(isReadOnly: true);

// In job:
if (healthLookup.TryGetComponent(targetEntity, out var health))
{
    // Use health
}
```

### ReadOnly vs ReadWrite

```csharp
// ═══════════════════════════════════════════════════════════════
// READONLY - For parallel jobs
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public partial struct ReadOnlyLookupJob : IJobEntity
{
    [ReadOnly] public ComponentLookup<VehicleHealth> HealthLookup;  // ✅ Parallel OK
    
    public void Execute(in VehicleLaser laser)
    {
        // Can only READ target's health
        if (HealthLookup.TryGetComponent(laser.DetectedTarget, out var health))
        {
            bool isDead = health.IsDead == 1;
        }
    }
}

// Schedule parallel
state.Dependency = new ReadOnlyLookupJob
{
    HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true)  // ReadOnly
}.ScheduleParallel(state.Dependency);


// ═══════════════════════════════════════════════════════════════
// READWRITE - For sequential jobs only
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
public partial struct ReadWriteLookupJob : IJobEntity
{
    public ComponentLookup<VehicleHealth> HealthLookup;  // NOT ReadOnly
    
    public void Execute(in VehicleLaser laser, in float DamageAmount)
    {
        // Can READ and WRITE target's health
        if (HealthLookup.TryGetComponent(laser.DetectedTarget, out var health))
        {
            health.Value -= DamageAmount;
            HealthLookup[laser.DetectedTarget] = health;  // Write back
        }
    }
}

// MUST schedule sequential (not parallel)
state.Dependency = new ReadWriteLookupJob
{
    HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(false)  // ReadWrite
}.Schedule(state.Dependency);  // NOT ScheduleParallel!
```

### Lookup Best Practices

```csharp
// ═══════════════════════════════════════════════════════════════
// USE TryGetComponent (ONE lookup)
// ═══════════════════════════════════════════════════════════════

// ❌ BAD: Two lookups
if (HealthLookup.HasComponent(entity))      // Lookup 1
{
    var health = HealthLookup[entity];       // Lookup 2
}

// ✅ GOOD: One lookup
if (HealthLookup.TryGetComponent(entity, out var health))  // Single lookup
{
    // Use health
}


// ═══════════════════════════════════════════════════════════════
// CHECK FOR ENTITY.NULL FIRST
// ═══════════════════════════════════════════════════════════════

// ✅ GOOD: Early exit
if (laser.DetectedTarget == Entity.Null) return;
if (!HealthLookup.TryGetComponent(laser.DetectedTarget, out var health)) return;

// Process...
```

---

## Part 7: EntityCommandBuffer in Systems

### Getting ECB from System

```csharp
public void OnUpdate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════════════
    // FROM ECB SYSTEM SINGLETON
    // ═══════════════════════════════════════════════════════════
    
    // Play back at beginning of next frame
    var ecbBegin = SystemAPI
        .GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()
        .CreateCommandBuffer(state.WorldUnmanaged);
    
    // Play back at end of this frame (most common)
    var ecbEnd = SystemAPI
        .GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
        .CreateCommandBuffer(state.WorldUnmanaged);
    
    
    // ═══════════════════════════════════════════════════════════
    // IN FOREACH
    // ═══════════════════════════════════════════════════════════
    
    foreach (var (health, entity) in 
        SystemAPI.Query<RefRO<VehicleHealth>>().WithEntityAccess())
    {
        if (health.ValueRO.Value <= 0)
        {
            ecbEnd.DestroyEntity(entity);
        }
    }
}
```

### ECB in Jobs

```csharp
[BurstCompile]
public partial struct DamageProcessJob : IJobEntity
{
    public EntityCommandBuffer.ParallelWriter ECB;  // Parallel writer!
    
    public void Execute(
        [ChunkIndexInQuery] int sortKey,  // Required for parallel
        in VehicleHealth health,
        Entity entity)
    {
        if (health.Value <= 0 && health.IsDead == 0)
        {
            ECB.AddComponent<IsDead>(sortKey, entity);
        }
    }
}

// Scheduling
public void OnUpdate(ref SystemState state)
{
    var ecb = SystemAPI
        .GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()
        .CreateCommandBuffer(state.WorldUnmanaged);
    
    state.Dependency = new DamageProcessJob
    {
        ECB = ecb.AsParallelWriter()  // Convert for parallel job
    }.ScheduleParallel(state.Dependency);
}
```

---

## Part 8: Direct Iteration vs Jobs

### When to Use Direct Iteration

```csharp
// ═══════════════════════════════════════════════════════════════
// SIMPLE OPERATIONS - Direct is fine
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    float dt = SystemAPI.Time.DeltaTime;
    
    // Simple, fast operation
    foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
    {
        health.ValueRW.Value -= dt;
    }
}

// Pros: Simple, no scheduling overhead
// Cons: Main thread only


// ═══════════════════════════════════════════════════════════════
// COMPLEX OPERATIONS - Use jobs
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    // Complex physics/math that benefits from parallelism
    state.Dependency = new ComplexPhysicsJob
    {
        DeltaTime = SystemAPI.Time.DeltaTime,
        PhysicsWorld = SystemAPI.GetSingleton<PhysicsWorldSingleton>().PhysicsWorld
    }.ScheduleParallel(state.Dependency);
}

// Pros: Parallel, Burst-compiled
// Cons: More boilerplate
```

### Decision Guide

| Scenario | Use | Why |
|----------|-----|-----|
| < 100 entities, simple | Direct iteration | Scheduling overhead not worth it |
| > 100 entities | Job | Parallelism benefits |
| Complex math/physics | Job | Burst optimization |
| Needs lookups (write) | Job (Schedule) | Must be sequential anyway |
| Must access managed | Direct iteration | Jobs can't access managed |

---

## Part 9: Real-World Examples

### Example 1: Movement System

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/PlayerMovementSystem.cs

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
[BurstCompile]
public partial struct PlayerMovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Schedule parallel movement job
        state.Dependency = new MoveJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime
        }.ScheduleParallel(state.Dependency);
        
        // Schedule parallel rotation job (after movement)
        state.Dependency = new ApplyVehicleRotationAsVelocityJob()
            .ScheduleParallel(state.Dependency);
    }
}

[BurstCompile]
[WithAll(typeof(Simulate))]
partial struct MoveJob : IJobEntity
{
    public float DeltaTime;
    
    [BurstCompile]
    void Execute(
        in PlayerVehicleInput input,
        in PlayerVehicleSettings settings,
        ref PhysicsVelocity velocity,
        ref VehicleMovementState moveState,
        in VehicleHealth health)
    {
        if (health.IsDead == 1)
        {
            velocity.Linear += -math.up() * 20f * DeltaTime;
            return;
        }
        
        // Smoothing calculation
        float2 smoothedLook = math.lerp(
            moveState.LastLookVelocity,
            input.LookVelocity,
            MathUtilities.GetSharpnessInterpolant(settings.LookVelocitySharpness, DeltaTime));
        
        moveState.LastLookVelocity = smoothedLook;
        
        // Update rotation state
        moveState.YawRadians += smoothedLook.x * DeltaTime;
        moveState.PitchRadians = math.clamp(
            moveState.PitchRadians - smoothedLook.y * DeltaTime,
            -settings.MaxPitchAngle,
            settings.MaxPitchAngle);
        
        // Roll based on turning
        float targetRoll = -smoothedLook.x * settings.MaxRollAngle;
        moveState.RollRadians = math.lerp(
            moveState.RollRadians,
            targetRoll,
            MathUtilities.GetSharpnessInterpolant(settings.RollReturnSharpness, DeltaTime));
        
        // Apply acceleration
        float3 forward = math.forward(moveState.GetTargetRotation());
        velocity.Linear = forward * settings.MaxSpeed * input.Acceleration;
    }
}
```

### Example 2: Shooting System

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/ShootingSystem.cs

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
[BurstCompile]
public partial struct ShootingSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<NetworkTime>();
        state.RequireForUpdate<PhysicsWorldHistorySingleton>();
        state.RequireForUpdate<PhysicsWorldSingleton>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var netTime = SystemAPI.GetSingleton<NetworkTime>();
        
        state.Dependency = new LaserJob
        {
            CollisionHistory = SystemAPI.GetSingleton<PhysicsWorldHistorySingleton>(),
            PhysicsWorld = SystemAPI.GetSingleton<PhysicsWorldSingleton>().PhysicsWorld,
            DeltaTime = SystemAPI.Time.DeltaTime,
            PredictingTick = netTime.ServerTick,
            HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true),
            ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true),
        }.ScheduleParallel(state.Dependency);
    }
}
```

---

## Summary

### System Checklist

- [ ] Use `ISystem` (not `SystemBase`)
- [ ] Add `[BurstCompile]` where possible
- [ ] Use `RequireForUpdate` for prerequisites
- [ ] Choose appropriate `UpdateInGroup`
- [ ] Use `WorldSystemFilter` for client/server separation
- [ ] Maintain `state.Dependency` chain

### Job Checklist

- [ ] Add `[BurstCompile]`
- [ ] Use `[ReadOnly]` on all read-only lookups
- [ ] Choose `ScheduleParallel` when possible
- [ ] Use `[WithAll]`/`[WithNone]` for filtering
- [ ] Use `TryGetComponent` not `HasComponent` + `[]`

### Quick Reference

| Need | Use |
|------|-----|
| Process entities parallel | `IJobEntity` + `ScheduleParallel` |
| Write to other entities | `IJobEntity` + `Schedule` (sequential) |
| Simple array processing | `IJobParallelFor` |
| Single calculation | `IJob` |
| Low-level chunk access | `IJobChunk` |

---

## Exercises

### Exercise 1: Fix This Job

What's wrong with this job and how would you fix it?

```csharp
public partial struct BrokenJob : IJobEntity
{
    public ComponentLookup<VehicleHealth> HealthLookup;
    
    public void Execute(in VehicleLaser laser)
    {
        var health = HealthLookup[laser.DetectedTarget];
        health.Value -= 10f;
        HealthLookup[laser.DetectedTarget] = health;
    }
}

// Scheduled as:
new BrokenJob { HealthLookup = lookup }.ScheduleParallel(dependency);
```

<details>
<summary>Solution</summary>

Issues:
1. Writing to `ComponentLookup` but scheduled parallel → Race condition!
2. No null check on `DetectedTarget`
3. Missing `[BurstCompile]`

Fixed:
```csharp
[BurstCompile]
public partial struct FixedJob : IJobEntity
{
    public ComponentLookup<VehicleHealth> HealthLookup;
    
    public void Execute(in VehicleLaser laser)
    {
        if (laser.DetectedTarget == Entity.Null) return;
        
        if (HealthLookup.TryGetComponent(laser.DetectedTarget, out var health))
        {
            health.Value -= 10f;
            HealthLookup[laser.DetectedTarget] = health;
        }
    }
}

// Schedule SEQUENTIAL (not parallel) because we write to lookup
new FixedJob { HealthLookup = lookup }.Schedule(dependency);
```
</details>

---

## What's Next

**Next Chapter**: [04 - Authoring and Baking](04_authoring_and_baking.md)

We'll explore how to convert GameObjects to Entities.
