---
title: Characters
---

The **Characters** page manages your saved characters and their aliases for the selected game. Open it from the **Characters** button at the top of the left column. The button shows the active character's class icon. You can also create characters here when no game is running.

An **alias** is one saved entry under a character, with its own level and leveling data. A character can have several aliases, for example one per season.

<span className="center">

![Characters](/images/dIVa/characters/characters-list.png)

</span>

### Functionality

- **Active Character:** The alias dIVa is currently tracking. An offline icon means you loaded the alias yourself and live game events have not synced it yet. **No Character Active** shows when nothing is loaded.
- **Add Character:** The user-plus button next to Active Character. It shows only when no character is active or the active one is offline.
- **Class Icon:** Shows the character's class. In Diablo IV, a ♂ or ♀ badge on the icon shows the character's sex. A person icon shows when a character has several aliases with different classes and no favorite.
- **Character Name:** The character's name.
- **Favorite:** The alias dIVa picks when a live login fits more than one. With one alias, the row says **Single Alias**. With several and no favorite, it says **Select Favorite**.
- **Use Offline:** Loads an alias without the game. It shows only while no character is active or while you are offline.
- **Delete Character:** Deletes the character, every alias (hidden ones included), and their saved data. It is disabled while one of its aliases is loaded.
- **Alias:** Your label for the entry. It can differ from the in-game name and tells several aliases of one character apart.
- **Last Known Level:** The alias' last known level.
- **Actions:** On the visible list:
  - **Edit Alias**, **Hide** and **Use Offline**.
  - **Set Favorite** and **Delete Alias**, when the character has more than one alias.
  - On the hidden list, only **Show** and **Delete Alias**.

### Sorting

**Sort** appears once two or more characters are listed. Choose **Default**, **Name**, **Class**, **Aliases**, or **Level**. Choosing the same option again flips between ascending and descending. dIVa remembers your choice.

<a id="hiding-aliases"></a>

## Hiding Aliases

**Hide** takes an alias off the visible list without deleting it. The alias, its level, and its leveling data stay on this PC. **Show** puts it back on the visible list. **Load Last Character** can still open a hidden alias.

The **Show Hidden** button sits to the right of **Sort**, with an open eye icon. It appears once you hide at least one alias. While the hidden list is open, the tip reads **Hide Hidden** and the icon becomes an eye with a slash. Both lists use the same sort, counting only the aliases on the list you are viewing.

A character whose aliases are all hidden leaves the visible list and shows only on the hidden list. Showing one of its aliases brings the character back.

### Visible List

- Each alias has **Hide**, shown as an eye with a slash.
- You cannot hide the alias that is currently loaded, including one you loaded offline.
- **Delete Character** deletes that character and every alias, hidden or not.

### Hidden List

- Each hidden alias can only be **Shown**, with an open eye, or deleted with **Delete Alias**, even when it is the character's only alias.
- You cannot edit, favorite, or load an alias offline from this list.
- **Delete Hidden Aliases** on the character deletes all of its hidden aliases and their saved data. Aliases on the visible list are kept. If none remain, the character is removed.

A hidden name cannot be used for a new alias. A live login still matches a hidden alias. When it does, dIVa un-hides it and puts it back on the visible list.

## Adding a New Character

### Diablo IV

<span className="center">

![Add D4 Character](/images/dIVa/characters/add-character-d4.png)

</span>

### Path of Exile 2

<span className="center">

![Add PoE2 Character](/images/dIVa/characters/add-character-poe2.png)

</span>

To create a new character:

- Click the **Add Character** button (the user-plus icon next to **Active Character**).
- In the **Add New Character** view:
  - **Class:** Select the character class (for example Rogue, Barbarian, or Witch).
    - **Sex (Diablo IV only):** Select the character's sex.
    - **Ascendancy (Path of Exile 2 only):** Choose your character's ascendancy class.
  - **Character Name:** Enter the character's name.
  - **Level:** Enter the character's level.
  - **Alias:** Optional. It defaults to the character name. If that name is already used as an alias, enter a different one.
- Click **Save** to add the character and load it offline, or **Cancel** to leave without saving.

<a id="wow-forever"></a>

## WoW: Forever Characters

- **Names:** Characters match by name only, not realm. The same name on two realms is one character. Aliases at different levels still stay separate through [Syncing Game Characters](#syncing-game-characters).
- **Gold:** When several aliases fit the same login, the one whose saved gold matches the game exactly is picked without asking.
- **Adding offline:** **Add Character** asks for a **First Name** and a **Surname** (each 2–12 letters, starting with a capital, with no letter three times in a row), a class (Warrior, Paladin, Hunter, Rogue, Priest, Shaman, Mage, Warlock, or Druid), and a level from 1 to 60.

<a id="syncing-game-characters"></a>

## Syncing Game Characters

When you log into a game, dIVa matches the live character to your saved aliases. Most of the time this happens in the background. When dIVa cannot decide which alias to use, it opens the **Characters** page and shows **Which Character Is This?**

<span className="center">

![Character Resolution](/images/dIVa/characters/character-resolution.png)

</span>

:::info[Level Ranges and Milestones]
dIVa groups levels into ranges of 10: levels 1–9, 10–19, 20–29, and so on.

An alias can be synced only if its level is in the same range as your in-game level **and** at or below it. Aliases stored above your current level are never synced, since that would lower the saved level. Hidden aliases count the same as visible ones.

The alias must also match the live character's class. In Diablo IV, its name and sex must match too.
:::

### When dIVa Syncs Automatically

dIVa syncs without asking in these cases:

- **First time in dIVa:** No aliases exist for this character. dIVa creates one named after your in-game character.
- **One alias fits:** Exactly one alias fits your level range and it was played in the last 30 days.
- **Offline alias:** You loaded an alias offline and it fits the login. dIVa syncs into it, however long ago it was last played.
- **Favorite:** Several aliases fit and one of them is your favorite.
- **Gold (WoW: Forever):** Several aliases fit and exactly one has the same saved gold as the game.
- **Linked alias:** Several aliases fit and only one of them has synced with the game before.
- **One visible alias:** Several aliases fit but only one is on the visible list.
- **New milestone, name still free:** No alias fits your level and your in-game name is not used as an alias yet, hidden aliases included. dIVa creates a new alias.

When dIVa picks an alias because it is your favorite, a notification says **Attached to \{alias\} (favorite).** Click **Not this character?** to undo it and choose yourself.

### When You'll See "Which Character Is This?"

- **Several aliases fit** and none of the rules above settles which one to use.
- **Inactive alias:** The only alias that fits has not been played in more than 30 days. Each alias shows when it was last played, so you can check it is not an old alt from a previous season.
- **No alias fits and your name is taken:** No alias fits your level range and your in-game name is already used as an alias. dIVa lists every alias of this character at or below your level, from any range. If there are none, it says **No saved runs in this milestone** and asks for a new alias.

### Using the Resolution Screen

1. When more than one alias is offered, pick one under **Select a saved run...**. Each shows its level and when it was last played.
2. Compare the **Existing** and **This Session** cards. The alias stays the same, and the level updates to match the game.
3. When several aliases of the same type are offered, **Set as favorite so this is not asked again** is checked by default. Leave it checked to make this alias the favorite.
4. Choose an action:
   - **Use This Character:** syncs the live game data into the selected alias.
   - **Create New Alias:** saves the live character as a separate new alias. If your in-game name is already used, enter a different alias first.

:::warning[Level Sync Warning]
When the game level is higher than the stored level, the screen shows:

This updates the saved character to Level _(your current level)_ and syncs your leveling data. **This cannot be undone.**
:::

### Common Scenarios

- **Returning from offline play with one alias loaded:** dIVa syncs into that alias when you log in.
- **Two aliases at levels 15 and 18, game at level 17:** Only the level 15 alias fits, since 18 is above your level. dIVa syncs into it if it was played in the last 30 days.
- **Two aliases at levels 12 and 15, game at level 17, no favorite:** You are asked which one to use, unless one is the only linked or only visible alias.
- **Haven't played this alias in over 30 days:** You are asked, even when it is the only one that fits.
- **Brand-new character in dIVa:** A new alias is created automatically.
- **All aliases are below level 30, you are now level 32, and your name is free:** A new alias is created automatically.
- **All aliases are below level 30, you are now level 32, and your name is already an alias:** You are asked to pick one of the lower aliases or enter a new alias.
- **A hidden alias fits your level:** dIVa matches it like any other alias and puts it back on the visible list.
