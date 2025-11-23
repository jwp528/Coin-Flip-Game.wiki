# Game Design Document

Complete guide to Coin Flip Game mechanics, gameplay, and strategy.

---

## ?? Game Purpose

Coin Flip Game is an **addictive coin-flipping experience** that combines:
- **Simple, satisfying gameplay** (flip a coin)
- **Progressive unlock system** (100+ unique coins to discover)
- **Strategic depth** (coin effects, combos, and optimization)
- **Beautiful design** (3D animations, particles, and polished UI)

**Goal**: Collect all coins by completing achievements and mastering the unlock mechanics.

---

## ??? How to Play

### Basic Flip

**Click or Tap** the coin to flip it:
- Coin rotates with 3D animation
- Lands on **heads** or **tails** (50/50 chance by default)
- Updates your flip counters
- Checks for new unlocks

**Drag Flip** (alternative):
- Click and drag the coin up or down
- Release to flip
- Direction doesn't affect outcome

---

### Super Flip

**Hold the coin for 750ms** to charge a Super Flip:

**How to Activate**:
1. **Click and hold** (or **touch and hold**) the coin
2. Watch the coin **glow and charge** up
3. **Release** to execute the Super Flip

**Super Flip Benefits**:
- ? **3x unlock multiplier** for random-chance coins
- ? Enhanced particle effects and animation
- ?? Stacks with Double-Chance for **6x total multiplier**

**Example**:
- Dragon_Rare: 0.5% base chance
- With Super Flip: **1.5% chance** (3x)
- With Super Flip + Double-Chance: **3.0% chance** (6x)

---

### Customizing Coin Faces

**Step 1: Open Coin Drawer**
- Click/tap the **Heads counter** (top left) to customize heads
- Click/tap the **Tails counter** (top right) to customize tails

**Step 2: Select a Coin**
- Browse unlocked coins by category
- Click any unlocked coin to select it
- Green checkmark shows your selection

**Step 3: Random Option**
- Select "Random" to get a surprise coin every flip
- Random selection is weighted by rarity (common coins more frequent)

**Auto-Save**: Your selections are automatically saved!

---

## ?? UI Overview

### Top Counters
- **Heads Counter** (top left): Shows heads flips and current heads coin
- **Tails Counter** (top right): Shows tails flips and current tails coin
- **Streak Counter** (center, appears at 3+): Shows current streak with fire animation

### Bottom Controls
- **Sound Toggle**: Enable/disable audio and haptics
- **GitHub Link**: View source code
- **About Button**: Info, settings, clear cache, reset progress

### Coin Drawer
- **Slides up from bottom** when you click a counter
- Shows all coins organized by category
- **Locked coins**: Gray silhouette with "?" icon
- **Unlocked coins**: Full color with count badge
- **Effect badges**: Special icons for coins with abilities

---

## ?? Unlock System

### Unlock Condition Types

#### 1. **Total Flips**
Complete X total flips to unlock.

**Examples**:
- Gemini: 10 flips
- 100 Flips Achievement: 100 flips
- Dog: 100 flips

---

#### 2. **Heads/Tails Flips**
Land heads or tails X times.

**Examples**:
- Ram: 10 heads
- Tauros: 10 tails
- Rooster: 25 tails

---

#### 3. **Streak**
Achieve a consecutive streak of X flips on the same side.

**Examples**:
- 3 Head Streak: 3 consecutive heads
- 10 Head Streak: 10 consecutive heads
- Pig: 5-flip streak (any side)

**Streak Types**:
- **Heads Only**: Must be all heads
- **Tails Only**: Must be all tails
- **Any**: Can be either (doesn't break on opposite)

---

#### 4. **Land on Coin**
Land on a specific coin X times.

**Examples**:
- Dragon: Land on each Zodiac coin 10 times
- Completionist: Land on every unlockable coin at least once

**How It Works**:
- The specified coin must be **active** (on heads or tails)
- When you flip and land on that side, it counts
- Progress tracked separately for each required coin

---

#### 5. **Random Chance**
X% chance to unlock on any flip.

**Examples**:
- Winter: 6% chance
- Lisa: 0.5% chance
- River: 2% chance

**Tips**:
- Use **Super Flip** for 3x chance
- Stack with Double-Chance for 6x chance
- Probability applies to **every flip**

---

#### 6. **Random Chance with Required Coin**
X% chance when a specific coin is active.

**Examples**:
- Dragon_Rare: 0.5% chance when Dragon is active
- Zen: 0.5% chance when Panda is active

**Pro Strategy**:
- Set **both heads AND tails** to required coin for **2x multiplier**
- Use **Super Flip** for **3x multiplier**
- **Combined**: 0.5% × 2 × 3 = **3.0% per flip**!

---

#### 7. **Land on Multiple Coins**
Land on X different coins Y times each.

**Example**:
- Dragon: Land on all 12 Zodiac coins 10 times each

**How It Works**:
- Each coin in the list must be landed on the required times
- Progress tracked separately per coin
- Can take multiple sessions

---

#### 8. **Land on Coins with Characteristics**
Land on X consecutive coins that match specific criteria.

**Filter Types**:
- **Specific Coins**: Land on coins from a predefined list
- **By Unlock Type**: Coins with specific unlock conditions (e.g., all Streak coins)
- **By Effect Type**: Coins with specific effects (e.g., all Weighted coins)
- **Has Any Effect**: Any coin with an effect
- **Has Unlock Condition**: Any non-default coin
- **Prerequisite Count**: Coins with X prerequisites

**Example**:
- Land on 5 consecutive coins that have the Weighted effect

---

### Rarity Tiers

| Rarity | Color | Unlock Difficulty | Examples |
|--------|-------|-------------------|----------|
| **Common** | White/Blue | Easy milestones | Gemini (10 flips), Ram, Tauros |
| **Uncommon** | Light Blue | Moderate challenges | Rooster (25 tails), Winter (6%) |
| **Rare** | Purple | Tough requirements | Dragon (land on 12 coins), Panda |
| **Legendary** | Orange/Red | Ultimate achievements | Dragon_Rare (0.5%), Completionist |

---

### Double-Chance Mechanic

**What It Is**: 
Setting **both heads AND tails** to the **same required coin** doubles unlock rates.

**Requirements**:
- Coin must have `RequiresActiveCoin = true`
- Both faces set to the required coin simultaneously

**Examples**:
- Dragon_Rare: 0.5% ? **1.0%** with double-chance
- Zen: 0.5% ? **1.0%** with double-chance

**Stacking with Super Flip**:
- Base: 0.5%
- Double-Chance: 1.0% (2x)
- Super Flip: 1.5% (3x)
- **Both**: 3.0% (6x total)

---

### Prerequisites

Some coins require you to meet conditions **before** the main unlock becomes active.

**Example**: Rabbit
- **Prerequisite**: Land tails 25 times
- **Main Condition**: 7% random chance
- **Result**: 7% chance only starts after 25 tails completed

**Why It Matters**:
- Unlocks gated behind progression
- Creates sense of achievement
- Forces strategic play

---

## ? Coin Effects System

### Effect Types

#### 1. **Auto-Click**
Automatically flips the coin at regular intervals.

**How It Works**:
- Coin flips every 1 second (1000ms)
- Pauses during manual interaction
- Resumes after interaction ends
- Requires browser tab to be active (or install as PWA)

**Best For**:
- Passive farming (leave running)
- Milestone unlocks (100, 500, 1000 flips)
- Random-chance farming

**Coins with Auto-Click**:
- Digital Ox (unlock at 100 flips)

---

#### 2. **Weighted**
Increases chance of landing **DOWN** (away from this side).

**How It Works**:
- Adds **10% bias** against this side landing up
- Example: Heads with Weighted ? 40% chance of heads
- Makes the coin "heavier" on this side

**Best For**:
- Farming opposite side (tails flips for heads Weighted)
- Streak challenges on opposite side
- Strategic bias manipulation

**Coins with Weighted**:
- Weighted Coin (unlock: 10-heads streak)

---

#### 3. **Shaved**
Increases chance of landing **UP** (towards this side).

**How It Works**:
- Adds **10% bias** towards this side landing up
- Example: Heads with Shaved ? 60% chance of heads
- Makes the coin "lighter" on this side

**Best For**:
- Farming this side (heads flips with heads Shaved)
- Streak challenges on this side
- Opposite of Weighted strategy

**Coins with Shaved**:
- Shaved Coin (unlock: 10-tails streak)

---

#### 4. **Combo**
Boosts other effects when both sides have effects.

**How It Works**:
- When both heads and tails have effects, Combo multiplies them
- Additive or multiplicative based on config
- Creates powerful synergies

**Best For**:
- Advanced strategies
- Combining Weighted + Shaved
- Maximizing effect power

---

#### 5. **Luck**
Increases random unlock chances by X%.

**How It Works**:
- Modifies unlock probabilities for random-chance coins
- Additive or multiplicative boost
- Applies to all random unlocks while active

**Best For**:
- Farming rare coins
- Boosting low-probability unlocks
- Late-game optimization

---

### Effect Strategies

**Strategy 1: Passive Farm**
- Set Auto-Click coin on any face
- Leave browser open
- Accumulate flips passively
- Best for milestone achievements

**Strategy 2: Heads Farm**
- Heads: Shaved effect (+10% heads)
- Tails: Any non-effect coin
- Result: 60% heads, 40% tails
- Best for heads-only unlocks

**Strategy 3: Tails Farm**
- Heads: Weighted effect (-10% heads)
- Tails: Any non-effect coin
- Result: 40% heads, 60% tails
- Best for tails-only unlocks

**Strategy 4: Balanced Bias**
- Heads: Shaved (+10% heads)
- Tails: Weighted (-10% heads ? +10% tails)
- Result: 50/50 (cancels out)
- But both effects active for combos!

---

## ?? Game Statistics

- **Total Coins**: 100+ unique designs
- **Collections**: 7 themed types
  - JP Logo (default)
  - Zodiac (12 coins)
  - Achievements (milestones)
  - Random (seasonal themes)
  - Leather (materials)
  - Powers (effect coins)
  - Combo (advanced effects)
- **Unlock Types**: 8 different mechanics
- **Rarity Tiers**: 4 levels
- **Effects**: 5 unique abilities

---

## ?? Pro Tips

### Maximizing Unlock Efficiency

**Tip 1: Always Super Flip for Random Coins**
- 3x multiplier is huge for low percentages
- Example: 0.5% ? 1.5% (200 flips avg ? 67 flips avg)

**Tip 2: Use Double-Chance**
- Set both faces to required coin
- 2x multiplier stacks with Super Flip
- Example: 0.5% ? 3.0% (200 flips ? 33 flips)

**Tip 3: Farm Prerequisites First**
- Unlock prerequisites before attempting main condition
- Focus on one unlock at a time
- Check unlock info (long-press coin) for requirements

**Tip 4: Use Effect Coins Strategically**
- Auto-Click for milestones
- Weighted/Shaved for streaks
- Luck for rare random unlocks

**Tip 5: Check Your Progress**
- Long-press locked coins for progress bars
- Plan which unlocks to tackle next
- Prioritize based on difficulty

---

## ?? Related Documentation

- [? Back to Documentation Hub](README.md)
- [Coin Dictionary](CoinDictionary.md) - Full coin reference
- [Architecture](Architecture.md) - Technical details
- [Data Privacy](DataPrivacy.md) - How data is stored

---

**Last Updated**: January 2025  
**Version**: 3.0
