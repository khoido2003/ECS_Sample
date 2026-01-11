# Chapter 14: Unity Gaming Services Integration

## Overview

This chapter covers how Megacity Metro integrates with Unity Gaming Services (UGS) for matchmaking, game server hosting, authentication, and voice chat.

---

## Services Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    UNITY GAMING SERVICES                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │ Authentication  │───▶│   Matchmaker    │───▶│   Multiplay │ │
│  │  (Player IDs)   │    │ (Finding Games) │    │  (Servers)  │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                         Vivox                                ││
│  │                   (Voice Chat)                               ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Services Used

| Service | Purpose |
|---------|---------|
| **Authentication** | Player identity and session |
| **Matchmaker** | Finding games/players |
| **Multiplay (Game Server Hosting)** | Dedicated servers |
| **Vivox** | Voice chat |

---

## Authentication

### Setting Up UGS

Before using services, link your Unity project:

1. **Edit → Project Settings → Services**
2. Select your organization
3. Link Unity Project to cloud project

### Authentication Flow

```csharp
// From: Assets/Scripts/UGS/Authentication/AuthenticationServiceController.cs

public class AuthenticationServiceController : MonoBehaviour
{
    public async Task SignInAnonymously()
    {
        try
        {
            await UnityServices.InitializeAsync();
            await AuthenticationService.Instance.SignInAnonymouslyAsync();
            
            string playerId = AuthenticationService.Instance.PlayerId;
            Debug.Log($"Signed in as: {playerId}");
        }
        catch (AuthenticationException ex)
        {
            Debug.LogError($"Authentication failed: {ex.Message}");
        }
    }
}
```

### Player Identity

```csharp
// Store player ID for networking
public struct PlayerUASID : IComponentData
{
    [GhostField] public FixedString64Bytes UASId;
}

// In system
var playerId = AuthenticationService.Instance.PlayerId;
ecb.SetComponent(playerEntity, new PlayerUASID 
{ 
    UASId = playerId 
});
```

---

## Multiplayer Services SDK

### Session API

Megacity Metro uses the new Session API from the Multiplayer Services SDK:

```csharp
using Unity.Services.Multiplayer;

public class SessionManager
{
    public async Task<ISession> CreateSession()
    {
        var options = new SessionOptions
        {
            MaxPlayers = 150,
            IsLocked = false
        };
        
        return await MultiplayerService.Instance.CreateSessionAsync(options);
    }
    
    public async Task<ISession> JoinSession(string sessionId)
    {
        return await MultiplayerService.Instance.JoinSessionAsync(sessionId);
    }
    
    public async Task<IReadOnlyList<ISession>> FindSessions()
    {
        var filter = new SessionFilter();
        var results = await MultiplayerService.Instance.QuerySessionsAsync(filter);
        return results.Sessions;
    }
}
```

---

## Game Server Hosting (Multiplay)

### Server Configuration

Server configuration is done through UGS Dashboard and Deployment window:

**Build Configuration:**
- Linux Server build
- Port 7979 (UDP)
- API key/secret for authentication

### Server Lifecycle

```csharp
// From server bootstrap
public class NetCodeBootstrap : ClientServerBootstrap
{
    public override bool Initialize(string defaultWorldName)
    {
        if (PlayModeContext.IsServer)
        {
            CreateDefaultClientServerWorlds();
            TryStartUgs();  // Initialize server with UGS
            return true;
        }
        // ...
    }
    
    private void TryStartUgs()
    {
#if UNITY_SERVER && !UNITY_EDITOR
        // Server authenticates with UGS
        ServerUtils.InitializeServerWithUgs();
#endif
    }
}
```

### Server Events

```csharp
// Handle server lifecycle events
public class ServerLifecycle
{
    public void OnServerReady()
    {
        // Server is fully initialized
        // Begin accepting players
    }
    
    public void OnServerShutdown()
    {
        // Clean shutdown
        // Save state if needed
    }
}
```

---

## Matchmaker

### Matchmaking Configuration

From `Settings/UGS/matchmaker.json`:

```json
{
    "Queue": {
        "Name": "megacity-metro-queue",
        "MaxPlayersOnTicket": 12
    },
    "Pool": {
        "Timeout": 60
    },
    "Rules": {
        "BackfillEnabled": true,
        "TeamName": "Arena Fighters",
        "TeamCountMin": 100,
        "TeamCountMax": 100,
        "PlayerCountMin": 1,
        "PlayerCountMax": 1
    }
}
```

### Finding a Match

```csharp
public class MatchmakingManager
{
    public async Task<MatchmakingResult> FindMatch()
    {
        try
        {
            // Create matchmaking ticket
            var ticket = await MatchmakerService.Instance.CreateTicketAsync(
                new CreateTicketOptions
                {
                    QueueName = "megacity-metro-queue",
                    Attributes = new Dictionary<string, object>
                    {
                        { "skill", GetPlayerSkill() }
                    }
                });
            
            // Wait for match
            while (ticket.Status == TicketStatus.InQueue)
            {
                await Task.Delay(1000);
                ticket = await MatchmakerService.Instance.GetTicketAsync(ticket.Id);
            }
            
            if (ticket.Status == TicketStatus.Matched)
            {
                return new MatchmakingResult
                {
                    ServerIp = ticket.Assignment.ServerIp,
                    Port = ticket.Assignment.Port
                };
            }
            
            throw new Exception("Match failed");
        }
        catch (MatchmakerServiceException ex)
        {
            Debug.LogError($"Matchmaking failed: {ex.Message}");
            throw;
        }
    }
}
```

### Backfill

For games in progress that need more players:

```csharp
// Server initiates backfill
public async Task RequestBackfill(int currentPlayers, int maxPlayers)
{
    if (currentPlayers < maxPlayers)
    {
        await MatchmakerService.Instance.CreateBackfillTicketAsync(
            new BackfillTicketProperties
            {
                QueueName = "megacity-metro-queue",
                Players = GetCurrentPlayers()
            });
    }
}
```

---

## Vivox Voice Chat

### Vivox Integration

```csharp
// From: Assets/Scripts/Gameplay/Client/Vivox/VivoxController.cs

public class VivoxController : MonoBehaviour
{
    private VivoxUnity.Client m_Client;
    private ILoginSession m_LoginSession;
    private IChannelSession m_ChannelSession;
    
    public async Task Initialize()
    {
        m_Client = new VivoxUnity.Client();
        m_Client.Initialize();
    }
    
    public async Task Login(string playerId)
    {
        var account = new AccountId(
            issuer: "your-issuer",
            name: playerId,
            domain: "your-domain"
        );
        
        m_LoginSession = m_Client.GetLoginSession(account);
        
        await m_LoginSession.BeginLogin(
            uri: new Uri("https://vivox-server"),
            accessToken: GenerateToken(account)
        );
    }
    
    public async Task JoinChannel(string channelName)
    {
        var channelId = new ChannelId(
            issuer: "your-issuer",
            name: channelName,
            domain: "your-domain",
            type: ChannelType.NonPositional
        );
        
        m_ChannelSession = m_LoginSession.GetChannelSession(channelId);
        
        await m_ChannelSession.BeginConnect(
            connectAudio: true,
            connectText: false,
            accessToken: GenerateToken(channelId)
        );
    }
    
    public void SetMuted(bool muted)
    {
        m_ChannelSession.AudioState.Muted = muted;
    }
}
```

### 3D Positional Audio

```csharp
// For spatial voice chat
public void UpdatePlayerPosition(float3 position, float3 forward, float3 up)
{
    if (m_ChannelSession != null)
    {
        m_ChannelSession.Set3DPosition(
            speakerPos: new Vector3(position.x, position.y, position.z),
            listenerPos: new Vector3(position.x, position.y, position.z),
            listenerForward: new Vector3(forward.x, forward.y, forward.z),
            listenerUp: new Vector3(up.x, up.y, up.z)
        );
    }
}
```

---

## Deployment Configuration

### Using the Deployment Window

1. **Window → Services → Deployment**
2. Select configurations to deploy
3. Click "Deploy Selected"

### Configuration Files

Located in `Settings/UGS/`:

```
Settings/UGS/
├── build-config.mbc      # Build configuration
├── fleet.mcf             # Server fleet
├── matchmaker-env.mme    # Matchmaker environment
└── matchmaker-queue.mmq  # Queue configuration
```

### Build Configuration

```yaml
# build-config.mbc
buildName: megacity-metro-server
buildType: server
binaryPath: ./Build/Server.x86_64
commandLine: -port ${PORT} --api-key-id ${API_KEY}
```

---

## Connection Flow

### Complete Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    PLAYER CONNECTION FLOW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. AUTHENTICATE                                                 │
│     └── SignInAnonymouslyAsync() → PlayerID                     │
│                                                                  │
│  2. MATCHMAKE (if multiplayer)                                  │
│     └── CreateTicketAsync() → Wait → ServerIP:Port             │
│                                                                  │
│  3. CONNECT                                                      │
│     └── NetworkStreamDriver.Connect(endpoint)                   │
│                                                                  │
│  4. JOIN GAME                                                   │
│     └── Server spawns player entity                             │
│                                                                  │
│  5. VOICE (optional)                                            │
│     └── Vivox.JoinChannel(gameChannel)                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### ECS Integration

```csharp
// Bootstrap coordinates with UGS
public class NetCodeBootstrap : ClientServerBootstrap
{
    public override bool Initialize(string defaultWorldName)
    {
        if (PlayModeContext.IsServer)
        {
            // Server: Create worlds and start UGS
            CreateDefaultClientServerWorlds();
            TryStartUgs();
        }
        else 
        {
            // Client: Wait for user to matchmake/connect
            ServerConnectionUtils.SetDefaultWorld(true);
        }
        return true;
    }
}
```

---

## Local Development

### Running Without UGS

For local testing:

```csharp
// Direct connection without matchmaking
public void ConnectDirect(string ip, ushort port)
{
    var endpoint = NetworkEndpoint.Parse(ip, port);
    
    World clientWorld = ClientServerBootstrap.ClientWorld;
    var driver = clientWorld.GetExistingSystem<NetworkStreamReceiveSystem>();
    
    driver.Connect(clientWorld.EntityManager, endpoint);
}
```

### Server-Side Local Run

```powershell
# Windows PowerShell
.\Server.exe -port 7979 --api-key-id $env:API_KEY --api-key-secret $env:API_SECRET
```

---

## Error Handling

### Service Failures

```csharp
public async Task SafeMatchmake()
{
    const int maxRetries = 3;
    
    for (int i = 0; i < maxRetries; i++)
    {
        try
        {
            return await FindMatch();
        }
        catch (MatchmakerServiceException ex) when (ex.Reason == "RateLimited")
        {
            await Task.Delay(1000 * (i + 1));  // Exponential backoff
        }
        catch (RequestFailedException ex) when (ex.ErrorCode == CommonErrorCodes.Timeout)
        {
            Debug.LogWarning("Matchmaking timeout, retrying...");
        }
    }
    
    throw new Exception("Matchmaking failed after retries");
}
```

### Connection Fallback

```csharp
public async Task ConnectWithFallback()
{
    try
    {
        // Try matchmaking first
        var result = await FindMatch();
        await Connect(result.ServerIp, result.Port);
    }
    catch (Exception)
    {
        // Fall back to session browser
        var sessions = await FindSessions();
        if (sessions.Count > 0)
        {
            await JoinSession(sessions[0].Id);
        }
    }
}
```

---

## Summary

### Service Integration

| Service | Integration Point |
|---------|-------------------|
| Authentication | Game startup, before networking |
| Matchmaker | Main menu, "Find Match" button |
| Multiplay | Server builds, cloud deployment |
| Vivox | Post-connection, optional |

### Key Classes

| Class | Purpose |
|-------|---------|
| `AuthenticationService` | Player identity |
| `MatchmakerService` | Finding games |
| `MultiplayerService` | Session management |
| `VivoxUnity.Client` | Voice chat |

### Configuration Files

| File | Purpose |
|------|---------|
| `build-config.mbc` | Server build settings |
| `fleet.mcf` | Server fleet configuration |
| `matchmaker-*.mm*` | Matchmaker queues/rules |

---

## Exercises

### Exercise 1: Custom Matchmaking
Design matchmaking attributes for:
- Skill-based matching
- Region preference
- Game mode selection

### Exercise 2: Session Browser
Implement a session browser UI that:
- Lists available sessions
- Shows player counts
- Allows direct join

### Exercise 3: Voice Muting
Implement per-player mute:
- Track muted players
- UI for mute toggle
- Persist across sessions

---

## What's Next

**Next Chapter**: [15 - Assembly Organization](15_assembly_organization.md)

We'll examine the project's assembly structure and dependency management.
