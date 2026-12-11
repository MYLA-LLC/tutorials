---
title: dIVa
hide_title: true
displayed_sidebar: dIVaSidebar
---

<span className="center">
![dIVa](/images/dIVa/dIVa.png)

Elevate your aRPG experience with real-time statistics on Gold, Experience, and Speed Leveling!\
Designed for true enthusiasts, dIVa is your ultimate aRPG analytics companion!

Discover the most resource-efficient gameplay strategies across multiple games\
with in-game overlays and [Tier Lists](./dungeons.md).

Maximize your efficiency in every gaming session with dIVa!

</span>

## Games Supported

<div className="full-width-table">

| Game                     | [Speed Leveling](./speed-leveling-tracker.md) | [Meters](./meters.md) / [Log](./meter-log-and-history.md) | Special                                                                   |
| ------------------------ | --------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------- |
| Path of Exile 2          | ✓                                             | Gold, Experience                                          | [Instance Alert](./instance-alert.md) / [Deaths](./deaths.md)             |
| Path of Exile            | ✓                                             | Gold, Experience                                          | [Instance Alert](./instance-alert.md) / [Deaths](./deaths.md)             |
| Diablo IV                | ✓                                             | Gold, Experience                                          | [Dungeons](./dungeons.md) / [Sigils](./sigils.md) / [Deaths](./deaths.md) |
| Diablo II: Resurrected\* | ✓                                             | —                                                         | [Deaths](./deaths.md)                                                     |
| WoW: Forever             | ✓                                             | Gold, Experience                                          | [Deaths](./deaths.md)                                                     |

:::warning[Deprecated]
Overwolf has deprecated the game events for _Diablo II: Resurrected_, so it is supported in [Offline Mode](./offline-mode.md) only.
:::

</div>

## Changelog

### v3.0.5

- **Path of Exile 2 (v1.0.0):**
  - Added new classes for full release!

### v3.0.0

- **WoW: Forever**
  - Now supported! dIVa joins you in Azeroth for the classic grind
  - [Speed Leveling](./speed-leveling-tracker.md) every milestone from 1 to 60
  - [Gold Meter](./meters.md#wow-forever-gold) in gold, silver, and copper, with Balance, Earned, Spent, and Net
  - [Experience Meter](./meters.md) and [Meter Log & History](./meter-log-and-history.md)
  - Manual [Deaths](./deaths.md) with **+** and **−**
  - **Azeroth** [theme](./settings.md) in gold and deep blue
- [Dashboard](./dashboard.md)
  - A secondary column bar holds Speed Leveling, Deaths, meters, Meter Log, and Instance Alert
  - The [In-Game Overlay](./in-game-overlay.md) strip stays a single column
- [Characters](./characters.md)
  - [Hide aliases](./characters.md#hiding-aliases); a live login that matches a hidden alias restores it
  - Sort by name, class, aliases, or level
  - **Not this character?** undo when dIVa picks your favorite or only visible alias ([Syncing Game Characters](./characters.md#syncing-game-characters))
- [Deaths](./deaths.md)
  - Sitting and lifetime death counts for Path of Exile and Path of Exile 2
  - Manual Deaths for WoW: Forever and Diablo II: Resurrected
- [Sigils](./sigils.md)
  - **Filter by Tier** (Show All, Hide Low Tier, S-Tier Only) and **Delete Low Tier**
- [Settings](./settings.md)
  - Subscription, Feature Settings, Key Bindings, and Manage Data move to a second icon column
  - **Feature Settings** gathers Speed Leveling, Deaths, and Sigils settings
  - Choose where Speed Leveling shows [**Best Difference**](./speed-leveling-tracker.md#leveling-settings), your time ahead of or behind your Best Run: in the overlay, on the dashboard, or both

### v2 Changelog

- Path of Exile support, with Gold Meter and Instance Alert
- Path of Exile 2: Instance Alert, and Druid class with Oracle and Shaman ascendancies
- Diablo IV: Warlock class, level cap raised from 60 to 70, and Paragon experience on the Experience Meter
- Diablo IV: Data updated for Season 15 - Hell's Legacy
- Diablo II: Resurrected: Warlock class
- Unified single-window interface with sidebar navigation, and a game selector for switching games while offline
- In-game overlay sidebar with Auto-detect, Enabled, and Disabled, highlighted together with the dashboard sidebar
- Character Resolution replaces Merge Decision, with silent sync and a Which Character Is This? screen
- Quick Load for Last Character
- Speed Leveling: leveling settings, milestone notifications, an ahead-of-best timer, and time split into play-session segments
- Best Run records again when the level cap increases, with a notification for a new personal best
- Meters follow Overwolf game-event status
- Meter Log and History: tags, pinned tags, filters, a date-range filter, character filter, session details, timestamps, and a session counter
- Diablo IV Dungeons: vertical or horizontal layout, sort by act or alphabetically, and Dungeons and Sigils in a separate window
- Settings redesign, Bring dIVa to Front hotkey, and Manage Data for Best Run, meters, characters, preference resets, and full deletion
- Draggable Features window, and faster Layout, Subscription, and Translation services

### v1 Changelog

- Game-specific Themes and dynamic Theme switching
- Path of Exile 2: Class detection system, experience meter, and analytics
- Discord server for user discussion and feedback
- Expanded language support
- Draggable indicator on overlays
- Nightmare Dungeons Tier List and Sigil inventory systems
- Overlay for best Sigil to consume
- Notification viewer with search, categorization, and bulk actions
