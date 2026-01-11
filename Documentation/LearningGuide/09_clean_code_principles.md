# Chapter 09: Clean Code Principles in ECS - Complete Guide

## Overview

This chapter provides a comprehensive exploration of clean code principles adapted for Entity Component System architecture. We'll cover SOLID principles, naming conventions, code organization, documentation standards, refactoring techniques, and code review practices.

> [!IMPORTANT]
> Clean code in ECS isn't about applying OOP rules blindly—it's about adapting proven principles to data-oriented design for maintainable, scalable systems.

---

## Part 1: SOLID Principles in ECS

SOLID principles, originally defined for OOP, require thoughtful adaptation for ECS. Let's explore each principle in depth.

### Single Responsibility Principle (SRP)

#### The Principle
> "A class should have one, and only one, reason to change."

#### In ECS Context
> "A **component** should hold one cohesive concept. A **system** should process one behavior."

#### Component SRP in Practice

**❌ Violation: Multi-purpose Component**
```csharp
// BAD: This component has multiple reasons to change
public struct Vehicle : IComponentData
{
    // Reason 1: Health system changes (damage formula changes)
    public float Health;
    public float MaxHealth;
    public float HealthRegenRate;
    
    // Reason 2: Movement system changes (physics model changes)
    public float Speed;
    public float MaxSpeed;
    public float Acceleration;
    public float TurnRate;
    
    // Reason 3: Combat system changes (weapon balancing)
    public float BaseDamage;
    public float CritChance;
    public float CritMultiplier;
    
    // Reason 4: UI system changes (display requirements)
    public int DisplayScore;
    public FixedString32Bytes Rank;
}
// Problems:
// 1. Health balance change requires touching combat code
// 2. Adding new weapon stats affects queries for health
// 3. Changing speed calculations loads all combat data
// 4. UI changes could break gameplay systems
```

**✅ Solution: Focused Components**
```csharp
// GOOD: Each component has one reason to change

/// <summary>
/// Vehicle health for damage and death logic.
/// Changes when: Damage formula or death mechanics change.
/// </summary>
public struct VehicleHealth : IComponentData
{
    [GhostField(Quantization = 1000)] 
    public float Value;
    [GhostField] 
    public byte IsDead;
}

/// <summary>
/// Vehicle movement parameters.
/// Changes when: Physics model or feel tuning changes.
/// </summary>
public struct VehicleMovement : IComponentData
{
    public float Speed;
    public float MaxSpeed;
    public float Acceleration;
}

/// <summary>
/// Weapon configuration and state.
/// Changes when: Combat balancing changes.
/// </summary>
public struct VehicleLaser : IComponentData
{
    public float DamagePerSecond;
    public float Energy;
    public float Range;
}

/// <summary>
/// Player scoring data.
/// Changes when: Scoring rules change.
/// </summary>
public struct PlayerScore : IComponentData
{
    public int Value;
    public int Kills;
}
```

#### System SRP in Practice

**❌ Violation: Do-Everything System**
```csharp
// BAD: System does everything related to players
public partial struct PlayerUpdateSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (health, movement, score, laser, entity) in 
            SystemAPI.Query<RefRW<VehicleHealth>, RefRW<VehicleMovement>, 
                           RefRW<PlayerScore>, RefRW<VehicleLaser>>()
            .WithEntityAccess())
        {
            // Movement logic
            ApplyInput(ref movement);
            UpdatePhysics(ref movement);
            
            // Health logic
            ApplyDamage(ref health);
            CheckDeath(ref health);
            
            // Shooting logic
            ProcessLaser(ref laser);
            
            // Scoring logic
            UpdateScore(ref score);
        }
    }
}
// Problems:
// 1. Single massive query loads everything
// 2. Can't run movement and shooting in parallel
// 3. Hard to test individual behaviors
// 4. Difficult to understand what the system does
```

**✅ Solution: Focused Systems**
```csharp
// GOOD: Each system has one responsibility

/// <summary>
/// Processes player input and updates movement state.
/// Single responsibility: Input → Movement
/// </summary>
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct PlayerMovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        new MoveJob 
        { 
            DeltaTime = SystemAPI.Time.DeltaTime 
        }.ScheduleParallel();
    }
}

/// <summary>
/// Handles damage application and death detection.
/// Single responsibility: Damage → Health state
/// </summary>
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
[UpdateAfter(typeof(ShootingSystem))]
public partial struct HealthSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        new HealthAndImmunityJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime
        }.ScheduleParallel();
    }
}

/// <summary>
/// Processes laser targeting and hit detection.
/// Single responsibility: Input → Target acquisition
/// </summary>
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct ShootingSystem : ISystem { /* ... */ }

/// <summary>
/// Updates score based on damage dealt and kills.
/// Single responsibility: Events → Score updates
/// </summary>
[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ScoringSystem : ISystem { /* ... */ }

// Benefits:
// 1. Each system can run in parallel where dependencies allow
// 2. Easy to understand: "ShootingSystem handles shooting"
// 3. Easy to test: Mock only shooting-related components
// 4. Easy to modify: Change scoring without touching movement
```

#### Quick Test for SRP

Ask yourself:
1. **Components**: "What would require me to change this component?"
   - If more than one answer → split it
2. **Systems**: "In one sentence, what does this system do?"
   - If you need "and" → split it

---

### Open/Closed Principle (OCP)

#### The Principle
> "Software entities should be open for extension, but closed for modification."

#### In ECS Context
> "Add new behaviors by **creating new systems/components**, not by modifying existing ones."

#### Extension Through New Components

**❌ Violation: Modifying Existing Code**
```csharp
// Original VehicleHealth component
public struct VehicleHealth : IComponentData
{
    public float Value;
}

// BAD: Modifying existing component for shields
public struct VehicleHealth : IComponentData
{
    public float Value;
    public float Shield;         // Added!
    public float MaxShield;      // Added!
    public float ShieldRegen;    // Added!
}

// Now we must modify:
// 1. All systems that use VehicleHealth
// 2. All authoring components
// 3. All tests
// 4. Potentially serialization
```

**✅ Solution: Extension Through New Components**
```csharp
// GOOD: Original component unchanged
public struct VehicleHealth : IComponentData
{
    public float Value;
}

// NEW: Shield as separate component
public struct Shield : IComponentData
{
    public float Value;
    public float MaxValue;
    public float RegenRate;
}

// NEW: System to process shields
[UpdateBefore(typeof(DamageSystem))]
public partial struct ShieldSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // Entities WITH Shield get shield processing
        // Entities WITHOUT Shield work exactly as before
    }
}
```

#### Extension Through New Systems

```csharp
// Original movement system - don't modify
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct MovementSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Basic movement
    }
}

// EXTENSION: New system for boost feature
[UpdateAfter(typeof(MovementSystem))]
public partial struct SpeedBoostSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Only affects entities WITH SpeedBoost component
        foreach (var (movement, boost) in 
            SystemAPI.Query<RefRW<VehicleMovement>, RefRO<SpeedBoost>>())
        {
            movement.ValueRW.Speed *= boost.ValueRO.Multiplier;
        }
    }
}

// Benefits:
// 1. Original MovementSystem untouched
// 2. Boost is opt-in (add component to enable)
// 3. Easy to remove boost feature (delete one system)
// 4. Easy to test boost independently
```

#### OCP Pattern: Feature Toggles via Tags

```csharp
// Features controlled by tag presence
public struct FeatureDoubleJump : IComponentData { }
public struct FeatureDash : IComponentData { }
public struct FeatureGlide : IComponentData { }

// Each feature has its own system
[WithAll(typeof(FeatureDoubleJump))]
public partial struct DoubleJumpJob : IJobEntity { }

[WithAll(typeof(FeatureDash))]
public partial struct DashJob : IJobEntity { }

[WithAll(typeof(FeatureGlide))]
public partial struct GlideJob : IJobEntity { }

// Adding features = Adding components
// No existing code modification required
```

---

### Liskov Substitution Principle (LSP)

#### The Principle
> "Objects of a superclass should be replaceable with objects of a subclass without affecting correctness."

#### In ECS Context
> "Entities with substitutable component combinations should work interchangeably in queries."

#### LSP Through Component Contracts

**The Contract**: Any entity with `VehicleHealth` can be damaged.

```csharp
// Contract: VehicleHealth means "can take damage"
public struct VehicleHealth : IComponentData
{
    public float Value;
}

// System works with ANY entity that has VehicleHealth
public partial struct DamageSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
        {
            // Works for:
            // - Player vehicles
            // - Enemy vehicles
            // - Destructible obstacles
            // - Anything with VehicleHealth
        }
    }
}

// All these work correctly with DamageSystem:
// Player Entity: [VehicleHealth, PlayerScore, PlayerVehicleInput, ...]
// Enemy Entity:  [VehicleHealth, AIController, PatrolPath, ...]
// Barrel Entity: [VehicleHealth, LocalTransform]
```

#### LSP Through Aspects

```csharp
// Aspect defines the contract
public readonly partial struct DamageableAspect : IAspect
{
    readonly RefRW<VehicleHealth> m_Health;
    
    public float Health 
    {
        get => m_Health.ValueRO.Value;
        set => m_Health.ValueRW.Value = value;
    }
    
    public bool IsDead => m_Health.ValueRO.Value <= 0;
}

// System works with the aspect contract
foreach (var damageable in SystemAPI.Query<DamageableAspect>())
{
    damageable.Health -= damage;
    if (damageable.IsDead)
    {
        // Handle death
    }
}

// ANY entity with required components substitutes correctly:
// - Players
// - Enemies  
// - NPCs
// - Destructibles
```

#### Breaking LSP (Anti-Pattern)

```csharp
// ❌ BAD: Breaking substitution with type checks
foreach (var (health, entity) in SystemAPI.Query<RefRW<VehicleHealth>>().WithEntityAccess())
{
    if (EntityManager.HasComponent<Player>(entity))
    {
        // Player-specific logic
        health.ValueRW.Value -= damage * 0.5f;  // Players take less damage
    }
    else if (EntityManager.HasComponent<Enemy>(entity))
    {
        // Enemy-specific logic  
        health.ValueRW.Value -= damage * 2.0f;  // Enemies take more damage
    }
    else
    {
        // Default
        health.ValueRW.Value -= damage;
    }
}
// Problems:
// 1. Must check and modify for each new entity type
// 2. Logic scattered across if/else branches
// 3. Adding new types requires modifying this system
```

```csharp
// ✅ GOOD: LSP through data
public struct DamageMultiplier : IComponentData
{
    public float Value;  // 0.5 for players, 2.0 for enemies, 1.0 default
}

foreach (var (health, mult) in 
    SystemAPI.Query<RefRW<VehicleHealth>, RefRO<DamageMultiplier>>())
{
    health.ValueRW.Value -= damage * mult.ValueRO.Value;
}

// Add new types by just setting their DamageMultiplier
// No code changes needed!
```

---

### Interface Segregation Principle (ISP)

#### The Principle
> "Clients should not be forced to depend on interfaces they do not use."

#### In ECS Context
> "Systems should query only the components they need. Keep components focused."

#### ISP in Queries

**❌ Violation: Fat Query**
```csharp
// BAD: Query requires components the job doesn't use
[BurstCompile]
public partial struct HealthDisplayJob : IJobEntity
{
    public void Execute(
        in VehicleHealth health,      // ✅ Used
        in LocalTransform transform,  // ❌ Not used!
        in VehicleLaser laser,       // ❌ Not used!
        in PlayerScore score,        // ❌ Not used!
        in PlayerName name)          // ❌ Not used!
    {
        // Only uses health for UI display calculation
        float displayPercent = health.Value / 100f;
    }
}

// Problems:
// 1. Query excludes entities that might have health but not the others
// 2. Loads unnecessary data into cache
// 3. Job signature is confusing
```

**✅ Solution: Minimal Query**
```csharp
// GOOD: Query only what's needed
[BurstCompile]
public partial struct HealthDisplayJob : IJobEntity
{
    public void Execute(in VehicleHealth health)
    {
        float displayPercent = health.Value / 100f;
    }
}

// Benefits:
// 1. Runs on ANY entity with VehicleHealth
// 2. Minimal data loading
// 3. Clear intent
```

#### ISP in Component Design

**❌ Violation: Kitchen Sink Component**
```csharp
// BAD: Component has too many concerns
public struct PlayerData : IComponentData
{
    // Identity (used by UI)
    public FixedString64Bytes Name;
    public int PlayerId;
    
    // Movement (used by physics)
    public float Speed;
    public float3 Velocity;
    
    // Combat (used by weapon systems)
    public float Health;
    public float Damage;
    
    // Progression (used by save system)
    public int Level;
    public int Experience;
    public int Currency;
}

// Every system that needs ANY player data must load ALL of it
```

**✅ Solution: Segregated Components**
```csharp
// GOOD: Segregated by usage

// UI systems only need this
public struct PlayerIdentity : IComponentData
{
    public FixedString64Bytes Name;
    public int PlayerId;
}

// Physics systems only need this
public struct VehicleMovement : IComponentData
{
    public float Speed;
    public float3 Velocity;
}

// Combat systems only need this
public struct VehicleHealth : IComponentData
{
    public float Value;
}

public struct VehicleLaser : IComponentData
{
    public float DamagePerSecond;
}

// Save systems only need this
public struct PlayerProgression : IComponentData
{
    public int Level;
    public int Experience;
    public int Currency;
}

// Each system queries exactly what it needs
```

---

### Dependency Inversion Principle (DIP)

#### The Principle
> "High-level modules should not depend on low-level modules. Both should depend on abstractions."

#### In ECS Context
> "Systems depend on **component queries** (abstractions), not **specific entities** (concretions)."

#### DIP Through Queries

**❌ Violation: Hardcoded Entity Reference**
```csharp
// BAD: System depends on specific entity
public partial struct BadTargetingSystem : ISystem
{
    private Entity m_Player;  // Concrete reference
    
    public void OnCreate(ref SystemState state)
    {
        // Find "the" player somehow
        m_Player = FindPlayerEntity(state);
    }
    
    public void OnUpdate(ref SystemState state)
    {
        // Directly access specific entity
        var playerPos = SystemAPI.GetComponent<LocalTransform>(m_Player).Position;
        
        foreach (var enemy in SystemAPI.Query<RefRW<EnemyAI>>())
        {
            enemy.ValueRW.TargetPosition = playerPos;
        }
    }
}

// Problems:
// 1. What if player dies/respawns (entity changes)?
// 2. What if there are multiple players?
// 3. Hard to test (need exact entity setup)
// 4. Tight coupling to specific game structure
```

**✅ Solution: Query-Based Dependencies**
```csharp
// GOOD: System depends on abstractions (queries)
public partial struct GoodTargetingSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Query for ANY targetable entity (abstraction)
        foreach (var (transform, targetable) in 
            SystemAPI.Query<RefRO<LocalTransform>, RefRO<Targetable>>())
        {
            // Process all targetable entities
        }
        
        // Query for ANY targeting entity (abstraction)
        foreach (var (ai, transform) in 
            SystemAPI.Query<RefRW<EnemyAI>, RefRO<LocalTransform>>())
        {
            // Find nearest targetable
            ai.ValueRW.TargetPosition = FindNearest(targetables, transform.ValueRO.Position);
        }
    }
}

// Benefits:
// 1. Works with any number of targets
// 2. Works with any entity that has Targetable
// 3. Easy to test (just create entities with required components)
// 4. Decoupled from specific game structure
```

#### DIP Through Singletons

```csharp
// Low-level detail: How config is stored
public struct TrafficConfig : IComponentData
{
    public float GlobalCarSpeed;
    public int MaxVehicles;
}

// High-level system depends on abstraction (singleton query)
public partial struct TrafficSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Depends on "there being a config" not "how config works internally"
        if (!SystemAPI.TryGetSingleton<TrafficConfig>(out var config))
            return;
        
        // Use config values
        float speed = config.GlobalCarSpeed;
    }
}

// Benefits:
// 1. TrafficSystem doesn't know how config is created
// 2. Config could come from baking, network, or runtime creation
// 3. Easy to mock for testing (just create singleton)
```

---

## Part 2: Naming Conventions

### Component Naming

| Pattern | Example | When to Use |
|---------|---------|-------------|
| **Noun** | `VehicleHealth` | Primary state data |
| **NounState** | `VehicleMovementState` | Complex mutable state |
| **NounConfig** | `TrafficConfig` | Immutable configuration |
| **NounSettings** | `ControlSettings` | User-modifiable options |
| **NounRequest** | `SetPlayerNameRequest` | Request pattern |
| **NounElement** | `SpawnPointElement` | Buffer elements |
| **NounRef** | `RoadSectionBlobRef` | References to external data |
| **IsNoun / HasNoun** | `IsLocalPlayer` | Boolean concepts as tags |
| **Noun (Tag)** | `Simulate`, `TrafficEnabled` | Enableable features |

### System Naming

| Pattern | Example | When to Use |
|---------|---------|-------------|
| **VerbNounSystem** | `UpdateBoundsSystem` | Action on noun |
| **NounVerbSystem** | `PlayerSpawnSystem` | Noun being verbed |
| **NounProcessingSystem** | `InputProcessingSystem` | Processing flow |
| **NounSystem** | `ShootingSystem` | If action is obvious |
| **NounServerSystem** | `ShootingServerSystem` | Server-only variant |
| **NounClientSystem** | `InputClientSystem` | Client-only variant |
| **ProcessNounSystem** | `ProcessPlayerInfoSystem` | Request handlers |
| **NounInGame** | `ClientInGame` | Game state managers |

### Job Naming

| Pattern | Example | When to Use |
|---------|---------|-------------|
| **VerbJob** | `MoveJob` | Single action |
| **VerbNounJob** | `DamageTargetJob` | Action on target |
| **NounVerbJob** | `PlayerMoveJob` | Specific noun verb |
| **ProcessNounJob** | `ProcessInputJob` | Processing work |

### Field Naming

```csharp
public struct VehicleLaser : IComponentData
{
    // Public fields in PascalCase
    public float DamagePerSecond;
    public float Range;
    
    // Network-synced fields clearly marked
    [GhostField] public float Energy;
    [GhostField] public bool IsShooting;
    
    // Internal/transient fields with underscore
    public float _deathTimer;
    public byte _currentState;
    
    // Configuration (descriptive, includes units if ambiguous)
    public float AutoAimDegrees;      // Degrees, not radians
    public float EnergyDrainPerSecond;  // Rate, not total
}
```

### Units in Names

```csharp
// ❌ Ambiguous
public float Pitch;        // Degrees? Radians?
public float Duration;     // Seconds? Ticks? Frames?
public float Distance;     // Meters? Units?
public float Speed;        // Per second? Per tick?

// ✅ Clear
public float PitchRadians;
public float PitchDegrees;
public float DurationSeconds;
public float DurationTicks;
public float DistanceMeters;
public float SpeedMetersPerSecond;
public float EnergyPerSecond;
```

---

## Part 3: Code Organization

### File Organization

```
Assets/Scripts/
│
├── Components/                    # Data definitions only
│   ├── Gameplay/
│   │   ├── Player/
│   │   │   ├── PlayerScore.cs
│   │   │   ├── PlayerVehicleInput.cs
│   │   │   └── PlayerScoreAspect.cs
│   │   │
│   │   ├── Vehicle/
│   │   │   ├── VehicleHealth.cs
│   │   │   ├── VehicleLaser.cs
│   │   │   └── VehicleMovementState.cs
│   │   │
│   │   └── Traffic/
│   │       └── TrafficComponents.cs
│   │
│   └── UI/
│       └── UIComponents.cs
│
├── Gameplay/                      # Systems and jobs
│   ├── Client/                    # Client-only
│   │   ├── Audio/
│   │   ├── Camera/
│   │   ├── Player/
│   │   │   └── PlayerVehicleInputSystem.cs
│   │   └── UI/
│   │
│   ├── Server/                    # Server-only
│   │   ├── Netcode/
│   │   │   └── ServerInGame.cs
│   │   └── Shooting/
│   │       ├── ShootingServerSystem.cs
│   │       └── Jobs/
│   │           └── DamageJob.cs
│   │
│   └── Mix/                       # Shared (predicted)
│       ├── Player/
│       │   ├── PlayerMovementSystem.cs
│       │   └── Jobs/
│       │       └── PlayerVehicleJobs.cs
│       └── Shooting/
│           ├── ShootingSystem.cs
│           └── Jobs/
│               └── LaserJob.cs
│
├── Authoring/                     # Baker classes
│   ├── Player/
│   │   ├── PlayerVehicleControllerAuthoring.cs
│   │   └── PlayerSpawnerAuthoring.cs
│   └── Traffic/
│       └── TrafficConfigAuthoring.cs
│
└── Utils/                         # Shared utilities
    ├── Misc/
    │   └── MathUtilities.cs
    └── NetcodeExtensions/
```

### One Concept Per File

```csharp
// ❌ BAD: Multiple unrelated things in one file
// File: PlayerStuff.cs
public struct PlayerScore : IComponentData { }
public struct PlayerVehicleInput : IComponentData { }
public partial struct PlayerMovementSystem : ISystem { }
public partial struct PlayerScoreJob : IJobEntity { }

// ✅ GOOD: One concept per file
// File: PlayerScore.cs → just PlayerScore component
// File: PlayerVehicleInput.cs → just PlayerVehicleInput component
// File: PlayerMovementSystem.cs → PlayerMovementSystem + its jobs
```

### Related Code Together

```csharp
// File: ShootingSystem.cs
// The system and its CLOSELY related job can be in same file

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct ShootingSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        new LaserJob { /* ... */ }.ScheduleParallel();
    }
}

// OR: Job can be in separate file if complex
// File: Jobs/LaserJob.cs
```

---

## Part 4: Documentation Standards

### Component Documentation

```csharp
/// <summary>
/// Stores vehicle health state for damage and death logic.
/// </summary>
/// <remarks>
/// <para>
/// This component is synchronized across the network using GhostFields.
/// Quantization is set to 1000 for 3 decimal places of precision.
/// </para>
/// <para>
/// <b>Related systems:</b>
/// <list type="bullet">
///   <item><see cref="DamageJob"/> - Applies damage from lasers</item>
///   <item><see cref="HealthAndImmunityJob"/> - Handles death and respawn</item>
/// </list>
/// </para>
/// </remarks>
/// <example>
/// <code>
/// // Check if entity is dead
/// if (health.IsDead == 1)
/// {
///     // Handle death
/// }
/// </code>
/// </example>
public struct VehicleHealth : IComponentData
{
    /// <summary>
    /// Current health value (0-100).
    /// When this reaches 0, <see cref="IsDead"/> is set to 1.
    /// </summary>
    /// <remarks>
    /// Quantized to 3 decimal places for network sync.
    /// </remarks>
    [GhostField(Quantization = 1000)] 
    public float Value;
    
    /// <summary>
    /// Death flag. 0 = alive, 1 = dead.
    /// </summary>
    /// <remarks>
    /// Uses byte instead of bool because booleans are not blittable
    /// and cannot be used with GhostField.
    /// </remarks>
    [GhostField] 
    public byte IsDead;
    
    /// <summary>
    /// Angle (in radians) pointing toward the last attacker.
    /// Used by UI to show damage direction indicator.
    /// </summary>
    [GhostField] 
    public float LookAtEnemyDegrees;
    
    /// <summary>
    /// Internal timer for death animation/respawn.
    /// Not synchronized (client-only visual).
    /// </summary>
    public float _deathTimer;
    
    /// <summary>
    /// Internal state for death VFX.
    /// Not synchronized (client-only visual).
    /// </summary>
    public byte _DeathFXState;
}
```

### System Documentation

```csharp
/// <summary>
/// Handles laser targeting, energy management, and hit detection.
/// </summary>
/// <remarks>
/// <para>
/// This system runs in <see cref="PredictedSimulationSystemGroup"/>,
/// meaning it executes on both client (for prediction) and server (for authority).
/// </para>
/// 
/// <para>
/// <b>System Flow:</b>
/// <list type="number">
///   <item>Check if shooting input is pressed</item>
///   <item>Drain laser energy while shooting</item>
///   <item>Perform sphere cast for auto-aim target detection</item>
///   <item>Set DetectedTarget for damage application</item>
/// </list>
/// </para>
/// 
/// <para>
/// <b>Dependencies:</b>
/// Requires <see cref="NetworkTime"/> and physics singletons.
/// </para>
/// 
/// <para>
/// <b>Related:</b>
/// <list type="bullet">
///   <item><see cref="ShootingServerSystem"/> - Applies actual damage (server only)</item>
///   <item><see cref="LaserJob"/> - The job that does the work</item>
/// </list>
/// </para>
/// </remarks>
[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
public partial struct ShootingSystem : ISystem
{
    /// <inheritdoc/>
    public void OnCreate(ref SystemState state)
    {
        // Document why these are required
        state.RequireForUpdate<NetworkTime>();           // Need network tick
        state.RequireForUpdate<PhysicsWorldHistorySingleton>(); // For lag compensation
        state.RequireForUpdate<PhysicsWorldSingleton>(); // For raycasting
    }
    
    // ...
}
```

### Job Documentation

```csharp
/// <summary>
/// Applies damage from laser hits to target vehicles.
/// </summary>
/// <remarks>
/// <para>
/// Scheduled by <see cref="ShootingServerSystem"/>.
/// Only runs on server (authoritative damage).
/// </para>
/// 
/// <para>
/// <b>Process:</b>
/// <list type="number">
///   <item>Validate laser has detected target</item>
///   <item>Check target isn't immune (spawn protection)</item>
///   <item>Apply damage = DamagePerSecond * DeltaTime</item>
///   <item>Award score to attacker</item>
///   <item>Track killer/victim for kill feed</item>
/// </list>
/// </para>
/// </remarks>
[BurstCompile]
[WithAll(typeof(Simulate))]
[WithAll(typeof(VehicleLaser))]
public partial struct DamageJob : IJobEntity
{
    /// <summary>Delta time for per-frame damage calculation.</summary>
    [ReadOnly] public float DeltaTime;
    
    /// <summary>Read-only lookup for checking immunity status.</summary>
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;
    
    /// <summary>
    /// Read-write lookup for modifying target health.
    /// Not parallel-safe, system must schedule with Schedule() not ScheduleParallel().
    /// </summary>
    public ComponentLookup<VehicleHealth> HealthLookup;
    
    // ...
}
```

---

## Part 5: Code Quality Guidelines

### 1. Guard Clauses / Early Returns

**❌ Deep Nesting**
```csharp
public void Execute(in Entity entity)
{
    var laser = LaserLookup[entity];
    if (laser.IsShooting)
    {
        if (laser.DetectedTarget != Entity.Null)
        {
            if (laser.DetectedTarget != entity)
            {
                if (HealthLookup.TryGetComponent(laser.DetectedTarget, out var health))
                {
                    if (ImmunityLookup.TryGetComponent(laser.DetectedTarget, out var immunity))
                    {
                        if (immunity.Counter <= 0f)
                        {
                            // Finally! The actual logic
                            health.Value -= damage;
                        }
                    }
                }
            }
        }
    }
}
```

**✅ Early Returns**
```csharp
public void Execute(in Entity entity)
{
    var laser = LaserLookup[entity];
    
    // Guard clauses at top
    if (!laser.IsShooting) return;
    if (laser.DetectedTarget == Entity.Null) return;
    if (laser.DetectedTarget == entity) return;  // Don't shoot self
    
    if (!HealthLookup.TryGetComponent(laser.DetectedTarget, out var health)) return;
    if (!ImmunityLookup.TryGetComponent(laser.DetectedTarget, out var immunity)) return;
    if (immunity.Counter > 0f) return;  // Target is immune
    
    // Clear, flat logic
    health.Value -= damage;
    HealthLookup[laser.DetectedTarget] = health;
}
```

### 2. Avoid Magic Numbers

**❌ Magic Numbers**
```csharp
if (health.Value <= 0.01f)
{
    health._deathTimer = 5f;
    health.Value = 100f;
    immunity.Counter = 3f;
}

velocity.Linear += -math.up() * 20f * deltaTime;
```

**✅ Named Constants**
```csharp
// Constants at class/struct level
private const float DeathThreshold = 0.01f;
private const float RespawnDelaySeconds = 5f;
private const float MaxHealth = 100f;
private const float SpawnImmunitySeconds = 3f;
private const float DeathFallGravity = 20f;

// Usage
if (health.Value <= DeathThreshold)
{
    health._deathTimer = RespawnDelaySeconds;
    health.Value = MaxHealth;
    immunity.Counter = SpawnImmunitySeconds;
}

velocity.Linear += -math.up() * DeathFallGravity * deltaTime;
```

### 3. Descriptive Variable Names

**❌ Unclear Names**
```csharp
foreach (var x in SystemAPI.Query<RefRO<VehicleHealth>>())
{
    var v = x.ValueRO.Value;
    if (v < 0.01f) { }
}

var a = math.normalize(b - c);
var d = math.dot(e, a);
```

**✅ Descriptive Names**
```csharp
foreach (var vehicleHealth in SystemAPI.Query<RefRO<VehicleHealth>>())
{
    var currentHealth = vehicleHealth.ValueRO.Value;
    if (currentHealth < DeathThreshold) { }
}

var directionToTarget = math.normalize(targetPosition - laserStartPosition);
var alignmentWithForward = math.dot(vehicleForward, directionToTarget);
```

### 4. Consistent Formatting

```csharp
// Consistent query tuple naming
foreach (var (health, laser, entity) in 
    SystemAPI.Query<RefRW<VehicleHealth>, RefRO<VehicleLaser>>()
        .WithEntityAccess())
{
    // Consistent ValueRO/ValueRW access
    float currentHealth = health.ValueRO.Value;    // Read
    health.ValueRW.Value = newValue;               // Write
    
    float laserDamage = laser.ValueRO.DamagePerSecond;  // Read-only
}

// Consistent single-item queries
foreach (var health in SystemAPI.Query<RefRW<VehicleHealth>>())
{
    health.ValueRW.Value -= 1f;
}
```

### 5. Group Related Code

```csharp
public void OnUpdate(ref SystemState state)
{
    // ═══════════════════════════════════════════════════
    // SETUP: Get required data
    // ═══════════════════════════════════════════════════
    var netTime = SystemAPI.GetSingleton<NetworkTime>();
    var physicsWorld = SystemAPI.GetSingleton<PhysicsWorldSingleton>().PhysicsWorld;
    float deltaTime = SystemAPI.Time.DeltaTime;
    
    // ═══════════════════════════════════════════════════
    // LOOKUPS: Prepare component lookups for job
    // ═══════════════════════════════════════════════════
    var healthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true);
    var immunityLookup = SystemAPI.GetComponentLookup<Immunity>(true);
    
    // ═══════════════════════════════════════════════════
    // SCHEDULE: Create and schedule the job
    // ═══════════════════════════════════════════════════
    var job = new LaserJob
    {
        DeltaTime = deltaTime,
        PhysicsWorld = physicsWorld,
        HealthLookup = healthLookup,
        ImmunityLookup = immunityLookup,
    };
    
    state.Dependency = job.ScheduleParallel(state.Dependency);
}
```

---

## Part 6: Common Anti-Patterns

### Anti-Pattern 1: Systems That Do Nothing

```csharp
// ❌ BAD: System runs every frame but rarely does work
public partial struct RareEventSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        if (SomethingVeryRare())  // True 0.01% of frames
        {
            // Actual work
        }
    }
}
```

```csharp
// ✅ GOOD: Use RequireForUpdate
public partial struct RareEventSystem : ISystem
{
    public void OnCreate(ref SystemState state)
    {
        // System only runs when this component exists
        state.RequireForUpdate<RareEventTrigger>();
    }
    
    public void OnUpdate(ref SystemState state)
    {
        // Guaranteed to have work to do
        foreach (var trigger in SystemAPI.Query<RefRO<RareEventTrigger>>())
        {
            // Process
        }
    }
}
```

### Anti-Pattern 2: Query in Constructor

```csharp
// ❌ BAD: Query results in field (stale data!)
public partial struct BadSystem : ISystem
{
    private NativeArray<Entity> m_CachedEntities;
    
    public void OnCreate(ref SystemState state)
    {
        // Entities at creation time - will be stale!
        m_CachedEntities = entityQuery.ToEntityArray(Allocator.Persistent);
    }
    
    public void OnUpdate(ref SystemState state)
    {
        // Using stale entity list - missing new entities!
        foreach (var entity in m_CachedEntities)
        {
            // ...
        }
    }
}
```

```csharp
// ✅ GOOD: Query fresh each frame
public partial struct GoodSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        // Fresh query each frame
        foreach (var (component, entity) in 
            SystemAPI.Query<RefRO<MyComponent>>().WithEntityAccess())
        {
            // ...
        }
    }
}
```

### Anti-Pattern 3: Ignoring Burst Restrictions

```csharp
// ❌ BAD: Not Burst-compatible
public partial struct NonBurstJob : IJobEntity
{
    public void Execute(ref PlayerName name)
    {
        // String concatenation - allocates!
        string fullName = "Player: " + name.Name.ToString();
        
        // Debug.Log - managed call!
        Debug.Log(fullName);
        
        // LINQ - allocates!
        var filtered = someList.Where(x => x > 5).ToList();
    }
}
```

```csharp
// ✅ GOOD: Burst-compatible
[BurstCompile]
public partial struct BurstJob : IJobEntity
{
    public void Execute(ref PlayerName name)
    {
        // FixedString - no allocation
        var fullName = new FixedString128Bytes();
        fullName.Append("Player: ");
        fullName.Append(name.Name);
        
        // No Debug.Log in Burst - use conditional compilation
        #if !BURST_COMPILED
        // Only runs when not Burst compiled (editor)
        #endif
        
        // No LINQ - use loops
        for (int i = 0; i < array.Length; i++)
        {
            if (array[i] > 5) { /* process */ }
        }
    }
}
```

---

## Part 7: Refactoring Catalog

### Refactoring 1: Extract Component

**Before:**
```csharp
public struct Player : IComponentData
{
    public float Health;
    public float MaxHealth;
    public float Speed;
    public int Score;
    public int Kills;
}
```

**After:**
```csharp
public struct VehicleHealth : IComponentData
{
    public float Value;
}

public struct VehicleMovement : IComponentData
{
    public float Speed;
}

public struct PlayerScore : IComponentData
{
    public int Value;
    public int Kills;
}
```

### Refactoring 2: Introduce Tag

**Before:**
```csharp
public struct Vehicle : IComponentData
{
    public bool IsPlayer;  // Boolean to check type
}

// In system
if (vehicle.IsPlayer) { /* player logic */ }
```

**After:**
```csharp
public struct Vehicle : IComponentData { }
public struct Player : IComponentData { }  // Tag

// In system
[WithAll(typeof(Player))]
public partial struct PlayerOnlyJob : IJobEntity { }
```

### Refactoring 3: Replace Conditional with Query

**Before:**
```csharp
foreach (var (health, entity) in SystemAPI.Query<RefRW<VehicleHealth>>().WithEntityAccess())
{
    if (EntityManager.HasComponent<Shield>(entity))
    {
        // Shield logic
    }
    else
    {
        // No shield logic
    }
}
```

**After:**
```csharp
// System 1: Entities WITH shield
foreach (var (health, shield) in 
    SystemAPI.Query<RefRW<VehicleHealth>, RefRO<Shield>>())
{
    // Shield logic
}

// System 2: Entities WITHOUT shield
foreach (var health in 
    SystemAPI.Query<RefRW<VehicleHealth>>()
        .WithNone<Shield>())
{
    // No shield logic
}
```

---

## Part 8: Exercises

### Exercise 1: Apply SRP
Refactor this component following SRP:

```csharp
public struct Enemy : IComponentData
{
    public float Health;
    public float Speed;
    public float AttackDamage;
    public float AttackRange;
    public float3 PatrolStart;
    public float3 PatrolEnd;
    public int ScoreValue;
}
```

<details>
<summary>Solution</summary>

```csharp
// Health concern
public struct EnemyHealth : IComponentData
{
    public float Value;
}

// Movement concern
public struct EnemyMovement : IComponentData
{
    public float Speed;
}

// Attack concern
public struct EnemyAttack : IComponentData
{
    public float Damage;
    public float Range;
}

// Patrol behavior
public struct PatrolPath : IComponentData
{
    public float3 Start;
    public float3 End;
}

// Reward for killing
public struct ScoreReward : IComponentData
{
    public int Value;
}
```
</details>

### Exercise 2: Document This Component
Add comprehensive XML documentation:

```csharp
public struct VehicleLaser : IComponentData
{
    public float DamagePerSecond;
    public float Range;
    [GhostField] public float Energy;
    [GhostField] public bool IsShooting;
    [GhostField] public Entity DetectedTarget;
}
```

### Exercise 3: Identify and Fix Anti-Patterns

```csharp
public partial struct UpdateEverythingSystem : ISystem
{
    public void OnUpdate(ref SystemState state)
    {
        foreach (var x in SystemAPI.Query<RefRW<VehicleHealth>,RefRW<PlayerScore>>())
        {
            if(x.Item1.ValueRW.Value<=0){x.Item1.ValueRW.IsDead=1;x.Item2.ValueRW.Deaths+=1;}
        }
    }
}
```

<details>
<summary>Solution</summary>

**Issues:**
1. Poor variable name (`x`)
2. Magic number (0)
3. No formatting/spacing
4. Missing Burst attribute
5. Unclear system name

**Fixed:**
```csharp
[BurstCompile]
public partial struct DeathDetectionSystem : ISystem
{
    private const float DeathThreshold = 0.01f;
    
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        foreach (var (health, score) in 
            SystemAPI.Query<RefRW<VehicleHealth>, RefRW<PlayerScore>>())
        {
            if (health.ValueRO.Value <= DeathThreshold && health.ValueRO.IsDead == 0)
            {
                health.ValueRW.IsDead = 1;
                score.ValueRW.Deaths += 1;
            }
        }
    }
}
```
</details>

---

## Summary

### SOLID Quick Reference

| Principle | ECS Application |
|-----------|-----------------|
| **SRP** | One component = one concept, one system = one behavior |
| **OCP** | Add new systems/components, don't modify existing |
| **LSP** | Query-compatible entities are interchangeable |
| **ISP** | Query only needed components |
| **DIP** | Depend on queries, not specific entities |

### Clean Code Checklist

- [ ] Components have single responsibility
- [ ] Systems have single, clear purpose
- [ ] Names are descriptive and consistent
- [ ] Units included in ambiguous field names
- [ ] No magic numbers
- [ ] Early returns reduce nesting
- [ ] Related code grouped together
- [ ] XML documentation on public APIs
- [ ] Burst-compatible where possible

---

## What's Next

**Next Chapter**: [10 - Performance Patterns](10_performance_patterns.md)

We'll explore optimization techniques including Burst compilation, memory access patterns, and job scheduling.
