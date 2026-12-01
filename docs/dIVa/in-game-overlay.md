---
title: In-Game Overlay
---

<span className="center">

![In-Game Overlay](/images/dIVa/in-game-overlay.png)

</span>

The dropdown is labeled **In-Game Overlay**. It controls this sidebar strip.

| Setting         | Behavior                                                                                             |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| **Auto-detect** | Shows the overlay in-game on a **single monitor**. Hidden on **multiple monitors** (dashboard only). |
| **Enabled**     | Always shows the In-Game Overlay in-game, including on multiple monitors.                            |
| **Disabled**    | Hides the In-Game Overlay; use the dashboard sidebar only.                                           |

> When no game is running, only the dashboard is shown.

### Available Features

What you see depends on the game. See the [games table](./index.md#games-supported).

- Speed Leveling Tracker — every supported game Overwolf can detect
- Experience Meter — Diablo IV, Path of Exile, Path of Exile 2, and WoW: Forever
- Gold Meter — Diablo IV, Path of Exile, Path of Exile 2, and WoW: Forever
- [Deaths](./deaths.md) — every supported game. WoW: Forever and Diablo II: Resurrected count deaths by hand.
- Instance Alert — Path of Exile and Path of Exile 2
- Sigils — Diablo IV

**Load Last Character** sits at the top of the strip while no character is loaded and you have played one before. Click it to load your last character offline. The strip grows by one button while it shows.

<span className="center">

![In-Game Overlay with Load Last Character](/images/dIVa/in-game-overlay-load-last-character.png)

</span>

## Where a Feature Can Sit

**One Place at a Time:** Experience Meter, Gold Meter, and Instance Alert.

- The feature is on the dashboard or on your game screen, not both.
- The **Off** / **On** slider on the overlays card chooses the place. The card is named for the current game, such as **Diablo 4 Overlays**.
- Opening it on one place moves it off the other.

**Both at Once:** Speed Leveling Tracker, Deaths, and Sigils.

- The dashboard view and the in-game widget can be open together.
- The dashboard sidebar opens the dashboard view. This strip opens the in-game widget.
- The overlay toggle inside Speed Leveling or Sigils only opens or closes the in-game widget.
- Deaths uses a slider with three stops: **Off**, **Overlay**, and **Both**.

### Dashboard vs. In-Game Overlay

The Dashboard sidebar and this strip each control their own place. On the Dashboard, meters and Speed Leveling sit in the [right column](./dashboard.md#sidebar-navigation). This strip stays a single column in-game.

#### Highlighting

- **Dashboard sidebar**
  - **Leveling / Sigils:** Active when the dashboard view is open whether it be on the dashboard or in the feature window.
  - **Meters:** Active when the meter is open on the dashboard or overlay (while you are on the Dashboard). The right column uses the same highlighting.
- **In-Game Overlay strip:** Active when that feature's in-game widget is open.

#### Dashboard

| Feature               | Behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Meters**            | Follow the **Off** / **On** slider on the overlays card (for example **Diablo 4 Overlays**).<br />**Off**: dashboard pane (moves off the overlay if needed).<br />**On**: overlay only. If it is already on the overlay, the click closes the overlay and does not open the dashboard pane.<br />While the game is not running and the slider is **On**, the Dashboard button for that meter is disabled. The tooltip says **Game is not running.** _Play_ on an open meter uses the same tooltip. |
| **Leveling / Sigils** | Opens or closes the dashboard view only. Sigils follows **Dungeons & Sigils** under **Open in their own Window**.<br />This does not open or close the in-game widget.                                                                                                                                                                                                                                                                                                                             |

#### In-Game Overlay

| Action             | Behavior                                                                                |
| ------------------ | --------------------------------------------------------------------------------------- |
| Open               | Opens overlay and syncs the matching overlay toggle **on**.                             |
| Close              | Meters' toggle remains unchanged. Leveling and Sigils turns the overlay toggle **off**. |
| Meter on dashboard | Migrates to overlay; preference **on**.                                                 |

#### Overlay Toggles

- The overlays card, such as **Diablo 4 Overlays** (meter sliders)
  - Moving the slider shifts an open meter between the dashboard and the overlay.
- **Speed Leveling Tracker** panel or **Sigils** (Overlay toggle)
  - Opens or closes the in-game widget only; does not open, close, or navigate the dashboard view.
