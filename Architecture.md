# Architecture

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Core Components](#core-components)
- [Data Models](#data-models)
- [Services](#services)
- [Design Patterns](#design-patterns)
- [Deployment Architecture](#deployment-architecture)
- [Technology Stack](#technology-stack)

---

## Overview

The Coin Flip Game is a client-centric progressive web application built on Blazor WebAssembly with optional Azure Functions backend support. The architecture emphasizes:

- **Client-First Design**: All game logic executes in the browser
- **Offline-Capable**: Full functionality without network connectivity
- **Progressive Enhancement**: Optional API features for extended functionality
- **State Persistence**: LocalStorage-based progress tracking
- **Modularity**: Plugin-style coin type system for easy expansion

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser (Client)                         │
│  ┌────────────────────────────────────────────────────────┐ │
│  │             Blazor WebAssembly Application             │ │
│  │                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐   │ │
│  │  │   Components │  │   Services   │  │   Models    │   │ │
│  │  │  (UI Layer)  │  │ (Game Logic) │  │ (Data/DTOs) │   │ │
│  │  └──────────────┘  └──────────────┘  └─────────────┘   │ │
│  │                                                        │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │         Browser LocalStorage                     │  │ │
│  │  │  • User Progress  • Coin Selection  • Settings   │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  │                                                        │ │
│  │  ┌──────────────────────────────────────────────────┐  │ │
│  │  │         JavaScript Interop Layer                 │  │ │
│  │  │  • Particles  • Audio  • Haptics  • Animations   │  │ │
│  │  └──────────────────────────────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS (Optional)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        Azure Cloud                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          Azure Functions (HTTP API)                    │ │
│  │  • Version Information                                 │ │
│  │  • Future: Coin Data Management                        │ │
│  └────────────────────────────────────────────────────────┘ │
│                              │                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          Azure Blob Storage                            │ │
│  │  • Coin Images (with caching)                          │ │
│  └────────────────────────────────────────────────────────┘ │
│                              │                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          Azure SQL Database (Future)                   │ │
│  │  • Coin Metadata  • Unlock Conditions  • Effects       │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Architectural Layers

#### 1. Presentation Layer (Blazor Components)
- **Razor Components**: UI rendering and user interaction
- **Component Hierarchy**: Modular, reusable component structure
- **State Management**: Component-scoped and service-injected state
- **Event Handling**: User inputs, animations, and game events

#### 2. Business Logic Layer (Services)
- **CoinService**: Manages coin types, categories, and metadata
- **UnlockProgressService**: Tracks user progress and unlock conditions
- **UpdateService**: Handles app updates and cache management
- **ApiVersionService**: Communicates with backend for version checks

#### 3. Data Layer
- **LocalStorage**: Primary persistence mechanism (client-side)
- **In-Memory Cache**: Service-level caching for coin data
- **Future: Azure SQL**: Centralized coin metadata storage

#### 4. Integration Layer
- **JavaScript Interop**: Audio, particles, haptics, physics
- **HTTP Client**: Optional API communication
- **Service Worker**: Offline support and caching

---

## Project Structure

### Solution Organization

```
Coin-Flip-Game/
├── CoinFlipGame.App/              # Main Blazor WebAssembly Application
├── CoinFlipGame.Api/              # Azure Functions Backend (Optional)
├── CoinFlipGame.Lib/              # Shared Data Models & Entities
├── CoinFlipGame.Shared/           # Cross-Project Shared Code
├── CoinFlipGame.ImageUploader/    # Utility: Bulk Image Upload Tool
└── docs/                          # Documentation & Wiki
```

### Project Dependencies

```
CoinFlipGame.App
├── References
│   └── CoinFlipGame.Shared
└── NuGet Packages
    ├── Microsoft.AspNetCore.Components.WebAssembly (8.0.*)
    └── Blazored.LocalStorage (4.5.0)

CoinFlipGame.Api
├── References
│   ├── CoinFlipGame.Lib
│   └── CoinFlipGame.Shared
└── NuGet Packages
    ├── Microsoft.Azure.Functions.Worker (1.21.0)
    ├── Microsoft.EntityFrameworkCore.SqlServer (8.*)
    ├── Azure.Storage.Blobs (12.*)
    └── Microsoft.Extensions.Caching.Memory (8.*)

CoinFlipGame.Lib
└── References
    └── None (Pure .NET 8 library)

CoinFlipGame.Shared
└── References
    └── None (Pure .NET 8 library)

CoinFlipGame.ImageUploader
└── NuGet Packages
    ├── Azure.Storage.Blobs (12.*)
    ├── SixLabors.ImageSharp (3.*)
    └── Microsoft.Extensions.* (8.*)
```

---

## Core Components

### CoinFlipGame.App - Main Application

#### Key Components

##### **Home.razor / Home.razor.cs**
**Purpose**: Main game interface  
**Responsibilities**:
- Coin flip logic and animation orchestration
- User interaction handling (click, drag, hold)
- Super flip mechanic (750ms charge timer)
- Streak tracking (heads/tails separate)
- Unlock notification display
- Coin selection state management

**Key Methods**:
- `FlipCoin()`: Standard coin flip execution
- `StartHold()` / `EndHold()`: Super flip charge mechanics
- `OnAfterRenderAsync()`: Service initialization
- `HandleCoinSelection()`: Face selection from drawer

##### **CoinDrawer.razor**
**Purpose**: Coin selection interface  
**Responsibilities**:
- Display unlocked vs locked coins
- Filter by category (JP Logo, Zodiac, Achievement, etc.)
- Show unlock progress for locked coins
- Enable/disable "Random" mode per face

##### **CoinPreviewModal.razor**
**Purpose**: Detailed coin viewer  
**Responsibilities**:
- Display coin metadata (rarity, unlock requirements, effects)
- Show unlock progress percentages
- Render 3D coin preview with animation
- Display prerequisite chains

##### **AchievementAnimation.razor**
**Purpose**: Unlock celebration overlay  
**Responsibilities**:
- Animated unlock notifications
- Sound effects and haptic feedback
- Particle effects integration
- Auto-dismiss with queue management

##### **UnlockTooltip.razor**
**Purpose**: Contextual unlock hints  
**Responsibilities**:
- Display progress bars for active unlock conditions
- Show requirements for characteristic-based unlocks
- Real-time progress updates

#### Key Models

##### **CoinImage**
```csharp
public class CoinImage
{
    public string Name { get; set; }             // Filename
    public string Path { get; set; }             // Full path (/img/coins/...)
    public CoinType Type { get; set; }           // Parent coin type
    public UnlockCondition? UnlockCondition { get; set; }  // How to unlock
    public CoinEffect? Effect { get; set; }      // Special ability
}
```

##### **UserProgress**
```csharp
public class UserProgress
{
    public int TotalFlips { get; set; }
    public int HeadsFlips { get; set; }
    public int TailsFlips { get; set; }
    public int LongestHeadsStreak { get; set; }
    public int LongestTailsStreak { get; set; }
    public Dictionary<string, int> CoinLandCounts { get; set; }
    public List<string> RandomUnlockedCoins { get; set; }
    public Dictionary<string, DateTime> CoinUnlockTimestamps { get; set; }
    public Dictionary<string, int> CharacteristicConsecutiveCounts { get; set; }
}
```

##### **CoinType (Abstract Base Class)**
```csharp
public abstract class CoinType
{
    public abstract string Name { get; }
    public abstract string BasePath { get; }
    public abstract string Category { get; }
    public virtual List<string> GetCoinFiles() { ... }
    public virtual Dictionary<string, UnlockCondition> GetUnlockConditions() { ... }
}
```

**Concrete Implementations**:
- `JpLogoCoinType`: Default/starter coins
- `ZodiakCoinType`: Zodiac-themed coins
- `AchievementCoinType`: Milestone-based unlocks
- `RandomCoinType`: Special "Random" selector coin
- `LeatherCoinType`: Texture-themed coins
- `PowersCoinType`: Effect-based coins
- `ComboCoinType`: Multi-effect coins

##### **UnlockCondition**
```csharp
public class UnlockCondition
{
    public UnlockConditionType Type { get; set; }
    public int RequiredCount { get; set; }
    public double UnlockChance { get; set; }
    public string? RequiredCoinPath { get; set; }
    public List<string>? RequiredCoinPaths { get; set; }
    public List<UnlockCondition>? Prerequisites { get; set; }
    public StreakSide? StreakSide { get; set; }
    public bool RequiresActiveCoin { get; set; }
    public CoinCharacteristicFilter CharacteristicFilter { get; set; }
    public int ConsecutiveCount { get; set; }
    // ... additional properties
}
```

**Unlock Condition Types**:
1. **None**: Always unlocked
2. **TotalFlips**: Reach X total flips (e.g., 10, 100, 1000)
3. **HeadsFlips**: Reach X heads flips
4. **TailsFlips**: Reach X tails flips
5. **Streak**: Achieve X consecutive flips (heads or tails)
6. **LandOnCoin**: Land on specific coin X times
7. **RandomChance**: Random unlock with % chance
8. **LandOnMultipleCoins**: Land on all coins in set X times each
9. **LandOnCoinsWithCharacteristics**: Consecutive landings matching criteria

##### **CoinEffect**
```csharp
public class CoinEffect
{
    public CoinEffectType Type { get; set; }
    public string Description { get; set; }
    public double Magnitude { get; set; }
    public bool AppliesToOppositeSide { get; set; }
}
```

**Effect Types**:
- **None**: No special effect
- **AutoClick**: Passive flipping (1 flip/second)
- **Weighted**: Bias coin DOWN (land on this side more)
- **Shaved**: Bias coin UP (land on opposite side more)
- **Combo**: Boost opposite side's effect magnitude

---

## Services

### CoinService

**Purpose**: Central management for coin types and metadata  
**Lifecycle**: Scoped (per user session)

**Key Responsibilities**:
- Register and retrieve coin types
- Load coin images from file system
- Cache coin metadata for performance
- Apply unlock conditions and effects to coins
- Provide category-based filtering
- Support dynamic coin list generation (for Completionist unlock)

**Key Methods**:
```csharp
IEnumerable<CoinType> GetAllCoinTypes()
Task<List<CoinImage>> GetAvailableCoinsAsync(CoinType coinType)
Task<Dictionary<CoinType, List<CoinImage>>> GetAllAvailableCoinsAsync()
CoinType? GetCoinTypeByName(string name)
void ClearCache()
Task<List<string>> GetAllUnlockableCoinPathsAsync(string? excludeCoinPath)
```

**Caching Strategy**:
- In-memory dictionary cache keyed by `{CoinType.Name}_{CoinType.BasePath}`
- Cache persists for lifetime of service (session)
- Manual invalidation via `ClearCache()` when needed

---

### UnlockProgressService

**Purpose**: Track user progress and evaluate unlock conditions  
**Lifecycle**: Scoped (per user session)

**Key Responsibilities**:
- Track flip statistics (total, heads, tails, streaks)
- Track coin landing counts
- Evaluate unlock conditions in real-time
- Handle random chance unlocks with multipliers
- Manage characteristic-based consecutive tracking
- Persist/restore progress from LocalStorage
- Generate progress descriptions for UI

**Key Methods**:
```csharp
Task InitializeAsync()
List<CoinImage> TrackCoinLanding(string coinPath, bool isHeads, int currentStreak, ...)
List<CoinImage> TryRandomUnlocks(string usedCoinPath, List<CoinImage> allCoins, double multiplier, ...)
bool IsUnlocked(CoinImage coin)
string GetProgressDescription(CoinImage coin)
int GetCoinLandCount(string coinPath)
DateTime? GetUnlockTimestamp(string coinPath)
Task ResetProgressAsync()
```

**State Management**:
- **In-Memory State**: Active during session (dictionaries, counters)
- **Persistent State**: Saved to LocalStorage as `UserProgress` JSON
- **Previous Values Tracking**: Captures thresholds for "just unlocked" detection

**Unlock Logic Flow**:
```
1. User flips coin
2. TrackCoinLanding() updates counters
3. CheckNewlyUnlockedCoins() evaluates all locked coins
4. For each coin:
   - Check if prerequisites are met
   - Evaluate primary unlock condition
   - Detect threshold crossing (prev < required && current >= required)
5. TryRandomUnlocks() rolls for chance-based unlocks
   - Apply super flip multiplier (3x)
   - Apply double-chance multiplier (2x if both faces match)
   - Roll random number against effective chance
6. Return newly unlocked coins for notification
```

**Characteristic-Based Unlocks**:
- Tracks consecutive landings matching filter criteria
- Filters: Specific coins, unlock type, effect type, prerequisite count, etc.
- Resets counter if landing doesn't match
- Example: "Land on 5 consecutive coins with effects"

---

### ApiVersionService

**Purpose**: Communicate with Azure Functions backend  
**Lifecycle**: Scoped (per user session)

**Key Responsibilities**:
- Fetch current version from `/api/version`
- Compare client vs server versions
- Provide version info for update prompts

**Deployment Note**: Currently used for version checks; future expansion for coin metadata sync.

---

### UpdateService

**Purpose**: Manage app updates and service worker cache  
**Lifecycle**: Scoped (per user session)

**Key Responsibilities**:
- Check for new versions on app start
- Trigger service worker cache refresh
- Display update notifications to user
- Force reload after update installation

---

### FileSystemCoinScanner (Unused in Production)

**Purpose**: Development utility for scanning wwwroot/img/coins/  
**Note**: Blazor WASM cannot scan file system at runtime. Coin files are hardcoded in `CoinType.GetCoinFiles()` implementations.

---

## Data Models

### CoinFlipGame.Lib - Shared Entities

#### Coin Entity (Database Model)
```csharp
[Table("Coins", Schema = "CFG")]
public class Coin
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public string? FlavorText { get; set; }
    public string? UnlockDescription { get; set; }
    public string Path { get; set; }
    public CoinTypes CoinType { get; set; }
    public string? Category { get; set; }
    public string? Rarity { get; set; }
    public bool IsAlwaysUnlocked { get; set; }
    
    // JSON columns
    public string? UnlockCriteria { get; set; }      // UnlockCondition
    public string? Prerequisites { get; set; }       // List<UnlockCondition>
    public string? Effects { get; set; }             // CoinEffect
    
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public bool IsActive { get; set; }
    public int? SortOrder { get; set; }
}
```

**Future Architecture Note**: The database model is designed for centralized coin management. Current app uses hardcoded coin data in `CoinType` classes. Migration path:
1. Seed database with existing coins
2. Create API endpoints for fetching coins
3. Update `CoinService` to load from API instead of hardcoded types
4. Maintain backward compatibility with local fallback

---

### CoinFlipGame.Shared - Version Management

#### AppVersion
```csharp
public class AppVersion
{
    public const string Version = "1.5.12";
    public const string BuildTime = "20250120000000";
    public static string CacheBuster => $"v={Version}-{BuildTime}";
    public static string FullVersion => $"{Version}+{BuildTime}";
}
```

**Usage**:
- Client app displays version in About modal
- API returns version via `/api/version` endpoint
- UpdateService compares versions to trigger update prompts
- Cache busting for static assets

---

## Design Patterns

### 1. Strategy Pattern - Coin Types
**Implementation**: Abstract `CoinType` base class with concrete implementations  
**Purpose**: Encapsulate coin-specific logic (file lists, unlock conditions, effects)  
**Benefit**: Easy to add new coin categories without modifying core services

```csharp
// Base strategy
public abstract class CoinType { ... }

// Concrete strategies
public class ZodiakCoinType : CoinType { ... }
public class PowersCoinType : CoinType { ... }
```

### 2. Repository Pattern - CoinService
**Implementation**: `CoinService` acts as repository for coin metadata  
**Purpose**: Abstract data access (file system, future: API/database)  
**Benefit**: Decouples UI from data source, enables future migration to API

### 3. Observer Pattern - State Updates
**Implementation**: Blazor's `StateHasChanged()` triggers re-renders  
**Purpose**: Reactive UI updates when progress changes  
**Benefit**: Automatic UI synchronization with state

### 4. Factory Pattern - Unlock Condition Evaluation
**Implementation**: `IsConditionMet()` switch statement on `UnlockConditionType`  
**Purpose**: Centralized logic for evaluating different unlock types  
**Benefit**: Single source of truth for unlock evaluation

### 5. Decorator Pattern - Effect Stacking
**Implementation**: `CoinEffect` with `AppliesToOppositeSide` and `Combo` type  
**Purpose**: Boost effects across coin faces  
**Benefit**: Complex effect interactions with simple data model

### 6. Singleton Pattern - Service Registration
**Implementation**: Azure Functions services registered as singletons  
**Purpose**: Shared memory cache across function invocations  
**Benefit**: Performance optimization for blob storage caching

---

## Deployment Architecture

### Azure Static Web Apps

**Production Environment**:
```
https://coin.joshparsons.ca
├── Static Web App (Blazor WASM)
│   ├── wwwroot/          # Served via CDN
│   └── _framework/       # Blazor runtime
└── Managed Functions (Optional)
    └── /api/*            # Azure Functions endpoints
```

**Deployment Flow**:
```
1. GitHub Push (main branch)
   ├── GitHub Actions workflow triggered
   ├── Build Blazor WASM app (Release)
   ├── Build Azure Functions (if configured)
   └── Deploy to Azure Static Web Apps

2. Azure Static Web Apps
   ├── Upload to blob storage
   ├── Distribute via global CDN
   └── Link to managed Functions backend
```

**Configuration Files**:
- `staticwebapp.config.json`: Routing, headers, redirects
- `host.json`: Azure Functions configuration
- `local.settings.json`: Local development secrets (not deployed)

---

### Azure Functions Backend (Optional)

**Current Endpoints**:
- `GET /api/version`: Returns app version info

**Future Endpoints** (Planned):
- `GET /api/coins`: List all coins with metadata
- `GET /api/coins/{id}`: Get specific coin details
- `POST /api/coins`: Admin endpoint to add coins
- `PUT /api/coins/{id}`: Admin endpoint to update coins

**Services**:
- **CoinStorageService**: Azure Blob Storage client with memory caching
  - Cache TTL: 60 minutes (configurable)
  - Handles image uploads, downloads, existence checks
  - Invalidates cache on write operations

---

### Azure Blob Storage

**Container**: `coin-images`  
**Structure**:
```
coin-images/
├── AI/
│   ├── coin1.png
│   └── coin2.png
├── Zodiac/
│   ├── Ram.png
│   └── Dragon.png
└── Powers/
    └── Weighted.png
```

**Access**: Public read, authenticated write  
**Caching**: Memory cache in API + CDN edge caching  
**Upload Tool**: `CoinFlipGame.ImageUploader` console app

---

### Azure SQL Database (Future)

**Schema Design**:
```sql
CREATE SCHEMA CFG;

CREATE TABLE CFG.Coins (
    Id UNIQUEIDENTIFIER PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Path NVARCHAR(500) NOT NULL,
    CoinType INT NOT NULL,
    UnlockCriteria NVARCHAR(MAX),  -- JSON
    Prerequisites NVARCHAR(MAX),   -- JSON
    Effects NVARCHAR(MAX),         -- JSON
    CreatedAt DATETIME2 NOT NULL,
    IsActive BIT NOT NULL DEFAULT 1
);
```

**Migration Strategy**:
1. Deploy empty database with schema
2. Run `CoinDataSeeder` to populate from hardcoded data
3. Update API to read from database
4. Update client to fetch from API with local fallback
5. Phase out hardcoded coin types

---

## Technology Stack

### Frontend (CoinFlipGame.App)

| Technology | Version | Purpose |
|------------|---------|---------|
| **.NET** | 8.0 | Runtime framework |
| **Blazor WebAssembly** | 8.0.* | Client-side SPA framework |
| **C#** | 11.0 | Primary language |
| **Blazored.LocalStorage** | 4.5.0 | Browser storage abstraction |
| **CSS3** | - | Animations, 3D transforms, responsive design |
| **JavaScript** | ES6+ | Interop for audio, particles, haptics |
| **Service Worker** | - | Offline support, caching |

### Backend (CoinFlipGame.Api)

| Technology | Version | Purpose |
|------------|---------|---------|
| **Azure Functions** | v4 (Isolated) | Serverless HTTP API |
| **Entity Framework Core** | 8.* | Database ORM (future) |
| **Azure Storage SDK** | 12.* | Blob storage access |
| **Memory Cache** | 8.* | In-memory caching |

### Supporting Tools

| Tool | Purpose |
|------|---------|
| **CoinFlipGame.ImageUploader** | Bulk upload images to blob storage |
| **SixLabors.ImageSharp** | Image processing for uploads |
| **Visual Studio 2022** | Primary IDE |
| **GitHub Actions** | CI/CD pipeline |

---

### Browser Support

| Feature | Required | Fallback |
|---------|----------|----------|
| **LocalStorage** | ✅ Required | No fallback (show warning) |
| **CSS 3D Transforms** | ✅ Required | Graceful degradation (2D flip) |
| **JavaScript Interop** | ✅ Required | App will not function |
| **Web Audio API** | ⚠️ Enhanced | Silent mode if unavailable |
| **Vibration API** | ⚠️ Enhanced | Disabled if unavailable |
| **Service Worker** | ⚠️ Enhanced | Online-only mode if unavailable |
| **Progressive Web App** | ⚠️ Enhanced | Browser tab if not installable |

---

### Performance Characteristics

#### Load Times
- **Initial Load**: ~2-3 MB (Blazor WASM runtime + app DLL)
- **Cached Load**: ~50-100 KB (HTML + updated resources)
- **Coin Images**: Lazy-loaded on selection

#### Runtime Performance
- **Flip Animation**: 60 FPS (CSS-based, GPU-accelerated)
- **Unlock Check**: O(n) where n = locked coins (~10-50ms for 100 coins)
- **LocalStorage Save**: ~5-10ms (async, fire-and-forget)

#### Memory Usage
- **Baseline**: ~20-30 MB (Blazor runtime)
- **With All Coins Cached**: ~50-70 MB
- **Peak (with animations)**: ~100-150 MB

---

## Security Considerations

### Client-Side Security
- **LocalStorage**: No sensitive data stored (only game progress)
- **Input Validation**: All user inputs are UI-based selections (no free text)
- **XSS Protection**: Blazor's built-in sanitization

### API Security
- **CORS**: Configured for specific origins (coin.joshparsons.ca)
- **Authorization**: Anonymous for GET endpoints
- **Rate Limiting**: Azure Functions default throttling
- **Future**: Admin endpoints will require authentication

### Data Privacy
- **No User Accounts**: No personal information collected
- **No Tracking**: No analytics or telemetry (beyond basic Azure logs)
- **No Cookies**: Only LocalStorage used for progress
- **No Server-Side State**: All progress client-side

---

## Future Architecture Enhancements

### Planned Improvements

1. **Centralized Coin Management**
   - Migrate hardcoded coins to database
   - API endpoints for CRUD operations
   - Admin UI for coin management

2. **Multiplayer Features**
   - User accounts and authentication
   - Leaderboards (streak records, unlock speeds)
   - Social sharing (achievement screenshots)

3. **Advanced Analytics**
   - Unlock rate tracking per coin
   - Difficulty balancing based on player data
   - A/B testing for new unlock mechanics

4. **Enhanced Offline Support**
   - Background sync for future online features
   - Conflict resolution for multi-device usage
   - Cloud save backups (optional opt-in)

5. **Mobile App**
   - Native Xamarin/MAUI wrapper
   - Enhanced haptic feedback
   - Push notifications for limited-time events

---

## Conclusion

The Coin Flip Game architecture demonstrates a pragmatic approach to building a modern web application:

- **Progressive Enhancement**: Core functionality works offline, enhanced features use API
- **Modular Design**: Easy to extend with new coin types, unlock conditions, and effects
- **Client-Centric**: Fast, responsive UX with local-first data storage
- **Cloud-Ready**: Infrastructure in place for future server-side features
- **Performance-Focused**: Caching, lazy-loading, and efficient state management

The architecture balances simplicity (single-player, offline game) with scalability (ready for multiplayer, cloud saves, and dynamic content).

---

**Last Updated**: 2025-01-20  
**Version**: 1.5.12  
**Maintained by**: Josh Parsons ([@jwp528](https://github.com/jwp528))
