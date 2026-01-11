# 30-Day Comprehensive ECS Learning Schedule

## Overview

This 30-day schedule provides a thorough, paced approach to mastering Unity ECS and the Megacity Metro codebase. Plan for **1.5-2.5 hours of study per day**, perfect for learning alongside work or school.

> [!TIP]
> Consistency beats intensity. Short daily sessions are more effective than rare marathon sessions.

---

## Schedule Overview

| Week | Focus | Days |
|------|-------|------|
| **Week 1** | ECS Foundations | Days 1-7 |
| **Week 2** | Systems, Jobs, Authoring | Days 8-14 |
| **Week 3** | Networking & Prediction | Days 15-21 |
| **Week 4** | Patterns, Deep Dives, Projects | Days 22-30 |

---

## Week 1: ECS Foundations

### Day 1 - Introduction to DOTS
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Introduction | 45 min | [00_introduction.md](00_introduction.md) |
| Open Megacity Metro project | 15 min | Unity Editor |
| Explore project folders | 30 min | `Assets/Scripts/` |

**Homework**: Write down 3 things that surprised you about DOTS.

---

### Day 2 - What are Entities?
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read ECS Fundamentals (Entities section) | 30 min | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| Open Entity Hierarchy window | 15 min | Window → Entities → Hierarchy |
| Run game, observe entities | 30 min | Play mode |
| Take notes on entity counts | 15 min | Note observations |

**Homework**: How many entities exist in a typical game scene?

---

### Day 3 - What are Components?
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read ECS Fundamentals (Components section) | 30 min | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| Read Entity & Component Structure (first half) | 45 min | [02_entity_component_structure.md](02_entity_component_structure.md) |
| Study `VehicleHealth.cs` | 30 min | `Assets/Scripts/Components/` |
| Find 3 more component files | 15 min | Same folder |

**Homework**: What's the difference between `IComponentData` and `IBufferElementData`?

---

### Day 4 - Component Types Deep Dive
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Entity & Component Structure (second half) | 45 min | [02_entity_component_structure.md](02_entity_component_structure.md) |
| Study `PlayerVehicleInput.cs` | 20 min | Components folder |
| Study `SpawnPointElement.cs` | 20 min | Find buffer example |
| Complete Chapter 02 exercises | 35 min | End of chapter |

**Homework**: Create a mind map of component types.

---

### Day 5 - What are Systems?
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read ECS Fundamentals (Systems section) | 30 min | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| Study `ShootingSystem.cs` | 30 min | `Assets/Scripts/Gameplay/Mix/` |
| Identify system attributes | 15 min | Look for `[UpdateInGroup]` |
| Note system dependencies | 15 min | Look for `RequireForUpdate` |

**Homework**: Why do systems use `RequireForUpdate`?

---

### Day 6 - Worlds and Queries
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read ECS Fundamentals (Worlds, Queries) | 30 min | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| Study query usage in systems | 30 min | Search for `SystemAPI.Query` |
| Run with both Client and Server worlds | 30 min | Multiplayer PlayMode Tools |

**Homework**: What's the difference between ClientWorld and ServerWorld?

---

### Day 7 - Week 1 Review
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Review Glossary (A-E) | 30 min | [16_glossary.md](16_glossary.md) |
| Complete all Chapter 01 exercises | 45 min | [01_ecs_fundamentals.md](01_ecs_fundamentals.md) |
| Self-assessment quiz | 30 min | Below |
| Rest and reflect | 15 min | |

**Week 1 Quiz**:
1. What are the three parts of ECS?
2. Name 3 component interfaces.
3. When does a system's OnUpdate run?
4. What is an archetype?
5. How do queries filter entities?

---

## Week 2: Systems, Jobs, and Authoring

### Day 8 - ISystem Deep Dive
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Systems and Jobs (ISystem section) | 45 min | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| Study `ClientInGame.cs` | 30 min | Client/Netcode folder |
| Study lifecycle methods | 30 min | OnCreate, OnUpdate, OnDestroy |
| Take notes | 15 min | |

**Homework**: What are the three lifecycle methods of ISystem?

---

### Day 9 - System Attributes
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Systems and Jobs (Attributes section) | 30 min | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| Find all `[UpdateInGroup]` usages | 30 min | Search project |
| Find all `[WorldSystemFilter]` usages | 30 min | Search project |

**Homework**: List 5 different system groups and their purposes.

---

### Day 10 - IJobEntity Basics
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Systems and Jobs (Jobs section) | 45 min | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| Study `MoveJob` in detail | 30 min | `PlayerVehicleJobs.cs` |
| Study job attributes | 30 min | `[BurstCompile]`, `[WithAll]` |
| Try to explain the job | 15 min | Write it in your own words |

**Homework**: What does `[WithAll(typeof(Simulate))]` do?

---

### Day 11 - Job Scheduling
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read about scheduling | 30 min | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| Study `ScheduleParallel` vs `Schedule` | 30 min | Find both usages |
| Understand job dependencies | 30 min | Look at `state.Dependency` |

**Homework**: When should you use `Schedule` instead of `ScheduleParallel`?

---

### Day 12 - Component Lookups
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read about ComponentLookup | 30 min | [03_systems_and_jobs.md](03_systems_and_jobs.md) |
| Study `DamageJob.cs` | 45 min | Server/Shooting folder |
| Understand `[ReadOnly]` importance | 30 min | Compare lookups |
| Complete exercises | 15 min | |

**Homework**: Why are lookups slower than query parameters?

---

### Day 13 - Authoring Components
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Authoring and Baking | 60 min | [04_authoring_and_baking.md](04_authoring_and_baking.md) |
| Study `PlayerVehicleControllerAuthoring.cs` | 30 min | Authoring folder |
| Identify all components added | 30 min | List them |

**Homework**: What is the purpose of `[BakingVersion]`?

---

### Day 14 - Week 2 Review
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Review Glossary (F-J) | 30 min | [16_glossary.md](16_glossary.md) |
| Complete Chapter 03 exercises | 45 min | |
| Complete Chapter 04 exercises | 30 min | |
| Self-assessment | 15 min | |

**Week 2 Quiz**:
1. Difference between `ISystem` and `SystemBase`?
2. What does Burst compiler do?
3. When to use `ComponentLookup`?
4. What is baking?
5. What does `TransformUsageFlags.Dynamic` mean?

---

## Week 3: Networking and Prediction

### Day 15 - Server-Authoritative Architecture
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Netcode for Entities (intro) | 45 min | [05_netcode_for_entities.md](05_netcode_for_entities.md) |
| Read Client/Server Architecture | 45 min | [06_client_server_architecture.md](06_client_server_architecture.md) |
| Study assembly organization | 30 min | Find Client vs Server folders |

**Homework**: Why is the server the "source of truth"?

---

### Day 16 - Ghost System
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read about Ghosts | 45 min | [05_netcode_for_entities.md](05_netcode_for_entities.md) |
| Find all `[GhostComponent]` usages | 30 min | Search project |
| Study `VehicleMovementState.cs` | 30 min | Note GhostField usages |
| List synced vs non-synced fields | 15 min | |

**Homework**: What determines if a component is synced?

---

### Day 17 - GhostField Deep Dive
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Study GhostField parameters | 30 min | Quantization, Smoothing |
| Find different quantization values | 30 min | Search for `Quantization =` |
| Understand bandwidth implications | 30 min | Take notes |

**Homework**: Why use `Quantization = 1000`?

---

### Day 18 - Input Handling
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read about `IInputComponentData` | 30 min | [05_netcode_for_entities.md](05_netcode_for_entities.md) |
| Study `PlayerVehicleInputSystem.cs` | 45 min | Client folder |
| Trace input from keyboard to entity | 45 min | Full flow |

**Homework**: How does input get from client to server?

---

### Day 19 - Client-Side Prediction
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Prediction and Interpolation | 60 min | [07_prediction_and_interpolation.md](07_prediction_and_interpolation.md) |
| Study `PredictedSimulationSystemGroup` | 30 min | Find systems in this group |
| Understand `Simulate` component | 30 min | Find [WithAll(typeof(Simulate))] |

**Homework**: Why do we need client prediction?

---

### Day 20 - Interpolation and Smoothing
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Study smoothing actions | 45 min | [07_prediction_and_interpolation.md](07_prediction_and_interpolation.md) |
| Study `MegacitySmoothing.cs` | 45 min | Detailed analysis |
| Test with artificial latency | 30 min | PlayMode tools |

**Homework**: What is the difference between prediction and interpolation?

---

### Day 21 - Week 3 Review
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Review Glossary (K-S) | 30 min | [16_glossary.md](16_glossary.md) |
| Complete Chapter 05 exercises | 30 min | |
| Complete Chapter 07 exercises | 30 min | |
| Self-assessment | 30 min | |

**Week 3 Quiz**:
1. What is a Ghost?
2. What does `GhostField` quantization do?
3. Why separate Client and Server worlds?
4. What is lag compensation?
5. When does smoothing occur?

---

## Week 4: Patterns, Deep Dives, and Projects

### Day 22 - ECS Design Patterns
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Design Patterns | 75 min | [08_design_patterns.md](08_design_patterns.md) |
| Find Singleton pattern examples | 20 min | Search project |
| Find Aspect examples | 25 min | Search for `IAspect` |

**Homework**: When should you use an Aspect?

---

### Day 23 - Clean Code in ECS
**Time: 1.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Clean Code Principles | 60 min | [09_clean_code_principles.md](09_clean_code_principles.md) |
| Review naming conventions | 15 min | Check your notes |
| Find anti-patterns in project | 15 min | Are there any? |

**Homework**: How does SRP apply to components?

---

### Day 24 - Performance Optimization
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Performance Patterns | 60 min | [10_performance_patterns.md](10_performance_patterns.md) |
| Use Unity Profiler | 30 min | Analyze frame |
| Identify performance bottlenecks | 30 min | Take notes |

**Homework**: What are 3 Burst restrictions?

---

### Day 25 - Player Vehicle Deep Dive
**Time: 2.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Player Vehicle System | 90 min | [11_player_vehicle_system.md](11_player_vehicle_system.md) |
| Trace input to movement | 30 min | Full flow |
| Take detailed notes | 30 min | Create diagram |

**Homework**: Draw the player vehicle data flow diagram.

---

### Day 26 - Shooting System Deep Dive
**Time: 2.5 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Shooting System | 90 min | [12_shooting_system.md](12_shooting_system.md) |
| Study auto-aim implementation | 30 min | `AutoAimHitsCollector` |
| Understand lag compensation | 30 min | Historical physics |

**Homework**: How does auto-aim work?

---

### Day 27 - Traffic and UGS
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Read Traffic System | 45 min | [13_traffic_system.md](13_traffic_system.md) |
| Read Unity Gaming Services | 45 min | [14_unity_gaming_services.md](14_unity_gaming_services.md) |
| Read Assembly Organization | 30 min | [15_assembly_organization.md](15_assembly_organization.md) |

**Homework**: How are blob assets used in traffic?

---

### Day 28 - Mini-Project Day 1
**Time: 2.5 hours**

**Project: Create a Power-up System**

| Activity | Duration |
|----------|----------|
| Design component structure | 30 min |
| Create `PowerUp` component | 30 min |
| Create `PowerUpAuthoring` | 30 min |
| Create pickup detection system | 60 min |

---

### Day 29 - Mini-Project Day 2
**Time: 2.5 hours**

**Project: Continue Power-up System**

| Activity | Duration |
|----------|----------|
| Add network synchronization | 45 min |
| Create server-side application | 45 min |
| Test in multiplayer | 30 min |
| Debug and fix issues | 30 min |

---

### Day 30 - Final Review and Celebration!
**Time: 2 hours**

| Activity | Duration | Resource |
|----------|----------|----------|
| Review full Glossary | 30 min | [16_glossary.md](16_glossary.md) |
| Complete final assessment | 45 min | Below |
| Document your project | 30 min | |
| Celebrate! | 15 min | 🎉 |

**Final Assessment**:
1. Explain ECS to a beginner
2. Create a component, system, and job from memory
3. Explain Netcode ghost synchronization
4. Describe client prediction flow
5. Name 5 ECS design patterns
6. What makes code Burst-compatible?
7. Trace the shooting system end-to-end

---

## Completion Checklist

By the end of 30 days, you should be able to:

- [x] Explain ECS architecture confidently
- [x] Create components, systems, and jobs
- [x] Write authoring components and bakers
- [x] Understand Netcode for Entities
- [x] Implement client-side prediction
- [x] Apply ECS design patterns
- [x] Optimize with Burst compiler
- [x] Build a complete networked feature
- [x] Read and modify Megacity Metro code

---

## What's Next?

### Immediate (Next Week)
- Build another mini-project
- Contribute to Megacity Metro

### Short Term (1-3 Months)
- Create your own ECS game
- Study Unity Entities source code
- Join Unity DOTS forums

### Long Term (3+ Months)
- Advanced physics integration
- Custom rendering with Entities Graphics
- Performance profiling mastery

---

## Quick Reference

| Week | Days | Focus | Chapters |
|------|------|-------|----------|
| 1 | 1-7 | Foundations | 00, 01, 02 |
| 2 | 8-14 | Systems, Jobs, Authoring | 03, 04 |
| 3 | 15-21 | Networking, Prediction | 05, 06, 07 |
| 4 | 22-30 | Patterns, Deep Dives, Project | 08-16 |
