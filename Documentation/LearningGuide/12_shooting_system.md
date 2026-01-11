# Chapter 12: Shooting System Deep Dive

## Overview

This chapter analyzes the laser weapon implementation in Megacity Metro, covering target detection, auto-aim, energy management, damage application, and network synchronization.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    SHOOTING SYSTEM FLOW                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    CLIENT + SERVER (Predicted)               ││
│  │                                                              ││
│  │  Input ──▶ LaserJob ──▶ Target Detection ──▶ Energy Drain   ││
│  │              │                                               ││
│  │              └──▶ Visual Feedback (client-only)             ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    SERVER ONLY (Authoritative)               ││
│  │                                                              ││
│  │  DamageJob ──▶ Apply Damage ──▶ Update Score ──▶ Kill Detect││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Weapon Component

```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/VehicleLaser.cs

public struct VehicleLaser : IComponentData
{
    // === Configuration (set during baking) ===
    public float DamagePerSecond;      // 50 typical
    public float Range;                // 150 units
    public float ChargerSpeed;         // Energy recharge rate
    public float DrainSpeed;           // Energy use rate
    public float AutoAimDegrees;       // Cone angle for auto-aim
    public float AutoAimMinRadius;     // Min distance for auto-aim
    public float3 LocalLaserStartPoint; // Barrel position
    
    // Physics filters
    public CollisionFilter VehiclesFilter;         // Valid targets
    public CollisionFilter LaserObstructionsFilter; // Line-of-sight blockers
    
    // === Visual Feedback (client-only, not synced) ===
    public float3 VFXLaserStartNode;
    public float3 VFXLaserEndNode;
    public bool ShowHitVFX;
    
    // === State (synchronized) ===
    [GhostField(Quantization = 1000)] 
    public float Energy;               // Current energy (0-100)
    
    [GhostField] 
    public bool IsShooting;            // Fire button pressed
    
    [GhostField]
    public Entity DetectedTarget;      // Current target

    // Helper methods
    public readonly float3 CalculateLaserStartPoint(
        float3 vehiclePosition, 
        quaternion vehicleRotation)
    {
        return math.transform(
            float4x4.TRS(vehiclePosition, vehicleRotation, 1f), 
            LocalLaserStartPoint);
    }

    public readonly float3 CalculateLaserEndPoint(
        float3 laserStartPoint, 
        float3 laserDirection)
    {
        return laserStartPoint + laserDirection * Range;
    }
}
```

---

## Ignored Entities Buffer

```csharp
// From: Assets/Scripts/Components/Gameplay/Vehicle/WeaponShotIgnoredEntity.cs

public struct WeaponShotIgnoredEntity : IBufferElementData
{
    public Entity Value;
}
```

**Purpose:**
- Prevent self-hits
- Ignore friendly entities
- Exclude specific obstacles

**Setup during baking:**
```csharp
var ignoreLaser = AddBuffer<WeaponShotIgnoredEntity>(entity);
ignoreLaser.Add(new WeaponShotIgnoredEntity { Value = entity }); // Self
```

---

## Target Detection (LaserJob)

### ShootingSystem

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/ShootingSystem.cs

[UpdateInGroup(typeof(PredictedSimulationSystemGroup))]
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
        
        var laserJob = new LaserJob
        {
            // Lag compensation data
            CollisionHistory = SystemAPI.GetSingleton<PhysicsWorldHistorySingleton>(),
            PhysicsWorld = SystemAPI.GetSingleton<PhysicsWorldSingleton>().PhysicsWorld,
            PredictingTick = netTime.ServerTick,
            DeltaTime = SystemAPI.Time.DeltaTime,
            
            // Lookups for target validation
            HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(true),
            ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true),
        };
        
        state.Dependency = laserJob.ScheduleParallel(state.Dependency);
    }
}
```

### LaserJob

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/Jobs/LaserJob.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
public partial struct LaserJob : IJobEntity
{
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
        laser.IsShooting = input.Shoot;
        
        // Get physics world from the past (lag compensation)
        CollisionHistory.GetCollisionWorldFromTick(
            PredictingTick, 
            interpolationDelay.Delay, 
            ref PhysicsWorld, 
            out var collisionWorld);

        // Calculate laser geometry
        float3 worldLaserStart = laser.CalculateLaserStartPoint(
            localToWorld.Position, 
            localToWorld.Rotation);
        float3 forward = localToWorld.Forward;
        float3 laserEnd = laser.CalculateLaserEndPoint(worldLaserStart, forward);

        // Reset VFX data
        laser.VFXLaserStartNode = worldLaserStart;
        laser.VFXLaserEndNode = laserEnd;
        laser.ShowHitVFX = false;

        // Target detection with auto-aim cone
        laser.DetectedTarget = Entity.Null;
        
        if (laser.IsShooting && laser.Energy > 0)
        {
            // Drain energy
            laser.Energy = math.max(0, laser.Energy - laser.DrainSpeed * DeltaTime);
            
            // Create collector for custom hit filtering
            var collector = new AutoAimHitsCollector(
                Entity.Null,
                laser.AutoAimMinRadius,
                entity,
                ignoredWeaponShot,
                HealthLookup);

            // Cone radius based on auto-aim angle
            float radius = laser.Range * math.tan(math.radians(laser.AutoAimDegrees));
            
            // Sphere cast for auto-aim cone
            collisionWorld.SphereCastCustom(
                worldLaserStart, 
                radius, 
                forward, 
                laser.Range, 
                ref collector, 
                laser.VehiclesFilter);

            if (collector.ClosestValidTarget != Entity.Null)
            {
                laser.DetectedTarget = collector.ClosestValidTarget;
                laser.ShowHitVFX = true;
                
                // Update VFX end point to target
                // (actual endpoint calculation based on target position)
            }
        }
        else
        {
            // Recharge energy when not shooting
            laser.Energy = math.min(100, laser.Energy + laser.ChargerSpeed * DeltaTime);
        }
    }
}
```

---

## Auto-Aim Collector

```csharp
// From: Assets/Scripts/Gameplay/Mix/Shooting/Jobs/LaserJob.cs

public struct AutoAimHitsCollector : ICollector<ColliderCastHit>
{
    public bool EarlyOutOnFirstHit => false;  // Check all hits
    public float MaxFraction { get; private set; }
    public int NumHits { get; private set; }
    
    public Entity ClosestValidTarget;
    private float m_ClosestDistance;
    private float m_MinRadius;
    
    [ReadOnly] private Entity m_Self;
    [ReadOnly] private DynamicBuffer<WeaponShotIgnoredEntity> m_IgnoredEntities;
    [ReadOnly] private ComponentLookup<VehicleHealth> m_HealthLookup;

    public AutoAimHitsCollector(
        Entity closestTarget,
        float minRadius,
        Entity self,
        DynamicBuffer<WeaponShotIgnoredEntity> ignoredEntities,
        ComponentLookup<VehicleHealth> healthLookup)
    {
        ClosestValidTarget = closestTarget;
        m_ClosestDistance = float.MaxValue;
        m_MinRadius = minRadius;
        m_Self = self;
        m_IgnoredEntities = ignoredEntities;
        m_HealthLookup = healthLookup;
        NumHits = 0;
        MaxFraction = 1f;
    }

    public bool AddHit(ColliderCastHit hit)
    {
        // Skip self
        if (hit.Entity == m_Self) 
            return false;
        
        // Skip ignored entities
        foreach (var ignored in m_IgnoredEntities)
        {
            if (ignored.Value == hit.Entity) 
                return false;
        }
        
        // Skip entities without health (not damageable)
        if (!m_HealthLookup.HasComponent(hit.Entity)) 
            return false;
        
        // Skip too close (inside min radius)
        if (hit.Fraction * m_MinRadius < m_MinRadius) 
            return false;
        
        // Track closest valid target
        if (hit.Fraction < m_ClosestDistance)
        {
            m_ClosestDistance = hit.Fraction;
            ClosestValidTarget = hit.Entity;
        }
        
        NumHits++;
        return true;
    }
}
```

---

## Damage Application (Server-Only)

### ShootingServerSystem

```csharp
// From: Assets/Scripts/Gameplay/Server/Shooting/ShootingServerSystem.cs

[WorldSystemFilter(WorldSystemFilterFlags.ServerSimulation)]
public partial struct ShootingServerSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var damageJob = new DamageJob
        {
            DeltaTime = SystemAPI.Time.DeltaTime,
            PlayerNameLookup = SystemAPI.GetComponentLookup<PlayerName>(true),
            ImmunityLookup = SystemAPI.GetComponentLookup<Immunity>(true),
            HealthLookup = SystemAPI.GetComponentLookup<VehicleHealth>(false),
            PlayerScoreLookup = SystemAPI.GetComponentLookup<PlayerScore>(false),
            LaserLookup = SystemAPI.GetComponentLookup<VehicleLaser>(false),
            LocalToWorldLookup = SystemAPI.GetComponentLookup<LocalToWorld>(true),
        };
        
        state.Dependency = damageJob.Schedule(state.Dependency);
    }
}
```

### DamageJob

```csharp
// From: Assets/Scripts/Gameplay/Server/Shooting/Jobs/DamageJob.cs

[BurstCompile]
[WithAll(typeof(Simulate))]
[WithAll(typeof(VehicleLaser))]
public partial struct DamageJob : IJobEntity
{
    [ReadOnly] public float DeltaTime;
    [ReadOnly] public ComponentLookup<Immunity> ImmunityLookup;
    [ReadOnly] public ComponentLookup<PlayerName> PlayerNameLookup;
    [ReadOnly] public ComponentLookup<LocalToWorld> LocalToWorldLookup;
    
    public ComponentLookup<VehicleHealth> HealthLookup;
    public ComponentLookup<PlayerScore> PlayerScoreLookup;
    public ComponentLookup<VehicleLaser> LaserLookup;

    [BurstCompile]
    private void Execute(in Entity entity)
    {
        var laser = LaserLookup[entity];
        
        // Check valid shooting conditions
        if (!laser.IsShooting) return;
        if (laser.DetectedTarget == Entity.Null) return;
        if (laser.DetectedTarget == entity) return;
        
        // Get components with TryGetComponent for safety
        if (!HealthLookup.TryGetComponent(laser.DetectedTarget, out var targetHealth)) return;
        if (!ImmunityLookup.TryGetComponent(laser.DetectedTarget, out var targetImmunity)) return;
        if (!LaserLookup.TryGetComponent(laser.DetectedTarget, out var targetLaser)) return;
        if (!PlayerScoreLookup.TryGetComponent(entity, out var ownerScore)) return;
        if (!PlayerNameLookup.TryGetComponent(entity, out var ownerName)) return;
        if (!LocalToWorldLookup.TryGetComponent(entity, out var ownerLocalToWorld)) return;
        if (!LocalToWorldLookup.TryGetComponent(laser.DetectedTarget, out var targetLocalToWorld)) return;

        // Check immunity
        if (targetImmunity.Counter > 0f)
            return;

        // Calculate damage
        float damage = DeltaTime * laser.DamagePerSecond;

        // Apply damage and score
        if (targetHealth.Value > 0)
        {
            targetHealth.Value -= damage;
            ownerScore.Value += damage;

            // Calculate attacker direction for damage indicator
            float3 targetForward = targetLocalToWorld.Forward;
            float3 attackerDirection = targetLocalToWorld.Position - ownerLocalToWorld.Position;
            targetForward.y = 0f;
            attackerDirection.y = 0f;
            
            float angle = math.degrees(
                math.atan2(attackerDirection.x, attackerDirection.z) - 
                math.atan2(targetForward.x, targetForward.z));
            angle = (angle + 180) % 360;
            targetHealth.LookAtEnemyDegrees = math.radians(angle);
            
            // Save attacker/victim names
            if (PlayerScoreLookup.TryGetComponent(laser.DetectedTarget, out var targetScore) &&
                PlayerNameLookup.TryGetComponent(laser.DetectedTarget, out var targetName))
            {
                targetScore.KillerName = ownerName.Name;
                ownerScore.KilledPlayer = targetName.Name;
                PlayerScoreLookup[laser.DetectedTarget] = targetScore; 
            }
            
            // Detect kill
            if (math.abs(targetHealth.Value) < 0.01f)
            {      
                ownerScore.Kills += 1;
                targetHealth.Value = 0;
                targetLaser.IsShooting = false;
            }

            // Write back modified components
            LaserLookup[laser.DetectedTarget] = targetLaser;
            HealthLookup[laser.DetectedTarget] = targetHealth;
            PlayerScoreLookup[entity] = ownerScore;
        }
    }
}
```

---

## Energy Management

### Energy Flow

```
┌────────────────────────────────────────────────────────────────┐
│                       ENERGY SYSTEM                             │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│   SHOOTING                           NOT SHOOTING               │
│   ────────                           ────────────               │
│   Energy -= DrainSpeed * dt          Energy += ChargerSpeed * dt│
│   (Clamped to 0)                     (Clamped to 100)          │
│                                                                 │
│   ┌─────────────────────────────────────────────────────┐      │
│   │ Energy Bar:  ████████░░░░ 80%                       │      │
│   └─────────────────────────────────────────────────────┘      │
│                                                                 │
│   At 0 Energy: Laser stops firing until recharged              │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Energy in LaserJob

```csharp
if (laser.IsShooting && laser.Energy > 0)
{
    // Drain while shooting
    laser.Energy = math.max(0, laser.Energy - laser.DrainSpeed * DeltaTime);
    
    // Process targeting...
}
else
{
    // Recharge when not shooting
    laser.Energy = math.min(100, laser.Energy + laser.ChargerSpeed * DeltaTime);
}
```

---

## Lag Compensation

### The Problem

Without lag compensation:
```
Client sees target at:    Position A (50ms ago)
Server has target at:     Position B (current)
Direct raycast at B:      Miss!
```

### The Solution

```csharp
// Get physics world from the past
CollisionHistory.GetCollisionWorldFromTick(
    PredictingTick, 
    interpolationDelay.Delay,  // How far in the past
    ref PhysicsWorld, 
    out var collisionWorld);   // Historical collision world

// Cast using historical positions
collisionWorld.SphereCastCustom(...);  // Hits match what client saw
```

This ensures:
> What the client saw on screen is what they can hit!

---

## Network Synchronization

### What's Synchronized

| Field | Reason |
|-------|--------|
| `Energy` | Show correct UI on all clients |
| `IsShooting` | Synchronize visual effects |
| `DetectedTarget` | Clients show correct beam direction |

### What's NOT Synchronized

| Field | Reason |
|-------|--------|
| `VFXLaserStartNode` | Client calculates locally |
| `VFXLaserEndNode` | Client calculates locally |
| `ShowHitVFX` | Client-only visual |
| Configuration fields | Set during baking, same on all |

### Client vs Server

```
CLIENT:
├── Collects input (Shoot button)
├── Predicts target detection
├── Shows laser VFX
└── Plays audio

SERVER:
├── Receives input
├── Confirms target detection
├── Applies damage (AUTHORITATIVE)
└── Updates scores (AUTHORITATIVE)
```

---

## Visual Feedback

The laser visual is handled separately from the hit detection:

```csharp
// Set VFX data
laser.VFXLaserStartNode = worldLaserStart;
laser.VFXLaserEndNode = laserEnd;
laser.ShowHitVFX = false;

// If hit detected
if (collector.ClosestValidTarget != Entity.Null)
{
    laser.ShowHitVFX = true;
    // Adjust VFXLaserEndNode to target position
}
```

The VFX system reads these values to render:
- Beam from `VFXLaserStartNode` to `VFXLaserEndNode`
- Hit sparks when `ShowHitVFX` is true

---

## Flow Summary

```
1. INPUT
   └── Player presses Fire button
   
2. LASER JOB (Predicted: Client + Server)
   ├── Check if can shoot (energy > 0, shooting pressed)
   ├── Drain energy
   ├── Calculate laser geometry
   ├── Sphere cast with auto-aim cone
   ├── Filter hits (ignored entities, has health)
   └── Set DetectedTarget to closest valid

3. DAMAGE JOB (Server Only)
   ├── Validate DetectedTarget exists
   ├── Check target immunity
   ├── Apply damage per second
   ├── Add score to attacker
   ├── Track killer/victim names
   └── Detect kills (health <= 0)

4. SYNC
   ├── Energy synced to clients (UI)
   ├── IsShooting synced (VFX)
   ├── DetectedTarget synced (beam direction)
   └── Health synced (death state)
```

---

## Summary

### Key Components

| Component | Role |
|-----------|------|
| `VehicleLaser` | Weapon config and state |
| `WeaponShotIgnoredEntity` | Exclusion list |
| `VehicleHealth` | Damage target |
| `Immunity` | Spawn protection |
| `PlayerScore` | Kill tracking |

### Key Systems

| System | World | Purpose |
|--------|-------|---------|
| `ShootingSystem` | Client+Server | Target detection |
| `ShootingServerSystem` | Server | Damage application |

---

## Exercises

### Exercise 1: Add Weapon
Design a secondary weapon (missile):
- What components needed?
- Predicted or server-only targeting?
- How to handle ammo vs energy?

### Exercise 2: Damage Types
How would you add damage types (fire, ice)?
- Component changes?
- Job modifications?

### Exercise 3: Shield System
Design a shield that absorbs damage before health:
- New component structure?
- Where in the damage flow?

---

## What's Next

**Next Chapter**: [13 - Traffic System](13_traffic_system.md)

We'll explore the NPC traffic implementation with splines and spawning.
