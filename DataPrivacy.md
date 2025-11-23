# Data Privacy

Your privacy is important. This document explains how Coin Flip Game stores and handles your data.

---

## ?? Privacy Summary

**TL;DR**: All your game data is stored **locally in your browser only**. Nothing is sent to servers, tracked, or shared.

---

## ?? What Data Is Stored?

The following information is saved locally to preserve your gameplay progress:

### 1. Game Statistics
- **Total flips**: Cumulative number of coin flips performed
- **Heads count**: Number of times the coin landed on heads
- **Tails count**: Number of times the coin landed on tails
- **Current streak**: Your active consecutive streak
- **Longest streak**: Highest consecutive streak achieved (any side)
- **Longest heads streak**: Highest consecutive heads streak
- **Longest tails streak**: Highest consecutive tails streak

### 2. Coin Unlock Progress
- **Unlocked coins**: List of coins you've successfully unlocked
- **Coin landing counts**: Number of times each specific coin has been landed on
- **Notification history**: Tracks which unlock notifications you've already seen (prevents duplicates)

### 3. User Preferences
- **Sound settings**: Whether sound effects and haptics are enabled
- **Coin selections**: Your chosen heads and tails coin faces
- **Random mode**: Whether random coin selection is active
- **First-time status**: Whether you've seen the initial tutorial

### 4. Progressive Web App Data
- **Service Worker cache**: Stores game assets for offline play
- **App manifest data**: Installation metadata for PWA

---

## ??? How Is Data Stored?

All data is stored using your browser's **Local Storage** mechanism.

### Storage Keys

| Storage Key | Purpose |
|------------|---------|
| `coinUnlockProgress` | All game statistics and unlock progress |
| `coinSelectionPreferences` | Coin customization preferences |
| `soundEnabled` | Sound/haptic preference |
| `hasSeenGame` | Tutorial completion status |

### Storage Location
- **Web Storage API**: Browser's Local Storage
- **IndexedDB**: (unused currently)
- **Service Worker Cache**: Game assets (images, CSS, JS)

---

## ?? Data Security & Privacy

### Local Storage Only
? **No server communication** - Your data never leaves your device  
? **No tracking** - We do not collect, track, or analyze user behavior  
? **No personal information** - No email, name, or identifying data stored  
? **No cookies** - We don't use tracking cookies  
? **No analytics** - No Google Analytics, no third-party trackers  
? **No ads** - Completely ad-free experience  

### Browser-Specific Storage
Your progress is tied to the specific browser and device:

**Pros**:
- Complete privacy (data stays on your device)
- No account required
- Works offline

**Cons**:
- Progress is **not synchronized** across devices
- Clearing browser data **deletes** your progress
- Incognito mode **won't save** progress

---

## ??? Managing Your Data

### Viewing Stored Data

**Using Browser Developer Tools**:
1. Press `F12` (or `Cmd+Option+I` on Mac)
2. Navigate to **Application** or **Storage** tab
3. Expand **Local Storage**
4. Select the game's domain
5. View all stored key-value pairs

### Exporting Your Progress
Currently, there is no built-in export feature. However, you can:
1. Use browser developer tools (as above)
2. Copy the `coinUnlockProgress` value
3. Save it somewhere safe as a backup

### Resetting Your Progress

**Method 1: In-Game Reset**
1. Open the **About** modal (info icon)
2. Navigate to the **Danger Zone** section
3. Click **Reset Progress**
4. Confirm the action

?? **Warning**: This action is permanent and cannot be undone.

**Method 2: Manual Browser Deletion**
- **Chrome/Edge**: Settings ? Privacy ? Clear browsing data ? Cookies and site data
- **Firefox**: Settings ? Privacy & Security ? Cookies and Site Data ? Clear Data
- **Safari**: Preferences ? Privacy ? Manage Website Data ? Remove All

---

## ?? Updates & Data Migration

### When App Updates
- Your existing progress is **automatically preserved**
- Data structure migrations happen transparently
- New features may add additional storage keys
- Old data is never deleted without migration

### Checking for Updates
1. Open the **About** modal
2. Click **Check for Updates**
3. If available, reload to update
4. Your progress is preserved

### Service Worker Updates
- Service Worker automatically checks for updates
- New versions cached in background
- Refresh page to use latest version
- No data loss during updates

---

## ?? Progressive Web App (PWA)

### Installation Data
When you install the game as a PWA:
- **App icon** stored on your device
- **Manifest data** cached locally
- **Offline assets** cached for offline play
- **All subject to same privacy rules** (local only)

### Permissions
The PWA may request:
- **Storage**: To save your progress
- **None**: No other permissions required

---

## ?? Network Requests

### What Requests Are Made?

**Asset Loading** (first visit only):
- Game images (coin faces)
- CSS stylesheets
- JavaScript files
- Service Worker script

**Optional Requests**:
- **Version check**: Queries version API to check for updates (anonymous)
- **None**: No tracking, analytics, or user data sent

### Service Worker Caching
After first load:
- All assets cached locally
- Game works **completely offline**
- No network required for gameplay

---

## ?? What We DON'T Do

? We do NOT collect personal information  
? We do NOT track your gameplay  
? We do NOT use cookies for tracking  
? We do NOT share data with third parties  
? We do NOT sell your data  
? We do NOT use analytics services  
? We do NOT serve advertisements  
? We do NOT require account creation  

---

## ?? Questions or Concerns?

If you have questions about data storage or privacy:

- **GitHub Issues**: [Report technical questions](https://github.com/jwp528/Coin-Flip-Game/issues)
- **Developer Website**: [joshparsons.ca](https://www.joshparsons.ca)
- **Source Code**: [View on GitHub](https://github.com/jwp528/Coin-Flip-Game)

The entire codebase is open source - feel free to audit it yourself!

---

## ?? Legal Notes

### Data Controller
This is a hobby project with no commercial entity behind it. The developer (Josh Parsons) does not act as a data controller because no user data is collected.

### GDPR Compliance
Since no data is transmitted or stored server-side, GDPR does not apply. All data is under your control in your browser.

### Changes to This Policy
Any changes to this privacy policy will be reflected in updated documentation and in the GitHub repository.

---

## ?? Related Documentation

- [? Back to Documentation Hub](README.md)
- [Architecture](Architecture.md) - Technical details about storage implementation
- [Game Design](GameDesign.md) - What data is tracked and why

---

**Last Updated**: January 2025  
**Version**: 3.0
