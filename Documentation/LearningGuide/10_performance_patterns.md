# Chapter 10: Performance Patterns - Complete Guide

## Overview

This chapter provides comprehensive coverage of performance optimization in Unity ECS. We'll explore Burst compilation internals, memory access patterns, job scheduling strategies, native collections, and profiling techniques.

> [!IMPORTANT]
> Premature optimization is the root of all evil. Profile first, optimize where it matters, and always measure the impact of changes.

---

## Part 1: Understanding Performance in ECS

### Why ECS is Fast (When Done Right)

ECS performance comes from three key factors:

```
┌─────────────────────────────────────────────────────────────────┐
│                   THE THREE PILLARS OF ECS PERFORMANCE           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. DATA LOCALITY                                                │
│     ─────────────                                                │
│     Components stored contiguously in memory (chunks)           │
│     CPU cache lines load multiple components at once            │
│     Prefetching works effectively                                │
│                                                                  │
│  2. PARALLELISM                                                  │
│     ───────────                                                  │
│     Jobs run on all CPU cores simultaneously                    │
│     Entities processed independently = perfect scaling          │
│     Worker threads utilized efficiently                          │
│                                                                  │
│  3. BURST COMPILATION                                            │
│     ──────────────────                                          │
│     C# → Optimized native code                                  │
│     SIMD vectorization automatic                                │
│     No managed overhead                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Performance vs Traditional Unity

```
Performance Comparison (Conceptual)
──────────────────────────────────────────────────────────────────

Traditional MonoBehaviour:
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ Obj1 │→│ Obj2 │→│ Obj3 │→│ Obj4 │  Sequential, cache misses
└──────┘ └──────┘ └──────┘ └──────┘
   ↓        ↓        ↓        ↓
Update() Update() Update() Update()  1 thread, virtual calls

ECS + Jobs + Burst:
┌────────────────────────────────────┐
│ [C1][C2][C3][C4][C5][C6][C7][C8]  │  Contiguous memory
└────────────────────────────────────┘
   ↓
┌─────────────────────────────────────┐
│  Core 1: [C1][C2]                   │
│  Core 2: [C3][C4]                   │  Parallel processing
│  Core 3: [C5][C6]                   │
│  Core 4: [C7][C8]                   │
└─────────────────────────────────────┘
   ↓
Native SIMD instructions                   10-100x faster
```

---

## Part 2: Burst Compilation Deep Dive

### What Burst Does

Burst is a compiler that transforms High Performance C# (HPC#) into highly optimized native machine code:

```
┌─────────────────────────────────────────────────────────────────┐
│                    BURST COMPILATION PIPELINE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  C# Source         IL Code          IR              Native      │
│  ──────────   →   ────────   →   ──────   →      ──────────    │
│                                                                  │
│  [BurstCompile]   Roslyn     →   LLVM IR   →    x86/ARM SIMD   │
│  public void      compiles       optimizes       vectorized     │
│  Execute(...)     to IL          aggressively    instructions   │
│                                                                  │
│  Key Optimizations:                                              │
│  • Loop unrolling              • Dead code elimination          │
│  • SIMD vectorization          • Constant folding               │
│  • Inlining                    • Memory alignment               │
│  • Branch prediction hints     • Platform-specific tuning       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Enabling Burst

```csharp
using Unity.Burst;

// On systems
[BurstCompile]
public partial struct MySystem : ISystem
{
    [BurstCompile]  // Also on methods
    public void OnUpdate(ref SystemState state)
    {
        // Burst-compiled code
    }
}

// On jobs
[BurstCompile]
public partial struct MyJob : IJobEntity
{
    public void Execute(ref LocalTransform transform)
    {
        // Burst-compiled code
    }
}

// Burst compile options
[BurstCompile(
    FloatPrecision.Standard,     // Floating point precision
    FloatMode.Fast,              // Allow fast-math optimizations
    CompileSynchronously = false, // Async compilation
    DisableSafetyChecks = false   // Keep safety in development
)]
public partial struct OptimizedJob : IJobEntity { }
```

### Burst Restrictions

**What You CANNOT Use in Burst:**

| Category | Restricted | Alternative |
|----------|------------|-------------|
| **Strings** | `string` | `FixedString64Bytes` |
| **Collections** | `List<T>`, `Array` | `NativeList<T>`, `NativeArray<T>` |
| **Classes** | Any `class` reference | Use `struct` only |
| **Exceptions** | `try/catch/finally` | Return error codes |
| **LINQ** | All LINQ methods | Use loops |
| **Reflection** | Any reflection | N/A |
| **Boxing** | Implicit boxing | Avoid interfaces in hot paths |
| **Math** | `System.Math` | `Unity.Mathematics.math` |

### Burst-Compatible Alternatives

```csharp
// ═══════════════════════════════════════════════════════════════
// STRINGS
// ═══════════════════════════════════════════════════════════════

// ❌ Not allowed
string name = "Player";
string message = "Score: " + score;

// ✅ Allowed
FixedString64Bytes name = "Player";
FixedString128Bytes message = default;
message.Append("Score: ");
message.Append(score);

// ═══════════════════════════════════════════════════════════════
// COLLECTIONS
// ═══════════════════════════════════════════════════════════════

// ❌ Not allowed
List<float3> positions = new List<float3>();
float[] speeds = new float[100];

// ✅ Allowed
NativeList<float3> positions = new NativeList<float3>(Allocator.TempJob);
NativeArray<float> speeds = new NativeArray<float>(100, Allocator.TempJob);

// ═══════════════════════════════════════════════════════════════
// MATH
// ═══════════════════════════════════════════════════════════════

// ❌ Not allowed (System.Math)
float angle = (float)Math.Sin(radians);
float distance = (float)Math.Sqrt(x*x + y*y);

// ✅ Allowed (Unity.Mathematics)
float angle = math.sin(radians);
float distance = math.length(new float2(x, y));

// ═══════════════════════════════════════════════════════════════
// ERROR HANDLING
// ═══════════════════════════════════════════════════════════════

// ❌ Not allowed
try { /* ... */ } 
catch (Exception e) { /* ... */ }

// ✅ Allowed - use return values
public bool TryProcess(in Data data, out Result result)
{
    if (!IsValid(data))
    {
        result = default;
        return false;
    }
    result = Process(data);
    return true;
}

// ═══════════════════════════════════════════════════════════════
// VIRTUAL CALLS
// ═══════════════════════════════════════════════════════════════

// ❌ Not allowed
interface IProcessor { void Process(); }
IProcessor processor = GetProcessor();
processor.Process();  // Virtual call!

// ✅ Allowed - use function pointers or switch
FunctionPointer<ProcessDelegate> processor = GetProcessor();
processor.Invoke();
```

### Unity.Mathematics

The `Unity.Mathematics` library is designed for Burst and SIMD:

```csharp
using Unity.Mathematics;

// Vector types (SIMD-friendly)
float2 pos2D = new float2(1, 2);
float3 position = new float3(1, 2, 3);
float4 color = new float4(1, 0, 0, 1);

// Matrix types
float4x4 matrix = float4x4.TRS(position, rotation, scale);

// Quaternion
quaternion rotation = quaternion.Euler(pitch, yaw, roll);

// Common operations (all SIMD optimized)
float distance = math.distance(a, b);
float3 direction = math.normalize(target - source);
float dot = math.dot(forward, toTarget);
float3 crossed = math.cross(up, forward);
float angle = math.atan2(y, x);
float clamped = math.clamp(value, min, max);
float interpolated = math.lerp(from, to, t);
float smoothed = math.smoothstep(edge0, edge1, x);

// Comparison operations
bool isClose = math.all(math.abs(a - b) < epsilon);
int index = math.cmin(indices);  // Component-wise min
```

### Verifying Burst Compilation

**In Editor:**
1. Jobs → Burst → Open Inspector
2. Look for your job in the list
3. Green = compiled, Red = error

**Common Issues:**

```csharp
// Issue 1: Managed type in job
[BurstCompile]
public partial struct BrokenJob : IJobEntity
{
    public string Name;  // ❌ Burst error: managed type!
}

// Fix:
[BurstCompile]
public partial struct FixedJob : IJobEntity
{
    public FixedString64Bytes Name;  // ✅
}

// Issue 2: Captured variable
[BurstCompile]
public partial struct BrokenJob2 : IJobEntity
{
    public void Execute(ref Health health)
    {
        SomeClass.StaticMethod();  // ❌ Static call to managed code!
    }
}

// Issue 3: Interface virtual call
[BurstCompile]
public partial struct BrokenJob3 : IJobEntity
{
    public IProcessor Processor;  // ❌ Interface = virtual calls!
}
```

---

## Part 3: Memory Access Patterns

### Understanding Cache

Modern CPUs have a cache hierarchy:

```
┌─────────────────────────────────────────────────────────────────┐
│                    CPU CACHE HIERARCHY                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CPU Core                                                        │
│  ┌────────────────┐                                             │
│  │   Registers    │  ← Fastest (1 cycle)                        │
│  └───────┬────────┘                                             │
│          ↓                                                       │
│  ┌────────────────┐                                             │
│  │   L1 Cache     │  32-64 KB, ~4 cycles                        │
│  └───────┬────────┘                                             │
│          ↓                                                       │
│  ┌────────────────┐                                             │
│  │   L2 Cache     │  256-512 KB, ~12 cycles                     │
│  └───────┬────────┘                                             │
│          ↓                                                       │
│  ┌────────────────┐                                             │
│  │   L3 Cache     │  4-32 MB, ~40 cycles                        │
│  └───────┬────────┘                                             │
│          ↓                                                       │
│  ┌────────────────┐                                             │
│  │   Main RAM     │  ~100+ cycles                               │
│  └────────────────┘                                             │
│                                                                  │
│  Cache Line: 64 bytes                                            │
│  When you read 1 float, CPU loads 64 bytes (16 floats)          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Why ECS Memory Layout is Fast

```
Traditional (Object-Oriented):
─────────────────────────────────────────────────────────────────

Object 1: [vtable][health][speed][name_ptr][mesh_ptr][...]
           ↑
           Cache loads this...

Object 2: [vtable][health][speed][name_ptr][mesh_ptr][...]
           ↑
           ...but this is somewhere else in memory!

Result: Cache misses, prefetching fails


ECS (Data-Oriented):
─────────────────────────────────────────────────────────────────

Health array:  [H1][H2][H3][H4][H5][H6][H7][H8][H9]...
                ↑
                Cache loads 64 bytes = 5+ health values!
                CPU prefetches the next cache line automatically

Result: Sequential access, cache hits, prefetching works!
```

### Chunk Memory Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                        ECS CHUNK (16 KB)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Archetype: [LocalTransform, VehicleHealth, VehicleLaser]       │
│                                                                  │
│  Memory Layout:                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Entity Array:      [E0][E1][E2][E3][E4][E5][E6][E7]...     ││
│  │                     8 bytes each                            ││
│  ├─────────────────────────────────────────────────────────────┤│
│  │ LocalTransform:    [T0][T1][T2][T3][T4][T5][T6][T7]...     ││
│  │                     28 bytes each                           ││
│  ├─────────────────────────────────────────────────────────────┤│
│  │ VehicleHealth:     [H0][H1][H2][H3][H4][H5][H6][H7]...     ││
│  │                     12 bytes each                           ││
│  ├─────────────────────────────────────────────────────────────┤│
│  │ VehicleLaser:      [L0][L1][L2][L3][L4][L5][L6][L7]...     ││
│  │                     64 bytes each                           ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  Approximate capacity: 16384 / (8+28+12+64) ≈ 146 entities     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Sequential vs Random Access

```csharp
// ═══════════════════════════════════════════════════════════════
// SEQUENTIAL ACCESS (CACHE-FRIENDLY)
// ═══════════════════════════════════════════════════════════════

// ✅ GOOD: Sequential iteration through components
foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
{
    health.ValueRW.Value -= 1f;
}

// Memory access pattern:
// [H0][H1][H2][H3][H4][H5]...
//  ↑   ↑   ↑   ↑   ↑   ↑
// Sequential, cache lines reused!


// ═══════════════════════════════════════════════════════════════
// RANDOM ACCESS (CACHE-UNFRIENDLY)
// ═══════════════════════════════════════════════════════════════

// ⚠️ SLOWER: Random access via lookup
foreach (var (laser, entity) in 
    SystemAPI.Query<RefRO<VehicleLaser>>().WithEntityAccess())
{
    Entity target = laser.ValueRO.DetectedTarget;
    if (HealthLookup.TryGetComponent(target, out var health))
    {
        // Random jump to target's memory location
        health.Value -= damage;
    }
}

// Memory access pattern:
// [H0]......[H47]....[H12].........[H89]..
//  ↑         ↑        ↑            ↑
// Random jumps, cache misses likely!
```

### Optimizing Lookups

```csharp
// ═══════════════════════════════════════════════════════════════
// MINIMIZE LOOKUP COUNT
// ═══════════════════════════════════════════════════════════════

// ❌ BAD: Multiple lookups
public void Execute(in Entity entity, in VehicleLaser laser)
{
    Entity target = laser.DetectedTarget;
    
    if (HealthLookup.HasComponent(target))           // Lookup 1
    {
        var health = HealthLookup[target];           // Lookup 2
        health.Value -= damage;
        HealthLookup[target] = health;               // Lookup 3
    }
}

// ✅ GOOD: Single lookup
public void Execute(in Entity entity, in VehicleLaser laser)
{
    Entity target = laser.DetectedTarget;
    
    if (HealthLookup.TryGetComponent(target, out var health))  // Single lookup!
    {
        health.Value -= damage;
        HealthLookup[target] = health;  // Just a write
    }
}


// ═══════════════════════════════════════════════════════════════
// BATCH LOOKUPS
// ═══════════════════════════════════════════════════════════════

// If you need to look up many entities, sort by entity index first
// to improve cache coherence

using var targets = new NativeList<Entity>(Allocator.Temp);
foreach (var laser in SystemAPI.Query<RefRO<VehicleLaser>>())
{
    if (laser.ValueRO.DetectedTarget != Entity.Null)
        targets.Add(laser.ValueRO.DetectedTarget);
}

// Sort by index for better cache usage
targets.Sort(new EntityIndexComparer());

// Now access them in sorted order
foreach (var target in targets)
{
    if (HealthLookup.TryGetComponent(target, out var health))
    {
        // More likely to hit cache
    }
}
```

---

## Part 4: Job Scheduling

### Parallel vs Sequential

```csharp
// ═══════════════════════════════════════════════════════════════
// PARALLEL SCHEDULING
// ═══════════════════════════════════════════════════════════════

// ✅ Use ScheduleParallel when:
// - Each entity's processing is independent
// - No shared mutable state between entities
// - All lookups are [ReadOnly]

[BurstCompile]
[WithAll(typeof(Simulate))]
public partial struct ParallelSafeJob : IJobEntity
{
    [ReadOnly] public float DeltaTime;
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;  // ReadOnly!
    
    public void Execute(ref VehicleHealth health)
    {
        // Each entity processed independently
        health.Value -= DeltaTime;
    }
}

// Schedule
state.Dependency = new ParallelSafeJob
{
    DeltaTime = dt,
    ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true)
}.ScheduleParallel(state.Dependency);


// ═══════════════════════════════════════════════════════════════
// SEQUENTIAL SCHEDULING
// ═══════════════════════════════════════════════════════════════

// ⚠️ Use Schedule (single-threaded) when:
// - Writing to lookups (modifying other entities)
// - Accumulating to shared state
// - Order matters

[BurstCompile]
public partial struct SequentialJob : IJobEntity
{
    public ComponentLookup<VehicleHealth> HealthLookup;  // NOT ReadOnly
    
    public void Execute(in VehicleLaser laser)
    {
        // Writes to OTHER entities - can't be parallel!
        if (HealthLookup.TryGetComponent(laser.DetectedTarget, out var health))
        {
            health.Value -= laser.DamagePerSecond;
            HealthLookup[laser.DetectedTarget] = health;
        }
    }
}

// Must use Schedule, not ScheduleParallel
state.Dependency = new SequentialJob
{
    HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(false)
}.Schedule(state.Dependency);
```

### Job Dependencies

```csharp
public void OnUpdate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════════════
    // CHAIN: A → B → C (sequential dependency)
    // ═══════════════════════════════════════════════════════════
    
    var handleA = new JobA().ScheduleParallel(state.Dependency);
    var handleB = new JobB().ScheduleParallel(handleA);  // Waits for A
    var handleC = new JobC().ScheduleParallel(handleB);  // Waits for B
    
    state.Dependency = handleC;
    
    
    // ═══════════════════════════════════════════════════════════
    // FORK: A splits into B and C (parallel)
    // ═══════════════════════════════════════════════════════════
    
    var handleA = new JobA().ScheduleParallel(state.Dependency);
    var handleB = new JobB().ScheduleParallel(handleA);  // B after A
    var handleC = new JobC().ScheduleParallel(handleA);  // C after A (parallel with B!)
    
    state.Dependency = JobHandle.CombineDependencies(handleB, handleC);
    
    
    // ═══════════════════════════════════════════════════════════
    // JOIN: B and C merge into D
    // ═══════════════════════════════════════════════════════════
    
    var handleB = new JobB().ScheduleParallel(state.Dependency);
    var handleC = new JobC().ScheduleParallel(state.Dependency);
    var combined = JobHandle.CombineDependencies(handleB, handleC);
    var handleD = new JobD().ScheduleParallel(combined);  // D waits for both B and C
    
    state.Dependency = handleD;
}
```

### Avoid Complete()

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Calling Complete() blocks the main thread
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    var job = new ProcessJob();
    var handle = job.ScheduleParallel(state.Dependency);
    
    handle.Complete();  // ❌ BLOCKS! Main thread waits here!
    
    // More work...
}

// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Use dependencies, let ECS complete when needed
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    var job = new ProcessJob();
    state.Dependency = job.ScheduleParallel(state.Dependency);
    
    // ECS automatically completes before the next system that needs it
}

// ═══════════════════════════════════════════════════════════════
// ✅ ACCEPTABLE: Complete() only when you MUST have results NOW
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    // Need to pass data to managed code that can't wait
    using var results = new NativeArray<float>(100, Allocator.TempJob);
    
    var job = new ComputeJob { Results = results };
    job.Schedule(state.Dependency).Complete();  // Unavoidable here
    
    // Pass to managed code
    UpdateUI(results.ToArray());
}
```

---

## Part 5: Query Optimization

### Filter with Job Attributes

```csharp
// ═══════════════════════════════════════════════════════════════
// FILTERING AT JOB LEVEL (MOST EFFICIENT)
// ═══════════════════════════════════════════════════════════════

[BurstCompile]
[WithAll(typeof(Simulate))]               // Must have Simulate
[WithAll(typeof(VehicleHealth))]          // Must have VehicleHealth
[WithNone(typeof(Disabled))]              // Must NOT have Disabled
[WithAny(typeof(Player), typeof(Enemy))]  // At least one of these
public partial struct FilteredJob : IJobEntity
{
    public void Execute(ref VehicleHealth health)
    {
        // Only matching entities reach here
        health.Value -= 1f;
    }
}

// ═══════════════════════════════════════════════════════════════
// CHANGE FILTERING (SKIP UNCHANGED CHUNKS)
// ═══════════════════════════════════════════════════════════════

[WithChangeFilter(typeof(VehicleHealth))]
public partial struct OnlyChangedJob : IJobEntity
{
    public void Execute(in VehicleHealth health)
    {
        // Only runs on chunks where VehicleHealth was written last frame
    }
}
```

### Minimal Query Components

```csharp
// ═══════════════════════════════════════════════════════════════
// ❌ BAD: Query loads unnecessary data
// ═══════════════════════════════════════════════════════════════

public void Execute(
    ref VehicleHealth health,      // ✅ Used
    in LocalTransform transform,   // ❌ Not used!
    in VehicleLaser laser,        // ❌ Not used!
    in PlayerScore score)         // ❌ Not used!
{
    if (health.Value <= 0)
    {
        health.IsDead = 1;
    }
}

// Each unused component:
// - Loads data from memory unnecessarily
// - May exclude valid entities from the query
// - Complicates the job signature


// ═══════════════════════════════════════════════════════════════
// ✅ GOOD: Query only what's needed
// ═══════════════════════════════════════════════════════════════

public void Execute(ref VehicleHealth health)
{
    if (health.Value <= 0)
    {
        health.IsDead = 1;
    }
}
```

### RequireForUpdate

```csharp
public void OnCreate(ref SystemState state)
{
    // System won't update if these don't exist
    state.RequireForUpdate<TrafficConfig>();  // Need this singleton
    state.RequireForUpdate<TrafficEnabled>(); // Need this tag somewhere
    
    // Build custom query for more control
    var query = SystemAPI.QueryBuilder()
        .WithAll<VehicleHealth>()
        .WithNone<Disabled>()
        .Build();
    state.RequireForUpdate(query);  // Need matching entities
}

public void OnUpdate(ref SystemState state)
{
    // Guaranteed: TrafficConfig exists, TrafficEnabled exists,
    // and at least one active VehicleHealth entity exists
}
```

---

## Part 6: Native Collections

### Collection Types

| Type | Fixed Size | Resizable | Thread Safety |
|------|------------|-----------|---------------|
| `NativeArray<T>` | ✅ | ❌ | Read-only parallel OK |
| `NativeList<T>` | ❌ | ✅ | Single writer |
| `NativeHashMap<K,V>` | ❌ | ✅ | Single writer |
| `NativeQueue<T>` | ❌ | ✅ | ParallelWriter for add |
| `NativeParallelHashMap<K,V>` | ❌ | ✅ | ParallelWriter for add |

### Allocator Types

```csharp
// ═══════════════════════════════════════════════════════════════
// Temp: Fastest, auto-disposes at frame end
// ═══════════════════════════════════════════════════════════════
public void OnUpdate(ref SystemState state)
{
    using var tempArray = new NativeArray<float3>(100, Allocator.Temp);
    // Use within this frame only
    // Auto-disposed at frame end (or use 'using')
}

// ═══════════════════════════════════════════════════════════════
// TempJob: For data passed to jobs, disposes after job completes
// ═══════════════════════════════════════════════════════════════
public void OnUpdate(ref SystemState state)
{
    var jobArray = new NativeArray<float3>(100, Allocator.TempJob);
    
    var job = new MyJob { Data = jobArray };
    state.Dependency = job.Schedule(state.Dependency);
    
    // Schedule dispose after job completes
    jobArray.Dispose(state.Dependency);
}

// ═══════════════════════════════════════════════════════════════
// Persistent: Lives until you dispose, use for long-lived data
// ═══════════════════════════════════════════════════════════════
private NativeList<Entity> m_EntityCache;

public void OnCreate(ref SystemState state)
{
    m_EntityCache = new NativeList<Entity>(100, Allocator.Persistent);
}

public void OnDestroy(ref SystemState state)
{
    m_EntityCache.Dispose();  // MUST dispose!
}
```

### Parallel Writing

```csharp
// ═══════════════════════════════════════════════════════════════
// NativeQueue with ParallelWriter
// ═══════════════════════════════════════════════════════════════

public void OnUpdate(ref SystemState state)
{
    var queue = new NativeQueue<Entity>(Allocator.TempJob);
    
    // Parallel job can write to queue
    new CollectJob
    {
        Results = queue.AsParallelWriter()
    }.ScheduleParallel(state.Dependency).Complete();
    
    // Single-threaded processing of results
    while (queue.TryDequeue(out Entity entity))
    {
        // Process
    }
    
    queue.Dispose();
}

[BurstCompile]
public partial struct CollectJob : IJobEntity
{
    public NativeQueue<Entity>.ParallelWriter Results;
    
    public void Execute(in VehicleHealth health, Entity entity)
    {
        if (health.Value <= 0)
        {
            Results.Enqueue(entity);  // Thread-safe add
        }
    }
}
```

---

## Part 7: SharedStatic for Global Data

For Burst-accessible global data:

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/MegacitySmoothing.cs

/// <summary>
/// Global parameters accessible from Burst jobs.
/// </summary>
public sealed class SmoothingParameters
{
    // Static fields with type-safe keys
    public static readonly SharedStatic<float> MaxDistance = 
        SharedStatic<float>.GetOrCreate<SmoothingParameters, MaxDistanceKey>();
    
    public static readonly SharedStatic<float> SmoothingDelta = 
        SharedStatic<float>.GetOrCreate<SmoothingParameters, DeltaKey>();

    // Initialize in static constructor
    static SmoothingParameters()
    {
        MaxDistance.Data = 20f;
        SmoothingDelta.Data = 0.5f;
    }
    
    // Private key types (just for uniqueness)
    private class MaxDistanceKey { }
    private class DeltaKey { }
}

// Usage in Burst job
[BurstCompile]
public partial struct SmoothingJob : IJobEntity
{
    public void Execute(ref LocalTransform transform)
    {
        float maxDist = SmoothingParameters.MaxDistance.Data;  // ✅ Burst-safe!
        float delta = SmoothingParameters.SmoothingDelta.Data;
        
        // Use values...
    }
}
```

---

## Part 8: Profiling

### Unity Profiler

1. **Window → Analysis → Profiler**
2. Key Modules:
   - **CPU Usage**: Overall frame time
   - **Jobs**: Worker thread utilization
   - **Entities**: ECS-specific data

### What to Look For

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROFILER RED FLAGS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  HIGH PRIORITY:                                                  │
│  ────────────                                                    │
│  • Main thread waiting (gray bars = stalling)                   │
│  • Long system times (> 1ms for simple operations)              │
│  • Complete() calls in unexpected places                        │
│  • Structural changes (chunk moves) in hot paths                │
│                                                                  │
│  MEDIUM PRIORITY:                                                │
│  ───────────────                                                │
│  • Jobs not parallelized (single worker thread)                 │
│  • Burst not enabled (look for [Burst] in job names)            │
│  • Large chunk iteration counts                                 │
│                                                                  │
│  LOW PRIORITY:                                                   │
│  ─────────────                                                  │
│  • Minor allocation spikes                                       │
│  • Occasional GC                                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Entities Debugger

1. **Window → Entities → Hierarchy**
2. Shows:
   - Entity counts per archetype
   - Chunk utilization
   - Component data values

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| Missing Burst | Jobs run slow | Add `[BurstCompile]` |
| Complete() abuse | Frame spikes | Use dependencies |
| Fat queries | High iteration time | Remove unused components |
| Many lookups | Random spikes | Batch or sort by entity |
| Structural changes | Chunk move events | Batch with ECB |
| No parallelism | One thread working | Use `ScheduleParallel` |

---

## Part 9: Real-World Examples

### Example 1: Optimized Movement Job

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]                    // ← SIMD optimization
[WithAll(typeof(Simulate))]       // ← Archetype-level filter
internal partial struct MoveJob : IJobEntity
{
    public float DeltaTime;       // ← Value type, passed by copy

    public void Execute(
        in PlayerVehicleInput controlInput,      // ← in = ReadOnly
        in PlayerVehicleSettings vehicleSettings,
        ref PhysicsVelocity velocity,            // ← ref = ReadWrite
        in VehicleHealth health,
        ref VehicleMovementState vehicleMovementState)
    {
        // Early exit for dead vehicles
        if (health.IsDead == 1)
        {
            velocity.Linear += -math.up() * 20f * DeltaTime;
            return;  // ← Early return, don't process rest
        }

        // Unity.Mathematics for SIMD
        float2 smoothedLookVelocity = math.lerp(
            vehicleMovementState.LastLookVelocity, 
            controlInput.LookVelocity, 
            MathUtilities.GetSharpnessInterpolant(
                vehicleSettings.LookVelocitySharpness, DeltaTime));
        
        // ... rest of movement logic
    }
}
```

### Example 2: Optimized Laser Job with Custom Collector

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/Jobs/LaserJob.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
public partial struct LaserJob : IJobEntity
{
    // All lookups are ReadOnly for parallel execution
    [ReadOnly] public PhysicsWorldHistorySingleton CollisionHistory;
    [ReadOnly] public PhysicsWorld PhysicsWorld;
    [ReadOnly] public float DeltaTime;
    [ReadOnly] public NetworkTick PredictingTick;
    [ReadOnly] public ComponentLookup<VehicleHealth> HealthLookup;
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;

    private void Execute(
        in Entity entity,
        in LocalToWorld localToWorld,
        in CommandDataInterpolationDelay interpolationDelay,
        in DynamicBuffer<WeaponShotIgnoredEntity> ignoredWeaponShot,
        ref VehicleLaser laser,
        in PlayerVehicleInput input)
    {
        // Custom collector avoids allocation, processes inline
        var collector = new AutoAimHitsCollector(
            Entity.Null,
            laser.AutoAimMinRadius,
            entity,
            ignoredWeaponShot,
            HealthLookup);
        
        // Single physics query with custom filtering
        collisionWorld.SphereCastCustom(
            worldLaserStart, radius, forward, laser.Range, 
            ref collector, laser.VehiclesFilter);
        
        // No allocation, no boxing, everything inline
    }
}
```

---

## Summary

### Performance Checklist

- [ ] `[BurstCompile]` on all systems and jobs
- [ ] `Unity.Mathematics` instead of `System.Math`
- [ ] `[ReadOnly]` on all read-only job fields
- [ ] `ScheduleParallel` when possible
- [ ] Avoid `Complete()` mid-frame
- [ ] Minimal query components
- [ ] Query filters via attributes
- [ ] Appropriate allocator for collection lifetime
- [ ] Dispose collections properly
- [ ] Profile before optimizing

### Quick Reference

| Technique | Speedup | When to Use |
|-----------|---------|-------------|
| Burst | 10-100x | Always on jobs |
| Parallel | 4-8x | Independent entities |
| ReadOnly lookups | Enables parallel | Always if not writing |
| Change filters | Skip unchanged | Reactive systems |
| Sequential access | 2-5x | Default in ECS |
| Minimize lookups | Reduces spikes | Random access patterns |

---

## Exercises

### Exercise 1: Identify Issues

Find performance problems in this code:

```csharp
public partial struct BadSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (health, transform, laser, score) in 
            SystemAPI.Query<RefRW<VehicleHealth>, RefRO<LocalTransform>,
                           RefRO<VehicleLaser>, RefRO<PlayerScore>>())
        {
            health.ValueRW.Value -= 1f;
        }
    }
}
```

<details>
<summary>Solution</summary>

Issues:
1. Missing `[BurstCompile]`
2. Query loads `LocalTransform`, `VehicleLaser`, `PlayerScore` but doesn't use them
3. Should use a job for better parallelism

Fixed:
```csharp
[BurstCompile]
public partial struct GoodSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        new DrainHealthJob().ScheduleParallel();
    }
}

[BurstCompile]
public partial struct DrainHealthJob : IJobEntity
{
    public void Execute(ref VehicleHealth health)
    {
        health.Value -= 1f;
    }
}
```
</details>

### Exercise 2: Optimize This Job

```csharp
public partial struct DamageJob : IJobEntity
{
    public float DeltaTime;
    public ComponentLookup<VehicleHealth> HealthLookup;
    public ComponentLookup<Immunity> ImmunityLookup;
    
    public void Execute(in VehicleLaser laser)
    {
        if (HealthLookup.HasComponent(laser.DetectedTarget))
        {
            var immunity = ImmunityLookup[laser.DetectedTarget];
            if (immunity.Counter <= 0)
            {
                var health = HealthLookup[laser.DetectedTarget];
                health.Value -= DeltaTime * laser.DamagePerSecond;
                HealthLookup[laser.DetectedTarget] = health;
            }
        }
    }
}
```

<details>
<summary>Solution</summary>

```csharp
[BurstCompile]
public partial struct DamageJob : IJobEntity
{
    [ReadOnly] public float DeltaTime;
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;  // ReadOnly!
    public ComponentLookup<VehicleHealth> HealthLookup;
    
    public void Execute(in VehicleLaser laser)
    {
        // Early exit
        if (laser.DetectedTarget == Entity.Null) return;
        if (!laser.IsShooting) return;
        
        // Single lookup with TryGet
        if (!HealthLookup.TryGetComponent(laser.DetectedTarget, out var health)) 
            return;
        if (!ImmunityLookup.TryGetComponent(laser.DetectedTarget, out var immunity)) 
            return;
        if (immunity.Counter > 0f) 
            return;
        
        // Apply damage
        health.Value -= DeltaTime * laser.DamagePerSecond;
        HealthLookup[laser.DetectedTarget] = health;
    }
}
```

Changes:
1. Added `[BurstCompile]`
2. Made `ImmunityLookup` ReadOnly
3. Added `[ReadOnly]` to DeltaTime
4. Used `TryGetComponent` instead of `HasComponent` + `[]`
5. Early exits to reduce nesting
</details>

---

## What's Next

**Next Chapter**: [11 - Player Vehicle System](11_player_vehicle_system.md)

We'll do a complete deep dive into the player vehicle implementation with performance analysis.
