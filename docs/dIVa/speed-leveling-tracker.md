---
title: Speed Leveling Tracker
---

<span className="center">

![Speed Leveling Tracker](/images/dIVa/slt.png)

</span>

### Functionality

- **Milestones:** Displays milestones along your leveling journey.
  - **Total Time:** The time taken within the milestone; accumulative of all the levels.
  - **Level Breakdown:** Shows the elapsed time for each level within the milestone.
- **Elapsed Time:** Displays the elapsed time for each level individually.
- **Progress Tracking:** Tracks the time taken to reach each milestone and displays it in an expandable list.
- **Control Button:** Includes a play/pause button to start or stop the timer.

### Best Run Compare

- **Time Comparison:** The Best Run feature allows users to compare their current time with their best (fastest) run for that milestone and levels.
- **Color-coded Feedback:** The elapsed time is color-coded to provide immediate feedback. Green indicates you are faster than your best run, while red indicates you are slower.
- **Live Runs:** Best Run records live-tracked runs, which carry the full leveling detail.
- **Level Cap Changes:** When the supported level cap increases (for example, after a game patch), completing a run to the new cap counts as a new Best Run even if your total time is not faster than a previous run at a lower cap.

### Manage Best Run

From **Settings → Manage Data**, you can manage your stored Best Run for the active game:

- **View** the record details (GUID, character, level).
- **Delete** the stored record without removing other game data.

See [Manage Data](./manage-data.md) for the full data-management screen.

<span className="center">

![Best Run Compare](/images/dIVa/best-run.png)

</span>

## Leveling Overlay

The Leveling Overlay provides a clear visual interface in-game to track your leveling progress in real-time. You can open or close it from the [In-Game Overlay](./in-game-overlay.md) strip or from the [Dashboard](./dashboard.md#sidebar-navigation) right column (the second bar next to Dashboard). It includes essential information and controls for managing your leveling milestones efficiently.

- **Milestone Display:** Indicates the current milestone in your leveling journey. The milestone number updates automatically as you progress.
- **Total Elapsed Time:** The overlay shows the total time elapsed since the start of the leveling progress.
- **Control Buttons:** The Play/Pause button allows you to start or stop the timer manually. When the timer is running, the button will show as a pause icon, and it switches to a play icon when paused.
- **Close Button:** A red X button is provided to close the overlay at any time, allowing users to hide it if they don't need the overlay displayed constantly.
- **Next Button:** A yellow forward button is provided when leveling offline to indicate when the milestone is complete, and next milestone begins.

<span className="center">

![Leveling Overlay](/images/dIVa/leveling-overlay.png)

</span>

- **Load Last Character:** While no character is loaded, the overlay offers to load your last character offline.

### Level Caps

Leveling ends at the game's level cap: Diablo IV 70 (then Paragon up to 300), Path of Exile and Path of Exile 2 100, WoW: Forever 60, and Diablo II: Resurrected 100.

<a id="leveling-settings"></a>

## Leveling Settings

Open them from the gear on the Speed Leveling Tracker, or from **Settings → Feature Settings → Speed Leveling Tracker**.

<span className="center">

![Leveling Settings](/images/dIVa/leveling-settings.png)

</span>

- **Name and Save Button:** Set a custom name for the tracker, then click **Save**.
- **Overlay Text Sizes:** Three dropdowns, **Milestone**, **Total Time**, and **Difference**, each from Smallest to Largest. Defaults: Larger, Normal, and Smallest.
- **Automation:**
  - **Auto Start:** Starts the tracker automatically when a character logs in. On by default.
  - **Auto Stop:** Stops the tracker automatically when the character logs out or the game closes. On by default.
- **Best Difference:** Shows how far ahead of or behind your Best Run you are.
  - **Show in Overlay:** On the in-game overlay. On by default.
  - **Show in Dashboard:** On the dashboard tracker. On by default.
