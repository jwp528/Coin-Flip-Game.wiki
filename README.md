# Coin Flip Game - Documentation

Welcome to the Coin Flip Game documentation! This guide will help you understand how to play, unlock coins, and master the game mechanics.

## ?? Quick Links

### For Players
- **[Game Design Document](GameDesign.md)** - Learn how to play, unlock system, and coin effects
- **[Coin Dictionary](CoinDictionary.md)** - Complete reference for all coins in the game
- **[Data Privacy](DataPrivacy.md)** - How your progress is saved and privacy guarantees

### For Developers
- **[Architecture Document](Architecture.md)** - Technical overview, project structure, and design patterns

### Project Information
- **[Change Log](ChangeLog.md)** - Version history and updates
- **[Roadmap](Roadmap.md)** - Future features and plans

---

## ?? Quick Start

**[Play Now @: coin.joshparsons.ca](https://coin.joshparsons.ca)**

### First Time Playing?

1. **Click or drag the coin** to flip it
2. **Hold for 750ms** for a Super Flip (3x unlock chances!)
3. **Tap the counters** at the top to customize coin faces
4. **Unlock new coins** through achievements and random drops

---

## ? Key Features

### ?? 100+ Unlockable Coins
Multiple themed collections with unique unlock requirements

### ? Double-Chance System
Set **both heads AND tails** to the required coin for **2x unlock rate**:
- Stacks with Super Flip for **6x total multiplier**!

### ?? Super Flip Mechanic
Hold coin for **750ms** to charge a Super Flip:
- **3x unlock chance** for random-chance coins
- Enhanced animation and particle effects

### ?? Coin Effects System
Special abilities that change gameplay:
- **Auto-Click**: Passive flipping (1 flip/second)
- **Weighted**: Bias coin to land DOWN on this side
- **Shaved**: Bias coin to land UP on this side
- **Combo**: Boost effects on opposite side

---

## ?? Game Statistics

- **Total Coins**: 100+ unique designs
- **Coin Categories**: 7+ themed collections (Zodiac, Achievements, Powers, etc.)
- **Unlock Conditions**: 8 different types
- **Rarity Tiers**: 4 levels (Common ? Legendary)
- **Achievement Milestones**: 20+ challenges
- **Effect Types**: 5 unique abilities

---

## ??? Tech Stack

Built with:
- **.NET 8** Blazor WebAssembly
- **C# 12** for game logic
- **CSS3** for 3D animations
- **JavaScript** for particles, audio, and haptics
- **Blazored.LocalStorage** for progress persistence
- **Progressive Web App** (install to home screen)

---

## ?? Documentation Overview

### Game Design Document
Complete guide covering:
- Game purpose and concept
- How to play (basic flips, super flips, coin customization)
- Unlock system (condition types, rarity tiers, double-chance mechanic)
- Coin effects system (abilities, combos, strategies)

### Coin Dictionary
Reference for all coins including:
- Coin name, image, and category
- Rarity and unlock requirements
- Special effects (if any)
- Organized by collection type

### Architecture Document
Technical details for developers:
- Project structure and organization
- Service architecture and responsibilities
- Component design patterns
- How to add new coins and features
- Build and deployment

### Data Privacy
Transparency about data:
- What data is stored (all local, no server tracking)
- How browser storage works
- How to reset progress
- Privacy guarantees

---

## ?? Need Help?

- **Bug Reports**: [GitHub Issues](https://github.com/jwp528/Coin-Flip-Game/issues)
- **Developer Website**: [joshparsons.ca](https://www.joshparsons.ca)
- **Contributing**: See the Architecture document for development setup

---

## ?? License

MIT License - See [LICENSE](../LICENSE) file for details.

**Developed by [Josh Parsons](https://www.joshparsons.ca)**

---

**Documentation Version**: 3.0  
**Last Updated**: January 2025  
**Game Version**: 1.3+
