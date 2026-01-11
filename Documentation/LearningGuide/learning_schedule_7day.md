# 7-Day Intensive ECS Learning Schedule

## Overview

This intensive 7-day schedule is designed for developers who want to quickly gain proficiency in Unity ECS and the Megacity Metro codebase. Plan for **4-6 hours of focused study per day**.

> [!IMPORTANT]
> This is an intensive schedule. Take breaks every 45-60 minutes to maintain focus and retention.

---

## Prerequisites

Before starting, ensure you have:
- [ ] Unity 6+ installed with DOTS packages
- [ ] Megacity Metro project cloned and opened
- [ ] Basic C# knowledge
- [ ] Familiarity with Unity Editor basics

---

## Day 1: ECS Foundations

**Goal**: Understand what ECS is and how Megacity Metro is structured.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-0:30 | Read Introduction | [00_introduction.md](00_introduction.md) |
| 0:30-1:30 | Read ECS Fundamentals | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| 1:30-2:00 | Explore project in Unity Editor | Open `Assets/Scenes/Main.unity` |
| 2:00-2:30 | Find 5 component files, read their code | `Assets/Scripts/Components/` |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | Read Entity & Component Structure | [02_entity_component_structure.md](02_entity_component_structure.md) |
| 1:00-2:00 | **Exercise**: List all components on `PlayerVehicle` prefab | Use Entity Hierarchy |
| 2:00-2:30 | Complete Chapter 01 exercises | [01_ecs_fundamentals.md](01_ecs_fundamentals.md#exercises) |

### Evening Review
- [ ] Can you explain Entity, Component, System?
- [ ] Can you identify 5 components from the project?
- [ ] Do you understand chunks and archetypes?

---

## Day 2: Systems and Jobs

**Goal**: Master system creation and job scheduling.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:30 | Read Systems and Jobs | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| 1:30-2:30 | Study `ShootingSystem.cs` | `Assets/Scripts/Gameplay/Mix/Shooting/` |
| 2:30-3:00 | Study `LaserJob.cs` | Same folder |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | Read Performance Patterns (Burst section) | [10_performance_patterns.md](10_performance_patterns.md) |
| 1:00-2:00 | **Exercise**: Trace `MoveJob` execution | `PlayerVehicleJobs.cs` |
| 2:00-2:30 | Run project and verify systems in Profiler | Unity Profiler → Entities module |

### Evening Review
- [ ] Can you write a basic `ISystem`?
- [ ] Do you understand `ScheduleParallel` vs `Schedule`?
- [ ] Can you explain why Burst matters?

---

## Day 3: Authoring and Baking

**Goal**: Understand GameObject-to-Entity conversion.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:30 | Read Authoring and Baking | [04_authoring_and_baking.md](04_authoring_and_baking.md) |
| 1:30-2:30 | Study `PlayerVehicleControllerAuthoring.cs` | `Assets/Scripts/Authoring/Player/` |
| 2:30-3:00 | Study `TrafficConfigAuthoring.cs` | `Assets/Scripts/Authoring/Traffic/` |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | **Exercise**: Create a simple authoring component | New component + baker |
| 1:00-1:30 | Read Assembly Organization | [15_assembly_organization.md](15_assembly_organization.md) |
| 1:30-2:30 | **Exercise**: Trace `PlayerSpawner` baking | Find where prefab reference comes from |

### Evening Review
- [ ] Can you write a Baker class?
- [ ] Do you understand `TransformUsageFlags`?
- [ ] Can you explain when baking happens?

---

## Day 4: Netcode Basics

**Goal**: Understand server-authoritative multiplayer.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:30 | Read Netcode for Entities | [05_netcode_for_entities.md](05_netcode_for_entities.md) |
| 1:30-2:30 | Read Client/Server Architecture | [06_client_server_architecture.md](06_client_server_architecture.md) |
| 2:30-3:00 | Study `ClientInGame.cs` | `Assets/Scripts/Gameplay/Client/Netcode/` |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-0:30 | Study `ServerInGame.cs` | `Assets/Scripts/Gameplay/Server/Netcode/` |
| 0:30-1:30 | **Exercise**: Identify all `[GhostField]` in `VehicleHealth` | Components folder |
| 1:30-2:30 | Run two instances locally | Use multiplayer playmode tools |

### Evening Review
- [ ] Can you explain what a Ghost is?
- [ ] Do you understand `[GhostField]` quantization?
- [ ] Can you explain client vs server world?

---

## Day 5: Prediction and Interpolation

**Goal**: Master network latency handling.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:30 | Read Prediction and Interpolation | [07_prediction_and_interpolation.md](07_prediction_and_interpolation.md) |
| 1:30-2:30 | Study `MegacitySmoothing.cs` | `Assets/Scripts/Components/Gameplay/Player/` |
| 2:30-3:00 | Study `PredictedSimulationSystemGroup` usage | Search project |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | **Exercise**: Add latency in PlayMode Tools | Observe prediction behavior |
| 1:00-2:00 | Trace shooting lag compensation | `LaserJob.cs` - `CollisionHistory` |
| 2:00-2:30 | Complete Chapter 07 exercises | [07_prediction_and_interpolation.md](07_prediction_and_interpolation.md#exercises) |

### Evening Review
- [ ] Can you explain client-side prediction?
- [ ] Do you understand smoothing actions?
- [ ] Can you explain lag compensation for shooting?

---

## Day 6: Design Patterns and Deep Dives

**Goal**: Learn ECS patterns and complete systems.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | Read Design Patterns | [08_design_patterns.md](08_design_patterns.md) |
| 0:00-0:30 | Read Clean Code Principles | [09_clean_code_principles.md](09_clean_code_principles.md) |
| 1:30-2:30 | Deep Dive: Player Vehicle System | [11_player_vehicle_system.md](11_player_vehicle_system.md) |

### Afternoon (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-1:00 | Deep Dive: Shooting System | [12_shooting_system.md](12_shooting_system.md) |
| 1:00-2:00 | **Exercise**: Trace damage from input to score update | Full flow |
| 2:00-2:30 | Review Performance Patterns | [10_performance_patterns.md](10_performance_patterns.md) |

### Evening Review
- [ ] Can you implement the Singleton pattern in ECS?
- [ ] Can you trace the full shooting pipeline?
- [ ] Do you understand Aspect pattern benefits?

---

## Day 7: Synthesis and Projects

**Goal**: Apply everything learned.

### Morning (2-3 hours)

| Time | Activity | Resource |
|------|----------|----------|
| 0:00-0:45 | Read Traffic System | [13_traffic_system.md](13_traffic_system.md) |
| 0:45-1:30 | Read UGS Integration | [14_unity_gaming_services.md](14_unity_gaming_services.md) |
| 1:30-2:30 | Review Glossary for terms you missed | [16_glossary.md](16_glossary.md) |

### Afternoon (3-4 hours)

**Mini-Project**: Design a simple power-up system

| Time | Activity |
|------|----------|
| 0:00-0:30 | Design component structure |
| 0:30-1:00 | Create authoring component |
| 1:00-1:30 | Create pickup detection system |
| 1:30-2:00 | Add network synchronization |
| 2:00-2:30 | Test in multiplayer |
| 2:30-3:00 | Document your implementation |

### Evening: Self-Assessment

Rate yourself 1-5 on each topic:
- [ ] ECS fundamentals (Entities, Components, Systems)
- [ ] System and job development
- [ ] Authoring and baking
- [ ] Netcode understanding
- [ ] Prediction and interpolation
- [ ] Design patterns
- [ ] Performance optimization

---

## Completion Checklist

By the end of Day 7, you should be able to:

- [x] Create components, systems, and jobs
- [x] Write Baker classes for conversion
- [x] Understand server-authoritative networking
- [x] Implement client prediction
- [x] Apply ECS design patterns
- [x] Optimize with Burst compiler
- [x] Read and understand the Megacity Metro codebase

---

## What's Next?

After completing this 7-day intensive:

1. **Build something**: Create a small ECS project from scratch
2. **Go deeper**: Use the 30-day schedule for comprehensive mastery
3. **Contribute**: Try modifying Megacity Metro systems
4. **Read source**: Study Unity Entities package source code

---

## Quick Reference

| Day | Focus | Key Chapters |
|-----|-------|--------------|
| 1 | ECS Basics | 00, 01, 02 |
| 2 | Systems/Jobs | 03, 10 |
| 3 | Authoring | 04, 15 |
| 4 | Netcode | 05, 06 |
| 5 | Prediction | 07 |
| 6 | Patterns | 08, 09, 11, 12 |
| 7 | Synthesis | 13, 14, 16, Project |
