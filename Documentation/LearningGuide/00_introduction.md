# Chapter 00: Introduction to DOTS and Megacity Metro

## Overview

This chapter introduces you to Unity's **Data-Oriented Technology Stack (DOTS)** and provides an overview of the **Megacity Metro** sample project that serves as our learning reference throughout this guide.

---

## What is DOTS?

**DOTS (Data-Oriented Technology Stack)** is Unity's high-performance, multithreaded approach to game development. It consists of three main pillars:

```
┌─────────────────────────────────────────────────────────────┐
│                          DOTS                                │
├───────────────────┬──────────────────┬──────────────────────┤
│   Entity          │      Burst       │       C# Job         │
│   Component       │    Compiler      │       System         │
│   System (ECS)    │                  │                      │
├───────────────────┼──────────────────┼──────────────────────┤
│ Data layout and   │ Optimizing C#    │ Safe, efficient      │
│ game logic        │ to native code   │ multithreading       │
└───────────────────┴──────────────────┴──────────────────────┘
```

### Why DOTS Matters

Traditional Unity development uses **Object-Oriented Programming (OOP)** with GameObjects and MonoBehaviours. While intuitive, this approach has limitations at scale:

| Aspect | Traditional (OOP) | DOTS (DOD) |
|--------|------------------|------------|
| Memory Layout | Scattered objects | Contiguous arrays |
| CPU Cache | Many cache misses | Cache-friendly |
| Threading | Main thread focused | Highly parallel |
| Scaling | Degrades with count | Maintains performance |
| Typical Entities | Hundreds | Tens of thousands |

### The Data-Oriented Mindset

DOTS requires a fundamental shift in thinking:

**Object-Oriented Thinking:**
> "A Vehicle *has* health, *can* move, and *knows* how to shoot."

**Data-Oriented Thinking:**
> "There is health data, movement data, and shooting data. Systems process this data."

This separation of **data** (Components) from **behavior** (Systems) is the core of ECS.

---

## Entity Component System (ECS)

ECS is the architectural pattern at the heart of DOTS:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Entity    │     │  Component  │     │   System    │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ Unique ID   │────▶│ Pure Data   │◀────│   Logic     │
│ No behavior │     │ No behavior │     │ Processes   │
│ No data     │     │ Structs     │     │ queries     │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Entities
- Lightweight identifiers (just an ID)
- No data or behavior of their own
- Collection of component references

### Components
- Pure data containers (C# structs)
- No methods or logic
- Stored contiguously in memory

### Systems
- Contain all the logic
- Query for entities with specific components
- Process data in bulk

---

## Megacity Metro Project Overview

**Megacity Metro** is a production-quality sample that demonstrates Unity's capabilities for large-scale multiplayer games.

### Game Concept

Players pilot hovering vehicles in a massive futuristic city, competing in arena-style combat:

- **Genre**: Multiplayer shooter
- **Players**: Up to 150 concurrent
- **Environment**: Streaming megacity with traffic
- **Combat**: Laser weapons with auto-aim assist
- **Networking**: Server-authoritative with prediction

### Technical Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       Megacity Metro                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │     Player      │  │     Traffic     │  │    Shooting     │ │
│  │    Vehicles     │  │     System      │  │     System      │ │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘ │
│           │                    │                    │           │
│  ┌────────┴────────────────────┴────────────────────┴────────┐ │
│  │                    ECS Foundation                          │ │
│  │  Components │ Systems │ Jobs │ Queries │ Worlds            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                              │                                   │
│  ┌───────────────────────────┴───────────────────────────────┐  │
│  │                  Netcode for Entities                      │  │
│  │  Ghosts │ Prediction │ Interpolation │ RPCs                │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────┴───────────────────────────────┐  │
│  │               Unity Gaming Services                        │  │
│  │  Matchmaking │ Game Server Hosting │ Vivox                 │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Key Features Demonstrated

| Feature | Implementation |
|---------|---------------|
| **150 Players** | Efficient ghost replication with importance scaling |
| **Server Authority** | Damage, scoring, and spawning on server only |
| **Client Prediction** | Movement and shooting predicted locally |
| **Streaming World** | Scene sections loaded based on player position |
| **NPC Traffic** | Thousands of AI vehicles on spline paths |
| **Cross-Platform** | Windows, Mac, Android, iOS support |

---

## Project Structure

Understanding the codebase organization is essential for navigation:

```
Assets/
├── Scripts/
│   ├── Authoring/          # Baking (GameObject → Entity conversion)
│   │   ├── Player/         # Player-related authoring
│   │   ├── Traffic/        # Traffic system authoring
│   │   └── ...
│   │
│   ├── Components/         # ECS component definitions
│   │   ├── Gameplay/       # Game logic components
│   │   │   ├── Player/     # Player components
│   │   │   ├── Vehicle/    # Vehicle components
│   │   │   └── Traffic/    # Traffic components
│   │   └── ...
│   │
│   ├── Gameplay/           # ECS systems and jobs
│   │   ├── Client/         # Client-only systems
│   │   ├── Server/         # Server-only systems
│   │   └── Mix/            # Shared systems (prediction)
│   │
│   ├── UGS/                # Unity Gaming Services
│   └── Utils/              # Utility code
│
└── Documentation/          # Project documentation
```

### Assembly Organization

The project uses separate assemblies for clean separation:

| Assembly | Purpose | Included In |
|----------|---------|-------------|
| `Unity.MegacityMetro.Components` | Component definitions | Client & Server |
| `Unity.MegacityMetro.Authoring` | Baking code | Editor only |
| `Unity.MegacityMetro.Client` | Client systems | Client builds |
| `Unity.MegacityMetro.Server` | Server systems | Server builds |
| `Unity.MegacityMetro.Mix` | Shared systems | Client & Server |

---

## Running the Project

### Single Player Mode

1. Open the **Menu** scene: `Assets/Scenes/Menu`
2. Press **Play** in the Unity Editor
3. Select **Single Player** mode

### Multiplayer Mode (Local)

1. Set **PlayMode Type** to `Client & Server`:
   - Window → Multiplayer → PlayMode Tools
2. Press **Play**
3. Both Client and Server worlds will be created

### Inspecting ECS

Use the **Entities Hierarchy** window to inspect ECS:
- Window → Entities → Hierarchy
- Select the desired World (Client/Server) from dropdown

---

## Core Concepts Summary

Before diving into detailed chapters, here's a quick reference:

### ECS Terms

| Term | Definition |
|------|------------|
| **Entity** | A unique identifier for a game object |
| **Component** | A struct containing data |
| **System** | Code that processes entities |
| **World** | Container for entities and systems |
| **Archetype** | Unique combination of component types |
| **Chunk** | Memory block storing entities of same archetype |

### Netcode Terms

| Term | Definition |
|------|------------|
| **Ghost** | A networked entity synchronized across clients |
| **GhostField** | A component field replicated over the network |
| **Prediction** | Client simulating future state before server confirms |
| **Interpolation** | Smoothing between networked states |
| **Server Authority** | Server has final say on game state |

### DOTS Terms

| Term | Definition |
|------|------------|
| **Burst** | Compiler that optimizes C# to native code |
| **Job** | A unit of work that can run on worker threads |
| **NativeArray** | Unmanaged array for use in jobs |
| **Baking** | Converting GameObjects to entities at build time |

---

## What's Next

You now understand:
- ✅ What DOTS is and why it matters
- ✅ The ECS architectural pattern
- ✅ Megacity Metro's technical overview
- ✅ Project structure and organization

**Next Chapter**: [01 - ECS Fundamentals](01_ecs_fundamentals.md)

We'll explore Entities, Components, and Systems in detail with hands-on examples from the Megacity Metro codebase.

---

## Quick Reference

### Key Files to Explore

| Concept | Example File |
|---------|--------------|
| Simple Component | `Assets/Scripts/Components/Gameplay/Vehicle/VehicleHealth.cs` |
| Complex Component | `Assets/Scripts/Components/Gameplay/Vehicle/VehicleLaser.cs` |
| System | `Assets/Scripts/Gameplay/Client/Netcode/ClientInGame.cs` |
| Job | `Assets/Scripts/Gameplay/Mix/Player/Jobs/PlayerVehicleJobs.cs` |
| Authoring | `Assets/Scripts/Authoring/Player/PlayerVehicleControllerAuthoring.cs` |

### Useful Editor Windows

| Window | Menu Path | Purpose |
|--------|-----------|---------|
| Entities Hierarchy | Window → Entities → Hierarchy | Inspect entities |
| Systems | Window → Entities → Systems | View active systems |
| Archetypes | Window → Entities → Archetypes | Memory layout |
| Components | Window → Entities → Components | Component inspector |
