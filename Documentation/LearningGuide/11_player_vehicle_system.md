# Chapter 11: Player Vehicle System Deep Dive

## Overview

This chapter provides a comprehensive analysis of the player vehicle implementation in Megacity Metro, tracing the complete flow from input collection to physics integration.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    PLAYER VEHICLE FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │   INPUT     │───▶│  MOVEMENT   │───▶│      PHYSICS        │ │
│  │  COLLECTION │    │  PROCESSING │    │    INTEGRATION      │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│        │                  │                      │              │
│        ▼                  ▼                      ▼              │
│  PlayerVehicleInput  VehicleMovementState   PhysicsVelocity    │
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │   HEALTH    │───▶│  ROTATION   │───▶│      CAMERA         │ │
│  │  & IMMUNITY │    │RECONSTRUCTION│   │     FOLLOWING       │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Component Architecture

### Player Entity Components

A player vehicle entity has the following components:

```csharp
// Core gameplay
VehicleHealth           // Health, death state
VehicleLaser            // Weapon config and state
VehicleMovementState    // Rotation (pitch, yaw, roll)
PlayerVehicleInput      // Current input
PlayerVehicleSettings   // Movement configuration

// Identity
PlayerName              // Display name
PlayerScore             // Score, kills
PlayerPlatform          // Device type

// Protection
Immunity                // Spawn invulnerability

// Physics
LocalTransform          // Position, rotation
PhysicsVelocity         // Linear/angular velocity
PhysicsMass             // Mass properties
PhysicsCollider         // Collision shape

// Networking
GhostOwner              // Network owner ID
WeaponShotIgnoredEntity // Buffer: ignored in raycasts
```

### Input Component

```csharp
// From: Assets/Scripts/Components/Gameplay/Player/Input/PlayerVehicleInput.cs

[GhostComponent(PrefabType = GhostPrefabType.AllPredicted)]
public struct PlayerVehicleInput : IInputComponentData
{
    public float2 LookVelocity;        // Mouse/stick input
    public float AimAssistSensitivity; // Auto-aim strength
    public float Acceleration;          // Forward/backward
    public float Roll;                  // Manual roll
    public bool Shoot;                  // Fire laser
    public bool Cheat_1;               // Debug: self-damage
}
```

### Settings Component

```csharp
public struct PlayerVehicleSettings : IComponentData
{
    public float Acceleration;           // Forward acceleration
    public float Deceleration;           // Braking strength
    public float MaxSpeed;               // Speed cap
    public float SteeringSpeed;          // Turn rate
    public float MaxPitchAngle;          // Look up/down limit
    public float LookVelocitySharpness;  // Input smoothing
    public float RollAccumulationSpeed;  // Auto-roll from turns
    public float ManualRollSpeed;        // Player-controlled roll
    public float RollRestitutionSpeed;   // Roll return to center
    public float YawSpeedForMaxRoll;     // Full roll at this turn speed
    public bool InvertPitch;             // Invert vertical look
    
    // Camera
    public float TargetFollowDamping;    // Camera smoothness
    public float TargetSqLerpThreshold;  // Camera snap distance
}
```

### Movement State Component

```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleMovementState.cs

[GhostComponent]
public struct VehicleMovementState : IComponentData
{
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float PitchRadians;
    
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float YawRadians;
    
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float RollRadians;
    
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float BaseRoll;
    
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float RollAccumulationFromTurn;
    
    [GhostField(Quantization = 1000, Smoothing = SmoothingAction.Interpolate)] 
    public float2 LastLookVelocity;

    // Convert Euler to quaternion
    public quaternion CalculateTargetRotation()
    {
        return quaternion.Euler(PitchRadians, YawRadians, RollRadians);
    }

    // Set from quaternion
    public static void SetRotation(ref VehicleMovementState state, quaternion rotation)
    {
        float3 euler = MathUtilities.ToEuler(rotation);
        state.PitchRadians = euler.x;
        state.YawRadians = euler.y;
        state.RollRadians = euler.z;
    }
}
```

---

## Authoring Setup

```csharp
// From: Assets/Scripts/Authoring/Player/PlayerVehicleControllerAuthoring.cs

public class PlayerVehicleControllerAuthoring : MonoBehaviour
{
    [Header("Speed")]
    public float Acceleration = 5.0f;
    public float Deceleration = 10.0f;
    public float MaxSpeed = 50f;

    [Header("Rotation")]
    public float SteeringSpeed = 5.0f;
    public float LookVelocitySharpness = 10.0f;
    public float MaxPitchAngle = 89f;
    // ... more settings

    [Header("Laser")]
    public LayerMask VehiclesPhysicsCategory;
    public float DamagePerSecond = 50f;
    public float LaserRange = 150f;
    // ... weapon settings

    public class PlayerVehicleControllerBaker : Baker<PlayerVehicleControllerAuthoring>
    {
        public override void Bake(PlayerVehicleControllerAuthoring authoring)
        {
            var entity = GetEntity(authoring.gameObject, TransformUsageFlags.Dynamic);

            // Add all components
            AddComponent(entity, new VehicleLaser { /* ... */ });
            AddBuffer<WeaponShotIgnoredEntity>(entity);
            AddComponent(entity, new VehicleHealth { Value = 100 });
            AddComponent(entity, new PlayerScore { Value = 0 });
            AddComponent(entity, new Immunity { Duration = authoring.ImmunityDuration });
            AddComponent(entity, new PlayerVehicleInput { /* zero */ });
            AddComponent(entity, new PlayerVehicleSettings { /* from authoring */ });
            
            // Initialize rotation from GameObject transform
            VehicleMovementState vehicleState = new VehicleMovementState();
            VehicleMovementState.SetRotation(ref vehicleState, authoring.transform.rotation);
            AddComponent(entity, vehicleState);
        }
    }
}
```

---

## Input Collection

### Client Input System

```csharp
// From: Assets/Scripts/Gameplay/Client/Player/PlayerVehicleInputSystem.cs

[WorldSystemFilter(WorldSystemFilterFlags.ClientSimulation)]
[UpdateInGroup(typeof(GhostInputSystemGroup))]
public partial class PlayerVehicleInputSystemBase : SystemBase
{
    protected GameplayInputActions m_GameplayInputActions;
    
    protected override void OnCreate()
    {
        m_GameplayInputActions = new GameplayInputActions();
        m_GameplayInputActions.Enable();
        m_GameplayInputActions.GamePlay.Enable();
    }

    protected override void OnUpdate()
    {
        var gameplayInput = m_GameplayInputActions.GamePlay;
        
        // Read input from hardware
        float acceleration = gameplayInput.Move.ReadValue<float>();
        float roll = gameplayInput.Roll.ReadValue<float>();
        bool shoot = gameplayInput.Fire.IsPressed();
        
        // Mouse/touch input with sensitivity
        float2 lookInput = GetLookInput(gameplayInput);
        
        // Apply control settings
        if (SystemAPI.TryGetSingleton<ControlSettings>(out var settings))
        {
            if (settings.InverseLookHorizontal)
                lookInput.y = -lookInput.y;
            if (settings.InverseLookVertical)
                lookInput.x = -lookInput.x;
        }
        
        // Package input
        var collectedInput = new PlayerVehicleInput
        {
            Acceleration = acceleration,
            Roll = roll,
            LookVelocity = lookInput,
            Shoot = shoot,
            AimAssistSensitivity = settings.AimAssistanceSensitivity
        };

        // Schedule job to apply input to entity
        var job = new PlayerVehicleInputJob { CollectedInput = collectedInput };
        job.Schedule();
    }
}
```

### Input Application Job

```csharp
// Job applies collected input to the player entity
[BurstCompile]
[WithAll(typeof(GhostOwnerIsLocal))]  // Only local player
public partial struct PlayerVehicleInputJob : IJobEntity
{
    public PlayerVehicleInput CollectedInput;

    public void Execute(ref PlayerVehicleInput input)
    {
        input = CollectedInput;
    }
}
```

---

## Movement Processing

### MoveJob

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
internal partial struct MoveJob : IJobEntity
{
    public float DeltaTime;

    public void Execute(
        in PlayerVehicleInput controlInput,
        in PlayerVehicleSettings vehicleSettings,
        ref PhysicsVelocity velocity,
        in VehicleHealth health,
        ref VehicleMovementState vehicleMovementState)
    {
        // Dead vehicles just fall
        if (health.IsDead == 1)
        {
            velocity.Linear += -math.up() * 20f * DeltaTime;
            return;
        }

        // Smooth input
        float2 smoothedLookVelocity = math.lerp(
            vehicleMovementState.LastLookVelocity, 
            controlInput.LookVelocity, 
            MathUtilities.GetSharpnessInterpolant(
                vehicleSettings.LookVelocitySharpness, DeltaTime));
        vehicleMovementState.LastLookVelocity = smoothedLookVelocity;

        // Apply rotation
        float rotationSpeed = 0.01f * vehicleSettings.SteeringSpeed;
        
        // Pitch (look up/down)
        vehicleMovementState.PitchRadians = math.clamp(
            vehicleMovementState.PitchRadians + 
                (smoothedLookVelocity.x * rotationSpeed * DeltaTime),
            -math.radians(vehicleSettings.MaxPitchAngle),
            math.radians(vehicleSettings.MaxPitchAngle));
        
        // Yaw (turn left/right)
        vehicleMovementState.YawRadians += 
            smoothedLookVelocity.y * rotationSpeed * DeltaTime;

        // Roll from turning (banking)
        float yawSpeed = math.abs(smoothedLookVelocity.y);
        float rollFromTurn = math.sign(smoothedLookVelocity.y) * 
            math.min(yawSpeed / vehicleSettings.YawSpeedForMaxRoll, 1f) * 
            vehicleSettings.RollAccumulationSpeed;
        vehicleMovementState.RollAccumulationFromTurn = math.lerp(
            vehicleMovementState.RollAccumulationFromTurn,
            rollFromTurn,
            MathUtilities.GetSharpnessInterpolant(5f, DeltaTime));

        // Manual roll
        vehicleMovementState.BaseRoll += 
            controlInput.Roll * vehicleSettings.ManualRollSpeed * DeltaTime;
        vehicleMovementState.BaseRoll = math.lerp(
            vehicleMovementState.BaseRoll, 0f,
            MathUtilities.GetSharpnessInterpolant(
                vehicleSettings.RollRestitutionSpeed, DeltaTime));

        // Combine roll
        vehicleMovementState.RollRadians = 
            vehicleMovementState.BaseRoll + 
            vehicleMovementState.RollAccumulationFromTurn;

        // Apply acceleration
        quaternion rotation = vehicleMovementState.CalculateTargetRotation();
        float3 forward = math.mul(rotation, math.forward());
        
        if (controlInput.Acceleration > 0)
        {
            velocity.Linear += forward * 
                controlInput.Acceleration * 
                vehicleSettings.Acceleration * DeltaTime;
        }
        else if (controlInput.Acceleration < 0)
        {
            velocity.Linear += forward * 
                controlInput.Acceleration * 
                vehicleSettings.Deceleration * DeltaTime;
        }

        // Speed limit
        float speed = math.length(velocity.Linear);
        if (speed > vehicleSettings.MaxSpeed)
        {
            velocity.Linear = 
                math.normalize(velocity.Linear) * vehicleSettings.MaxSpeed;
        }
    }
}
```

---

## Rotation Reconstruction

After movement processing, we need to apply the Euler rotation to the transform:

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
internal partial struct ReconstructVehicleRotationJob : IJobEntity
{
    public void Execute(
        in VehicleMovementState vehicleMovementState, 
        ref LocalTransform localTransform)
    {
        localTransform.Rotation = vehicleMovementState.CalculateTargetRotation();
    }
}

// For interpolated (remote) vehicles
[BurstCompile]
[WithDisabled(typeof(GhostOwnerIsLocal))]
internal partial struct InterpolatedVehicleRotationJob : IJobEntity
{
    public void Execute(
        Entity entity, 
        in VehicleMovementState vehicleMovementState, 
        ref LocalTransform localTransform)
    {
        localTransform.Rotation = vehicleMovementState.CalculateTargetRotation();
    }
}
```

---

## Physics Integration

### ApplyVehicleRotationAsVelocityJob

Converts rotation changes to angular velocity for physics:

```csharp
[BurstCompile]
[WithAll(typeof(Simulate))]
partial struct ApplyVehicleRotationAsVelocityJob : IJobEntity
{
    public float DeltaTime;
    public float InvDeltaTime;

    public void Execute(
        in VehicleMovementState vehicleMovementState,
        in LocalTransform localTransform,
        ref PhysicsVelocity velocity)
    {
        quaternion targetRotation = vehicleMovementState.CalculateTargetRotation();
        quaternion currentRotation = localTransform.Rotation;
        
        // Calculate rotation difference
        quaternion deltaRotation = math.mul(
            targetRotation, 
            math.inverse(currentRotation));
        
        // Convert to angular velocity
        float angle;
        float3 axis;
        MathUtilities.ToAxisAngle(deltaRotation, out axis, out angle);
        
        velocity.Angular = axis * angle * InvDeltaTime;
    }
}
```

---

## Health and Immunity

```csharp
// From: Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
internal partial struct HealthAndImmunityJob : IJobEntity
{
    public float DeltaTime;

    public void Execute(ref VehicleHealth health, ref Immunity immunity)
    {
        // Count down immunity
        if (immunity.Counter > 0f)
        {
            immunity.Counter -= DeltaTime;
        }
        
        // Death detection
        if (math.abs(health.Value) < 0.01f && health.IsDead == 0)
        {
            health.IsDead = 1;
            health._deathTimer = 5f;  // 5 second respawn
        }

        // Death countdown
        if (health.IsDead == 1)
        {
            health._deathTimer -= DeltaTime;
            
            // Respawn
            if (health._deathTimer <= 0)
            {
                health.Value = 100;
                health.IsDead = 0;
                immunity.Counter = immunity.Duration;  // Spawn protection
            }
        }
    }
}
```

---

## System Execution Order

```
GhostInputSystemGroup
├── PlayerVehicleInputSystemBase      [Client: Collect input]
│
PredictedSimulationSystemGroup
├── PlayerVehicleControlSystem        [Mix: Orchestrate jobs]
│   ├── MoveJob                       [Process movement]
│   ├── HealthAndImmunityJob          [Update health/immunity]
│   ├── ReconstructVehicleRotationJob [Apply rotation]
│   └── ApplyVehicleRotationAsVelocityJob [Physics integration]
│
FixedStepSimulationSystemGroup
└── PhysicsSystemGroup                [Unity Physics]
```

---

## Network Synchronization

### What Gets Synced

| Component | Synced Fields |
|-----------|---------------|
| `PlayerVehicleInput` | All (IInputComponentData) |
| `VehicleMovementState` | All rotations with interpolation |
| `VehicleHealth` | Value, IsDead, LookAtEnemyDegrees |
| `VehicleLaser` | Energy, IsShooting, DetectedTarget |
| `LocalTransform` | Position, Rotation (via Ghost) |

### Custom Smoothing

```csharp
// Client registers custom smoothing for prediction error correction
smoothing.ValueRW.RegisterSmoothingAction<LocalTransform>(
    state.EntityManager,
    MegacityMetroSmoothingAction.Action);
```

---

## Data Flow Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                         INPUT PHASE                               │
│  Keyboard/Mouse ──▶ Input Actions ──▶ PlayerVehicleInput         │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                       MOVEMENT PHASE                              │
│  PlayerVehicleInput ─┬──▶ VehicleMovementState (rotate)          │
│  PlayerVehicleSettings│                                           │
│                       └──▶ PhysicsVelocity (accelerate)          │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                       PHYSICS PHASE                               │
│  VehicleMovementState ──▶ LocalTransform.Rotation                │
│  PhysicsVelocity ────────▶ LocalTransform.Position               │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                     RENDERING PHASE                               │
│  LocalTransform ──▶ GPU Mesh Rendering                           │
│  Camera follows LocalTransform                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## Summary

### Component Flow

1. **Input** → `PlayerVehicleInput`
2. **Settings** + Input → `VehicleMovementState` + `PhysicsVelocity`
3. **Movement State** → `LocalTransform.Rotation`
4. **Physics** updates `LocalTransform.Position`

### Job Responsibilities

| Job | Responsibility |
|-----|----------------|
| `PlayerVehicleInputJob` | Apply collected input |
| `MoveJob` | Calculate movement/rotation |
| `HealthAndImmunityJob` | Health, death, respawn |
| `ReconstructVehicleRotationJob` | Euler → Quaternion |
| `ApplyVehicleRotationAsVelocityJob` | Rotation → Angular velocity |

---

## Exercises

### Exercise 1: Trace Input
Follow the keyboard input from pressing 'W' to the vehicle moving forward.

### Exercise 2: Add a Feature
Design how you would add a boost ability:
- What component(s) needed?
- Which job(s) modified?
- Network sync considerations?

### Exercise 3: Debug the Flow
If the vehicle doesn't rotate:
1. What components to check?
2. What systems to verify?
3. What could cause the issue?

---

## What's Next

**Next Chapter**: [12 - Shooting System](12_shooting_system.md)

We'll analyze the laser weapon implementation including targeting and damage.
