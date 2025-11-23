# Architecture Document

Technical overview of the Coin Flip Game codebase, design patterns, and development guide.

---

## ?? Project Structure

```
Coin-Flip-Game/
??? CoinFlipGame.App/              # Blazor WebAssembly Frontend
?   ??? Components/
?   ?   ??? Pages/
?   ?   ?   ??? Home.razor(.cs)   # Main game logic
?   ?   ?   ??? BuildABoi.razor    # Developer coin builder tool
?   ?   ??? CoinDrawer.razor       # Coin selection UI
?   ?   ??? CoinPreviewModal.razor # 3D coin viewer
?   ??? Models/
?   ?   ??? Coins/                 # Coin type definitions
?   ?   ?   ??? CoinType.cs       # Base coin type class
?   ?   ?   ??? ZodiakCoinType.cs
?   ?   ?   ??? AchievementCoinType.cs
?   ?   ?   ??? PowersCoinType.cs
?   ?   ?   ??? ...
?   ?   ??? Unlocks/               # Unlock condition system
?   ?   ?   ??? UnlockCondition.cs
?   ?   ?   ??? UnlockConditionType.cs
?   ?   ??? CoinImage.cs           # Coin image model
?   ?   ??? CoinEffect.cs          # Effect definition
?   ??? Services/
?   ?   ??? CoinService.cs         # Coin management and registry
?   ?   ??? UnlockProgressService.cs # Progress tracking
?   ??? wwwroot/
?   ?   ??? img/coins/             # Coin image assets
?   ?   ??? js/                    # Audio, particles, physics
?   ?   ??? app.css                # Main styles
?   ?   ??? manifest.json          # PWA manifest
?   ?   ??? service-worker.js     # PWA service worker
?   ??? Program.cs                 # App configuration
??? CoinFlipGame.Api/              # Azure Functions Backend (optional)
?   ??? Functions/
?       ??? VersionCheck.cs        # Version API endpoint
??? CoinFlipGame.Lib/              # Shared library
?   ??? Models/
?       ??? DTOs/                  # Data transfer objects
?       ??? Entities/              # Database entities
?       ??? Enums/                 # Shared enumerations
??? docs/                          # Documentation
    ??? README.md                  # Documentation hub
    ??? Architecture.md            # This file
    ??? GameDesign.md
    ??? CoinDictionary.md
    ??? DataPrivacy.md
```

---

## ??? Architecture Overview

### Blazor WebAssembly Application
- **Client-side only**: Runs entirely in the browser (no server required)
- **C# code**: Compiled to WebAssembly
- **Component-based**: Razor components with code-behind
- **State management**: Local storage for persistence

### Progressive Web App (PWA)
- **Service Worker**: Caches assets for offline use
- **Installable**: Add to home screen on mobile/desktop
- **App Manifest**: Defines app metadata and icons
- **Auto-updates**: Checks for new versions

---

## ?? Core Services

### CoinService
**Responsibility**: Manage coin types, load coin images, and provide coin metadata.

**Key Methods**:
- `GetAllCoinTypes()` - Returns all registered coin types
- `GetAvailableCoinsAsync(CoinType)` - Loads coins for a specific type
- `GetAllAvailableCoinsAsync()` - Loads all coins across all types
- `RegisterCoinType(CoinType)` - Adds a new coin collection

**Caching**: Caches coin lists in memory to avoid repeated file scans.

**Usage Example**:
```csharp
var allCoins = await CoinService.GetAllAvailableCoinsAsync();
foreach (var (coinType, coins) in allCoins)
{
    // Process coins by type
}
```

---

### UnlockProgressService
**Responsibility**: Track player statistics and check unlock conditions.

**Key Properties**:
- `TotalFlips` - Total number of flips
- `HeadsFlips` - Number of heads results
- `TailsFlips` - Number of tails results
- `CurrentStreak` - Current flip streak
- `MaxStreak` - Highest streak achieved
- `UnlockedCoins` - Set of unlocked coin paths

**Key Methods**:
- `InitializeAsync()` - Load progress from storage
- `SaveProgressAsync()` - Persist progress to storage
- `RecordFlip(bool isHeads)` - Record flip result and update stats
- `CheckUnlockAsync(CoinImage)` - Check if coin can be unlocked
- `UnlockCoin(string path)` - Mark coin as unlocked

**Unlock Logic**: Evaluates prerequisites first, then main unlock condition.

---

## ?? Game Flow

### 1. Initialization
```
OnAfterRenderAsync (firstRender)
    ?
UnlockProgressService.InitializeAsync()
    ?
Load coins from CoinService
    ?
Restore user's coin selections
    ?
Setup auto-click timer (if applicable)
```

### 2. Flip Cycle
```
User clicks/drags coin
    ?
HandleClick() or HandleDragStart()
    ?
Play flip animation (CSS 3D transform)
    ?
ApplyCoinEffectBias() (check Weighted/Shaved effects)
    ?
DetermineFlipResult() (random + bias)
    ?
Play particles, audio, haptics
    ?
UnlockProgressService.RecordFlip()
    ?
Check for new unlocks (all coins)
    ?
Update UI (streaks, stats, unlocked badges)
    ?
SaveProgressAsync()
```

### 3. Super Flip Charge
```
User holds coin (mousedown/touchstart)
    ?
Start polling timer (200ms intervals)
    ?
Check holdStartTime >= 750ms
    ?
Trigger charge animation (CSS class)
    ?
On release: Execute flip with 3x multiplier
    ?
Reset charge state
```

---

## ?? Coin Type System

### Base Class: `CoinType`
All coin collections inherit from `CoinType`.

**Required Overrides**:
- `Name` - Display name
- `BasePath` - Image folder path
- `Category` - Grouping category
- `GetCoinFiles()` - List of coin file names
- `GetUnlockConditions()` - Map of file names to unlock conditions

**Optional**:
- `GetCoinEffects()` - Map of file names to effects (for special coins)

**Example**:
```csharp
public class ZodiakCoinType : CoinType
{
    public override string Name { get; set; } = "Zodiak";
    public override string BasePath { get; set; } = "/img/coins/AI/Zodiak";
    public override string Category { get; set; } = "AI";
    
    public override List<string> GetCoinFiles() => new()
    {
        "Gemini.png",
        "Ram.png",
        "Tauros.png",
        // ... more coins
    };
    
    public override Dictionary<string, UnlockCondition> GetUnlockConditions() => new()
    {
        { 
            "Gemini.png", new UnlockCondition 
            { 
                Type = UnlockConditionType.TotalFlips, 
                RequiredCount = 10,
                Description = "Complete 10 total flips",
                Rarity = UnlockRarity.Common
            } 
        },
        // ... more unlock conditions
    };
}
```

---

## ?? Unlock System

### UnlockCondition Types

1. **TotalFlips** - Complete X total flips
2. **HeadsFlips** - Land heads X times
3. **TailsFlips** - Land tails X times
4. **Streak** - Achieve X-flip streak (heads/tails/any)
5. **LandOnCoin** - Land on specific coin X times
6. **RandomChance** - X% chance per flip (with optional required active coin)
7. **LandOnMultipleCoins** - Land on X different coins Y times each
8. **LandOnCoinsWithCharacteristics** - Land on coins matching specific criteria

### Prerequisites
- Conditions that must be met **before** the main unlock condition is evaluated
- Example: Must have 25 tails flips before Rabbit can randomly unlock

### Double-Chance Mechanic
- When **both heads AND tails** are set to the required coin
- Applies **2x multiplier** to unlock rates
- Only works for conditions with `RequiresActiveCoin = true`
- Stacks with Super Flip for **6x total multiplier**

---

## ? Coin Effects

### Effect Types

1. **AutoClick** - Automatically flips coin every X milliseconds
2. **Weighted** - Increases chance of landing **DOWN** (away from this side)
3. **Shaved** - Increases chance of landing **UP** (towards this side)
4. **Combo** - Multiplies other effects when both sides have effects
5. **Luck** - Increases random unlock chances

### Effect Application

**Weighted/Shaved**:
```csharp
private bool ApplyCoinEffectBias(bool baseResult, CoinImage? heads, CoinImage? tails)
{
    double headsProbability = 0.5;
    
    // Weighted: makes side heavier (lands DOWN)
    if (heads?.Effect?.Type == CoinEffectType.Weighted && baseResult == true)
        headsProbability -= heads.Effect.BiasStrength; // Heads up = tails down
        
    // Shaved: makes side lighter (lands UP)
    if (heads?.Effect?.Type == CoinEffectType.Shaved && baseResult == true)
        headsProbability += heads.Effect.BiasStrength; // Heads up
    
    // Clamp to prevent guaranteed outcomes
    headsProbability = Math.Clamp(headsProbability, 0.1, 0.9);
    
    return Random.Shared.NextDouble() < headsProbability;
}
```

---

## ?? State Management

### Component State
- **Home.razor.cs**: Local fields for UI state
- **Lifecycle**: `OnAfterRenderAsync` for initialization
- **StateHasChanged()**: Trigger manual re-renders

### Persistent State
- **Blazored.LocalStorage**: Browser LocalStorage wrapper
- **Async operations**: All storage operations are async
- **Storage Keys**:
  - `coinUnlockProgress` - Game stats and unlocked coins
  - `coinSelectionPreferences` - Current coin selections
  - `soundEnabled` - Audio preference
  - `hasSeenGame` - Tutorial/intro status

---

## ?? Performance Optimizations

### Caching
- **CoinService**: Caches coin lists in memory (avoids repeated scans)
- **UnlockProgressService**: In-memory state for fast lookups
- **Service Worker**: Caches assets for offline use

### Rendering
- **CSS animations**: Hardware-accelerated 3D transforms
- **will-change**: Hints browser for upcoming animations
- **State batching**: Minimizes re-renders

### Super Flip Charging
- **Reduced polling**: 200ms intervals (was 50ms) = 75% fewer state updates
- **Cancellation tokens**: Properly disposed on interaction end

---

## ??? Adding New Features

### Adding a New Coin Collection

**Step 1**: Create coin type class
```csharp
public class NatureCoinType : CoinType
{
    public override string Name { get; set; } = "Nature";
    public override string BasePath { get; set; } = "/img/coins/AI/Nature";
    public override string Category { get; set; } = "AI";
    
    public override List<string> GetCoinFiles() => new()
    {
        "Tree.png",
        "Mountain.png",
        "Ocean.png"
    };
    
    public override Dictionary<string, UnlockCondition> GetUnlockConditions() => new()
    {
        { 
            "Tree.png", new UnlockCondition 
            {
                Type = UnlockConditionType.TotalFlips,
                RequiredCount = 50,
                Description = "Complete 50 total flips",
                Rarity = UnlockRarity.Common
            }
        }
        // Add more unlock conditions...
    };
}
```

**Step 2**: Register in `CoinService.cs`
```csharp
_coinTypes = new List<CoinType>
{
    // ...existing types
    new NatureCoinType()
};
```

**Step 3**: Add coin images
- Place PNG files in `/wwwroot/img/coins/AI/Nature/`

---

### Adding a New Effect Type

**Step 1**: Define in `CoinEffect.cs`
```csharp
public enum CoinEffectType
{
    None = 0,
    AutoClick = 1,
    Weighted = 2,
    Shaved = 3,
    Combo = 4,
    Luck = 5,
    YourNewEffect = 6  // Add here
}
```

**Step 2**: Implement logic in `Home.razor.cs`
```csharp
private bool ApplyCoinEffectBias(...)
{
    // Add case for new effect
    if (effect?.Type == CoinEffectType.YourNewEffect)
    {
        // Your effect logic here
    }
}
```

**Step 3**: Add UI indicator in `CoinDrawer.razor`
```csharp
private string GetEffectIcon(CoinEffectType effectType)
{
    return effectType switch
    {
        CoinEffectType.YourNewEffect => "??",
        // ...existing
    };
}
```

---

## ?? Testing

### Manual Testing Checklist
- [ ] All unlock conditions trigger correctly
- [ ] Double-chance multiplier applies
- [ ] Super Flip multiplier applies (3x)
- [ ] Effects apply bias correctly
- [ ] Auto-click starts/stops properly
- [ ] Progress persists across page refresh
- [ ] Animations are smooth (60 FPS)
- [ ] No console errors

### Build Verification
```bash
# Restore dependencies
dotnet restore

# Build project
dotnet build

# Run locally
dotnet run --project CoinFlipGame.App

# Open browser to https://localhost:5001
```

---

## ?? Build & Deployment

### Development Build
```bash
cd CoinFlipGame.App
dotnet watch run
```

### Production Build
```bash
dotnet publish -c Release -o ./publish
```

### Deployment Targets

**Azure Static Web Apps**:
- Automatic deploy from GitHub
- CI/CD via GitHub Actions
- Config: `staticwebapp.config.json`

**PWA Installation**:
- Users can install directly from browser
- Works offline after first load
- Auto-updates on new deployment

---

## ?? Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly (see checklist above)
5. Commit changes (`git commit -m 'Add amazing feature'`)
6. Push to branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

**Code Style**:
- Follow existing patterns
- Use meaningful variable names
- Add comments for complex logic
- Keep methods focused and small

---

## ?? Resources

- [Blazor Documentation](https://learn.microsoft.com/aspnet/core/blazor)
- [Azure Static Web Apps](https://learn.microsoft.com/azure/static-web-apps)
- [CSS 3D Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
- [Progressive Web Apps](https://web.dev/progressive-web-apps/)

---

## ?? Related Documentation

- [? Back to Documentation Hub](README.md)
- [Game Design Document](GameDesign.md)
- [Coin Dictionary](CoinDictionary.md)

---

**Last Updated**: January 2025  
**Version**: 3.0
