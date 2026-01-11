# Chapter 07: Prediction and Interpolation - Complete Guide

## Overview

This chapter provides comprehensive coverage of client-side prediction and interpolation in networked ECS games. These techniques are essential for responsive gameplay despite network latency.

> [!IMPORTANT]
> Without prediction, players would feel 50-200ms of input lag. Without interpolation, other players would appear to teleport. These techniques make multiplayer feel smooth.

---

## Part 1: The Latency Problem

### Why We Need Prediction

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE LATENCY PROBLEM                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  WITHOUT PREDICTION:                                             │
│  ───────────────────                                             │
│                                                                  │
│  Time 0ms:   Player presses W                                   │
│  Time 50ms:  Input reaches server                               │
│  Time 51ms:  Server processes movement                          │
│  Time 100ms: Result reaches client                              │
│  Time 100ms: Player sees movement ← 100ms delay!                │
│                                                                  │
│  At 100ms latency, player feels like they're                    │
│  underwater or moving through mud.                              │
│                                                                  │
│  ─────────────────────────────────────────────────────────────  │
│                                                                  │
│  WITH PREDICTION:                                                │
│  ────────────────                                                │
│                                                                  │
│  Time 0ms:   Player presses W                                   │
│  Time 0ms:   Client predicts movement ← INSTANT response!       │
│  Time 50ms:  Input reaches server                               │
│  Time 51ms:  Server processes movement (authoritative)          │
│  Time 100ms: Client receives confirmation                       │
│  Time 100ms: Client corrects if prediction was wrong            │
│                                                                  │
│  Player feels instant response to their input!                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Prediction vs Interpolation

| Technique | Used For | Trade-off |
|-----------|----------|-----------|
| **Prediction** | Local player, owned entities | Responsive but may need correction |
| **Interpolation** | Other players, remote entities | Smooth but slightly delayed |

---

## Part 2: How Prediction Works

### The Prediction Loop

```
┌─────────────────────────────────────────────────────────────────┐
│                    PREDICTION TIMELINE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SERVER TICK: 100                                               │
│                                                                  │
│  Server receives client inputs up to tick 100                   │
│  Server simulates tick 100                                      │
│  Server sends authoritative state for tick 100                  │
│                                                                  │
│  ─────────────────────────────────────────────────────────────  │
│                                                                  │
│  CLIENT (50ms latency = ~3 ticks ahead at 60Hz)                 │
│                                                                  │
│  Client is currently simulating tick 103                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Tick 100: [Confirmed by server]                          │   │
│  │ Tick 101: [Predicted, awaiting confirmation]             │   │
│  │ Tick 102: [Predicted, awaiting confirmation]             │   │
│  │ Tick 103: [Currently predicting] ← Player sees this      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  When server confirms tick 101:                                  │
│  1. Compare server state with predicted state                   │
│  2. If different: rollback to tick 101, resimulate 102, 103    │
│  3. If same: prediction was correct, continue                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Netcode Prediction Groups

```csharp
// Systems in PredictedSimulationSystemGroup run during prediction
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct MovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // This runs on both client and server
        // Client: runs during prediction (possibly multiple times during rollback)
        // Server: runs once (authoritative)
    }
}
```

### The Simulate Tag

Entities being predicted have the `Simulate` component:

```csharp
// Only runs on entities being actively predicted
[BurstCompile]
[WithAll(typeof(Simulate))]
public partial struct PredictedJob : IJobEntity
{
    public void Execute(ref LocalTransform transform, in PlayerVehicleInput input)
    {
        // Only predicted (owned) entities reach here
    }
}
```

---

## Part 3: Implementing Prediction

### Predicted Movement Example

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]
[WithAll(typeof(Simulate))]  // Only predicted entities
internal partial struct MoveJob : IJobEntity
{
    public float DeltaTime;

    [BurstCompile]
    public void Execute(
        in PlayerVehicleInput controlInput,    // Same input on client & server
        in PlayerVehicleSettings vehicleSettings,
        ref PhysicsVelocity velocity,
        in VehicleHealth health,
        ref VehicleMovementState vehicleMovementState)
    {
        // This exact logic runs on both:
        // - Client: for prediction
        // - Server: for authoritative state
        
        if (health.IsDead == 1)
        {
            velocity.Linear += -math.up() * 20f * DeltaTime;
            return;
        }

        // Deterministic calculation
        float2 smoothedLookVelocity = math.lerp(
            vehicleMovementState.LastLookVelocity,
            controlInput.LookVelocity,
            MathUtilities.GetSharpnessInterpolant(
                vehicleSettings.LookVelocitySharpness, DeltaTime));

        vehicleMovementState.LastLookVelocity = smoothedLookVelocity;

        // Update rotation
        vehicleMovementState.YawRadians += smoothedLookVelocity.x * DeltaTime;
        vehicleMovementState.PitchRadians = math.clamp(
            vehicleMovementState.PitchRadians - smoothedLookVelocity.y * DeltaTime,
            -vehicleSettings.MaxPitchAngle,
            vehicleSettings.MaxPitchAngle);

        // Calculate velocity
        float3 forward = math.forward(vehicleMovementState.GetTargetRotation());
        velocity.Linear = forward * vehicleSettings.MaxSpeed * controlInput.Acceleration;
    }
}
```

### Key Prediction Rules

1. **Deterministic**: Same input must produce same output
2. **No randomness**: Use seeded random based on tick
3. **No side effects**: Don't spawn VFX during prediction
4. **Time-based on tick**: Use fixed delta time, not frame time

---

## Part 4: Misprediction Correction

### What Causes Mispredictions?

```
┌─────────────────────────────────────────────────────────────────┐
│                    MISPREDICTION CAUSES                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. EXTERNAL EVENTS                                              │
│     Client didn't know about:                                   │
│     • Another player's shot hitting you                         │
│     • Collision with object that spawned                        │
│     • Server applying damage/buff                               │
│                                                                  │
│  2. PACKET LOSS                                                  │
│     Client's input didn't reach server:                         │
│     • Server used different input than client predicted with    │
│                                                                  │
│  3. TIMING DIFFERENCES                                           │
│     Slight tick synchronization issues:                         │
│     • Usually corrected within 1-2 ticks                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Smoothing Corrections

When misprediction is detected, you can smooth the correction:

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/MegacitySmoothing.cs

/// <summary>
/// Custom smoothing for player vehicle prediction corrections.
/// </summary>
public struct MegacityMetroSmoothingAction
{
    /// <summary>
    /// Function pointer for the smoothing action.
    /// </summary>
    public static readonly PortableFunctionPointer<SmoothingActionDelegate> Action =
        new PortableFunctionPointer<SmoothingActionDelegate>(SmoothingAction);

    [BurstCompile(DisableDirectCall = true)]
    private static void SmoothingAction(
        IntPtr currentDataPtr,      // Current predicted state
        IntPtr previousDataPtr,     // Server's authoritative state
        IntPtr userdataPtr)
    {
        // Get typed references
        ref var currentData = ref UnsafeUtility.AsRef<LocalTransform>(currentDataPtr.ToPointer());
        ref var previousData = ref UnsafeUtility.AsRef<LocalTransform>(previousDataPtr.ToPointer());
        ref var userData = ref UnsafeUtility.AsRef<UserData>(userdataPtr.ToPointer());

        // Calculate position error
        float3 error = currentData.Position - previousData.Position;
        float errorDistance = math.length(error);

        // If error is too large, just teleport (don't smooth)
        if (errorDistance > SmoothingParameters.MaxDistance.Data)
        {
            currentData = previousData;
            return;
        }

        // Smooth correction over time
        float smoothingFactor = math.min(
            1f,
            userData.DeltaTime / SmoothingParameters.SmoothingDelta.Data);

        currentData.Position = math.lerp(
            currentData.Position,
            previousData.Position,
            smoothingFactor);

        // Rotation can usually snap (less noticeable)
        currentData.Rotation = previousData.Rotation;
    }

    private struct UserData
    {
        public float DeltaTime;
    }
}
```

### Registering Custom Smoothing

```csharp
// From: Assets/Scripts/Gameplay/Client/Netcode/ClientInGame.cs

public void OnUpdate(ref SystemState state)
{
    // Get the smoothing singleton
    var smoothing = SystemAPI.GetSingletonRW<GhostPredictionSmoothing>();

    // Register our custom smoothing action for LocalTransform
    smoothing.ValueRW.RegisterSmoothingAction<LocalTransform>(
        EntityManager.GetComponentTypeHandle<LocalTransform>(true),
        MegacityMetroSmoothingAction.Action);
}
```

---

## Part 5: How Interpolation Works

### The Interpolation Buffer

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTERPOLATION TIMELINE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SERVER sends snapshots every tick:                              │
│  Tick 100: Position (10, 0, 0)                                  │
│  Tick 101: Position (10.5, 0, 0)                                │
│  Tick 102: Position (11, 0, 0)                                  │
│  Tick 103: Position (11.5, 0, 0)                                │
│                                                                  │
│  CLIENT receives them (with latency):                            │
│  Time 0ms: Receives tick 100, 101    ← Buffered                 │
│  Time 16ms: Receives tick 102        ← Buffered                 │
│  Time 32ms: Receives tick 103        ← Buffered                 │
│                                                                  │
│  CLIENT displays with delay (interpolation buffer):              │
│  Time 32ms: Currently displaying tick 100                       │
│  Time 48ms: Interpolating tick 100 → 101                        │
│  Time 64ms: Interpolating tick 101 → 102                        │
│                                                                  │
│  Result: Smooth movement, ~2 ticks behind server                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Interpolation vs Prediction Comparison

```
┌─────────────────────────────────────────────────────────────────┐
│             PREDICTED vs INTERPOLATED GHOSTS                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  LOCAL PLAYER (Predicted)        OTHER PLAYERS (Interpolated)   │
│  ────────────────────────        ───────────────────────────    │
│                                                                  │
│  Input at tick 103               No local input                  │
│         ↓                                                        │
│  Predict result                  Receive snapshots               │
│         ↓                                 ↓                      │
│  Display at tick 103             Display at tick 100-101         │
│  (ahead of server)               (behind server)                 │
│                                                                  │
│  Feels: Instant response         Feels: Smooth movement         │
│  Risk: Misprediction             Risk: Slightly stale           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Part 6: Implementing Interpolation

### Interpolated Entity Job

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

/// <summary>
/// Handles rotation for interpolated (non-predicted) vehicles.
/// Uses the interpolated VehicleMovementState from netcode.
/// </summary>
[WithNone(typeof(Simulate))]         // NOT predicted
[WithAll(typeof(GhostInstance))]     // Is a ghost
[BurstCompile]
internal partial struct InterpolatedVehicleRotationJob : IJobEntity
{
    [BurstCompile]
    private void Execute(
        ref LocalTransform transform,
        in VehicleMovementState vehicleMovementState)
    {
        // VehicleMovementState is already interpolated by netcode
        // We just apply the interpolated rotation
        transform.Rotation = vehicleMovementState.GetTargetRotation();
    }
}
```

### GhostField Smoothing

```csharp
// Configure interpolation behavior per field
public struct VehicleMovementState : IComponentData
{
    [GhostField(Smoothing = SmoothingAction.Interpolate)]  // Smooth interpolation
    public float PitchRadians;

    [GhostField(Smoothing = SmoothingAction.Interpolate)]
    public float YawRadians;

    [GhostField(Smoothing = SmoothingAction.Interpolate)]
    public float RollRadians;

    [GhostField(Smoothing = SmoothingAction.Clamp)]  // No interpolation
    public int DiscreteValue;
}
```

### Interpolation Delay Query

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/Jobs/LaserJob.cs

public void Execute(
    in CommandDataInterpolationDelay interpolationDelay,
    ref VehicleLaser laser)
{
    // Get the correct physics world for this entity's time
    // (interpolated entities are in the past)
    CollisionHistory.GetCollisionWorldFromTick(
        PredictingTick,
        interpolationDelay.Delay,  // Account for interpolation delay
        ref PhysicsWorld,
        out var collisionWorld);
    
    // Raycast against the appropriate historical collision world
    // This ensures shots hit where the target appeared, not where it is now
}
```

---

## Part 7: Lag Compensation

### The Hit Registration Problem

```
┌─────────────────────────────────────────────────────────────────┐
│                    LAG COMPENSATION                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  THE PROBLEM:                                                    │
│  ────────────                                                    │
│  You (Client A) see Enemy (Client B) at position X              │
│  You shoot at position X                                        │
│  But Enemy is actually at position Y (50ms ahead)               │
│  Your shot misses even though it looked perfect!                │
│                                                                  │
│  THE SOLUTION (Server Lag Compensation):                        │
│  ──────────────────────────────────────                          │
│  Server knows your view is 50ms behind                          │
│  Server "rewinds" Enemy to where YOU saw them                   │
│  Server checks if shot would hit at THAT position               │
│  Result: Shots hit where you aimed!                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Implementing Lag Compensation

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/Jobs/LaserJob.cs

[BurstCompile]
public partial struct LaserJob : IJobEntity
{
    // Historical physics data for lag compensation
    [ReadOnly] public PhysicsWorldHistorySingleton CollisionHistory;
    [ReadOnly] public PhysicsWorld PhysicsWorld;
    [ReadOnly] public NetworkTick PredictingTick;

    public void Execute(
        in Entity entity,
        in LocalToWorld localToWorld,
        in CommandDataInterpolationDelay interpolationDelay,
        ref VehicleLaser laser,
        in PlayerVehicleInput input)
    {
        if (!input.Shoot || laser.Energy <= 0)
            return;

        // Get physics world from the appropriate tick
        // This "rewinds" time for hit detection
        CollisionHistory.GetCollisionWorldFromTick(
            PredictingTick,
            interpolationDelay.Delay,  // How far behind this client is
            ref PhysicsWorld,
            out var collisionWorld);

        // Raycast against historical world
        float3 laserStart = laser.GetLaserStartPoint(localToWorld);
        float3 laserDir = localToWorld.Forward;

        if (collisionWorld.CastRay(new RaycastInput
        {
            Start = laserStart,
            End = laserStart + laserDir * laser.Range,
            Filter = laser.VehiclesFilter
        }, out var hit))
        {
            // Hit detected against where target WAS when shooter fired
            laser.DetectedTarget = hit.Entity;
        }
    }
}
```

---

## Part 8: Common Patterns

### Pattern 1: Prediction-Only VFX

```csharp
// VFX should NOT run during rollback resimulation
// Only spawn on presentation phase

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
[UpdateInGroup(typeof(PresentationSystemGroup))]  // After prediction settles
public partial struct LaserVFXSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Safe to spawn VFX here - runs once per frame
        foreach (var (laser, transform) in 
            SystemAPI.Query<RefRO<VehicleLaser>, RefRO<LocalToWorld>>())
        {
            if (laser.ValueRO.IsShooting == 1)
            {
                SpawnLaserBeam(transform.ValueRO.Position, laser.ValueRO.TargetPoint);
            }
        }
    }
}
```

### Pattern 2: Separating Predicted and Interpolated

```csharp
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct VehicleRotationSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Job for predicted (owned) entities
        state.Dependency = new ReconstructVehicleRotationJob()
            .ScheduleParallel(state.Dependency);

        // Job for interpolated (others') entities
        state.Dependency = new InterpolatedVehicleRotationJob()
            .ScheduleParallel(state.Dependency);
    }
}

[WithAll(typeof(Simulate))]  // Predicted
partial struct ReconstructVehicleRotationJob : IJobEntity { }

[WithNone(typeof(Simulate))]  // Interpolated
[WithAll(typeof(GhostInstance))]
partial struct InterpolatedVehicleRotationJob : IJobEntity { }
```

### Pattern 3: Server Authority Check

```csharp
public void OnUpdate(ref SystemState state)
{
    // Only server applies authoritative damage
    bool isServer = state.WorldUnmanaged.IsServer();
    
    foreach (var (health, entity) in 
        SystemAPI.Query<RefRW<VehicleHealth>>().WithEntityAccess())
    {
        if (health.ValueRO.Value <= 0)
        {
            if (isServer)
            {
                // Server: Actually kill the player
                health.ValueRW.IsDead = 1;
            }
            // Client: Prediction will be corrected by server
        }
    }
}
```

---

## Summary

### Prediction Checklist

- [ ] Use `[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]`
- [ ] Use `[WithAll(typeof(Simulate))]` for predicted entities
- [ ] Keep simulation deterministic (same input = same output)
- [ ] No randomness (use seeded random from tick)
- [ ] No VFX spawning in prediction (use presentation phase)
- [ ] Register custom smoothing if needed

### Interpolation Checklist

- [ ] Use `[WithNone(typeof(Simulate))]` for interpolated entities
- [ ] Configure `GhostField` smoothing appropriately
- [ ] Account for interpolation delay in hit detection

### Quick Reference

| Scenario | Use |
|----------|-----|
| Local player movement | Prediction |
| Local player shooting | Prediction |
| Other player movement | Interpolation |
| Other player visuals | Interpolation |
| Authoritative damage | Server only |
| VFX/Audio | Presentation phase |

---

## Exercises

### Exercise 1: Identify Issues

What's wrong with this predicted system?

```csharp
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct BrokenPredictionSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var transform in SystemAPI.Query<RefRW<LocalTransform>>())
        {
            var random = new Unity.Mathematics.Random((uint)System.DateTime.Now.Ticks);
            transform.ValueRW.Position += random.NextFloat3() * 0.1f;
            
            SpawnParticles(transform.ValueRO.Position);
        }
    }
}
```

<details>
<summary>Solution</summary>

Issues:
1. **Non-deterministic random**: Uses system time, different on client/server
2. **No Simulate filter**: Processes all entities, not just predicted ones
3. **VFX in prediction**: `SpawnParticles` will duplicate during rollback

Fixed:
```csharp
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct FixedPredictionSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        var tick = SystemAPI.GetSingleton<NetworkTime>().ServerTick;
        
        foreach (var (transform, entity) in 
            SystemAPI.Query<RefRW<LocalTransform>>()
                .WithAll<Simulate>()  // Only predicted
                .WithEntityAccess())
        {
            // Deterministic random based on tick and entity
            var random = new Unity.Mathematics.Random(
                (uint)(tick.TickIndexForValidTick + entity.Index));
            transform.ValueRW.Position += random.NextFloat3() * 0.1f;
        }
        
        // VFX spawned separately in PresentationSystemGroup
    }
}
```
</details>

---

## What's Next

**Next Chapter**: [08 - Design Patterns](08_design_patterns.md)

We'll explore common ECS design patterns used in Megacity Metro.
