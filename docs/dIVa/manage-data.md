---
title: Manage Data
---

Open from the **Manage Data** icon in the [Settings](./settings.md#settings-column) column.

The screen has up to three sections. When you are logged into a game, a game-specific section appears at the top; **dIVa Options** and the **Danger Zone** are always available.

<span className="center">

![Manage Data](/images/dIVa/settings/manage-data.png)

</span>

### Manage Game Data

Shown when a game is detected (for example, **Manage Diablo 4 Data**).

#### Best Run

Displays your stored [Best Run](./speed-leveling-tracker.md#best-run-compare) for the current game, including level and total time. If the record includes offline leveling segments, a note is shown.

Icon actions on the right:

- **View:** Opens a summary with GUID, character class and name, and level.
- **Delete:** Clears the Best Run record for this game (disabled when no record exists).

#### Characters

- **Delete:** Removes all characters for the current game, including their meter history, lifetime rates, and death records, plus leveling temp data.

#### Deaths

Shown for every game that has [Deaths](./deaths.md).

- **Delete:** Removes sitting and lifetime Deaths totals for the current game. Does not delete Gold/XP meter sessions.

#### Meters

Each available meter (Experience, Gold) has one **Delete All** button. It deletes that meter's summary, lifetime averages, and session history for the current game.

See also: [Meter Log & History](./meter-log-and-history.md).

#### Settings

- **Reset:** Restores game-specific preferences to defaults (overlay sliders, feature toggles, and related game settings). Character, meter, and inventory data are not removed.

### dIVa Options

Application-wide reset actions that do not delete gameplay data:

- **Theme & Language:** Resets theme, language, and **In-Game Overlay** mode to defaults.
- **Layout:** Resets window layout and navigation to defaults.

### Danger Zone

Destructive actions at the bottom of the screen:

- **Delete \{game\} Data:** Removes all stored data for the current game, including characters, meters, deaths, inventory, Best Run, and game preferences, then **shuts down** the application.
- **Delete All dIVa Data:** Removes **all** dIVa data across every supported game and **shuts down** the application.

### Confirmation

Reset actions show a **Confirm Reset** dialog. Delete actions show a **Confirm Deletion** dialog. Review the message carefully before confirming.
