---
title: Characters
---

The **Characters** page lists your saved characters for the selected game. Open it from the **Characters** button at the top of the left column, which shows the active character's class icon.

An **alias** is one saved entry under a character, with its own level and leveling data. A character can have several aliases, for example one per season.

<span className="center">

![Characters](/images/dIVa/characters/characters-list.png)

</span>

### Functionality

- **Active Character:** The alias dIVa is tracking. An offline icon means you loaded it yourself and the game has not synced it yet.
- **Add Character:** The user-plus button next to Active Character, shown when no character is active or the active one is offline.
- **Class Icon:** In Diablo IV, a ♂ or ♀ badge shows the character's sex. A person icon means the aliases have different classes and no favorite.
- **Favorite:** The alias dIVa picks when a login fits more than one. The row reads **Single Alias** with one alias and **Select Favorite** when none is set.
- **Use Offline:** Loads an alias without the game. Shown when no character is active or you are offline.
- **Delete Character:** Deletes the character, all its aliases (hidden ones too) and their data. Disabled while one of its aliases is loaded.
- **Alias actions:** **Edit Alias**, **Hide** and **Use Offline**, plus **Set Favorite** and **Delete Alias** when the character has more than one alias.
- **Sort:** By **Default**, **Name**, **Class**, **Aliases** or **Level**. Choosing the same option again flips the order. dIVa remembers your choice.

<a id="hiding-aliases"></a>

## Hiding Aliases

**Hide** takes an alias off the list without deleting its data. You cannot hide the alias that is loaded.

Once something is hidden, **Show Hidden** appears next to **Sort**. On the hidden list you can only **Show** an alias or **Delete Alias**. **Delete Hidden Aliases** deletes all hidden aliases of that character and keeps the visible ones.

A hidden alias still counts: its name cannot be reused, **Load Last Character** can open it, and a live login can match it, which puts it back on the list.

## Adding a New Character

<span className="center">

![Add D4 Character](/images/dIVa/characters/add-character-d4.png)

</span>

1. Click **Add Character**.
2. Pick the **Class**, plus **Sex** in Diablo IV or **Ascendancy** in Path of Exile 2.
3. Enter the **Character Name** and **Level**.
4. **Alias** is optional and defaults to the character name. If that name is already an alias, enter another one.
5. Click **Save**. The character is created and loaded offline.

<a id="wow-forever"></a>

### WoW: Forever

- Enter a **First Name** and **Surname** (2–12 letters each, starting with a capital, no letter three times in a row) and a level from 1 to 60.
- Characters match by name only, not realm.
- When several aliases fit a login, the one whose saved gold matches the game is picked.

<a id="syncing-game-characters"></a>

## Syncing Game Characters

When you log into a game, dIVa matches the live character to one of your aliases. An alias fits when:

- its level is in the same range of 10 as your in-game level (1–9, 10–19, …) and not above it, and
- its class matches (in Diablo IV, its name and sex too).

### Automatic

dIVa picks without asking when:

- **No alias exists yet:** it creates one named after your character.
- **You loaded an alias offline** and it fits.
- **One alias fits.**
- **Several fit** and one is your favorite, the only one with matching gold (WoW: Forever), the only one synced before, or the only visible one.
- **None fits** and your character name is free as an alias. In Diablo IV this also needs no lower-level alias of that character.

Except for an alias you loaded offline, the pick must have been played in the last 30 days.

### Notifications

- **Merged offline data into \{alias\}.** You leveled this alias offline, and the game's data has now been merged into it. This also works if you closed dIVa in between.
- **Attached to \{alias\} (favorite).** dIVa picked your favorite. If you had leveled it offline, the message reads **Merged offline data into \{alias\} (favorite).** instead. Click **Not this character?** to choose yourself.

Aliases you only created or viewed offline are synced without a notification.

### Which Character Is This?

When dIVa cannot decide, the **Characters** page opens and asks.

<span className="center">

![Character Resolution](/images/dIVa/characters/character-resolution.png)

</span>

This happens when several aliases fit and no rule settles it, when the only fit was last played more than 30 days ago, or when none fits and your name is already taken. In the last case dIVa lists the character's lower-level aliases from any range.

1. Pick an alias under **Select a saved alias...**. Each shows its level and when it was last played.
2. Compare **Existing** with **This Session**.
3. Keep **Set as favorite so this is not asked again** checked to skip this question next time.
4. Click **Use This Character** to sync into that alias, or **Create New Alias** to save the live character separately.

:::warning
Syncing into a lower-level alias raises it to your current level and syncs your leveling data. This cannot be undone.
:::

### Examples

- **Aliases at 15 and 18, game at 17:** only 15 fits (18 is above you), so dIVa uses it.
- **Aliases at 12 and 15, game at 17, no favorite:** you are asked.
- **Alias not played in over 30 days:** you are asked, even if it is the only fit.
- **All aliases below 30, game at 32:** a new alias is created if your name is free. Otherwise you are asked, and Diablo IV always asks.
