---
title: Sigils
---

The Inventory feature in dIVa provides a comprehensive inventory management system for your Sigils. This feature helps you organize, track, and optimize your sigil collection across different views.

### Functionality

- **Best Sigils:** Displays your Best Sigil available with a quick manual CONSUME action.
- **Views:** View all your Sigils in a compact grid views, or a detailed list view.
- **Overlay:** In-game Overlay to display your Best Sigil available. Toggle it from the [In-Game Overlay](./in-game-overlay.md) (Sigils button) or from Sigil settings.
- **Analyze Filter:** Analyze your Sigils based on the Tier Type selected.
- **Season Filter:** View sigils for a season (for example, 15 - Hell's Legacy or 14 - Death Awakening).
- **Search:** Quickly find specific sigils using the search bar.
- **Sort Options:** Organize sigils based on different criteria (e.g., Act, Alphabetical, Count).
- **Settings:** Configure settings for your Inventory.
- **Tier Coloring:** Sigils are color-coded based on their tier (e.g., S-Tier, A-Tier, everything else).
- **Consume:** Use sigils directly from the inventory.
  - For multiple sigils of the same type, a number will be displayed instead.
- **Add:** Manually add sigils to your inventory.
  - For a **Special** sigil, hold down the + button. It is added right away as Special.
- **Special Sigils:** Mark a sigil as Special when it has a high-value Reward Affix (for example Treasure Breach, Forgotten Wisdom, Horadric Strongroom, Equipment Delve, or Chaos Rifts) or is an Escalation Sigil. Special sigils rank higher, and a Special sigil comes first when two sigils have the same rating.

## Views

### Stash View

<span className="center">

![Sigils Stash View](/images/dIVa/sigils-stash.png)

</span>

The Stash view provides a grid-based overview of all your sigils, allowing for quick management and organization.

- **Sigil Grid:** Displays all your sigils in a compact, easy-to-view format.
- **Sigil Icons:** Visual representations of each sigil type.
- **Quantity Indicator:** Shows the number of sigils you have for each type.
- **Quick Actions:** Buttons to consume, list, or add sigils directly from the grid view. Click + to add a sigil, or hold it down to add a Special sigil.

<span className="center">

![Sigil Dungeon List](/images/dIVa/sigils-list-modal.png)

</span>

### Best View

<span className="center">

![Sigils Best View](/images/dIVa/sigils-best.png)

</span>

The Best view focuses on optimizing your sigil inventory, showcasing the most effective sigils in your collection.

- **Recommended Sigils:** This view will only show **S-Tier** or **A-Tier**
- **Add:** Click + to add a sigil, or hold it down to add a Special sigil.

### List View

<span className="center">

![Sigils List View](/images/dIVa/sigils-list.png)

</span>

The List view provides a detailed, linear display of your sigils, allowing for easy management and consumption.

- **Detailed Information:** Shows the name and tier of each sigil, and **Special** under the name of a Special sigil.
- **Special Toggle:** A Special sigil shows a star next to its Consume button. On a regular sigil the star appears when you hover over the row; click it to mark that sigil as Special, or click the star of a Special sigil to unmark it. The ranking updates right away.
- **Quick Consumption:** Easily consume individual sigils with a single click.
- **Bulk Actions:** **Delete Low Tier** removes every low-tier sigil. Delete All removes every sigil. Both ask first.
- **Color-coded Tiers:** Sigils are color-coded based on their tier for easy identification.

## Settings

<span className="center">

![Sigils Settings](/images/dIVa/sigils-settings.png)

</span>

Open them from the gear on Sigils, or from **Settings → Feature Settings → Sigils**.

- **Hide Empty:** Hide empty sigil slots to focus on available sigils.
- **Filter by Tier:** **Show All**, **Hide Low Tier**, or **S-Tier Only**.
- **Auto Best Sigil Consume:** Automatically consume the best sigil when activated. On by default.
- **Bring Inventory to Front:** Brings the Sigils window to the front on auto-consume. On by default.
- **Preserve Special Sigils:** Protect Special sigils from **Delete All** and **Delete Low Tier**. Off by default.
- **Special Sigil Bonus:** How much being Special adds to a sigil's rating, from 0 to 1.5. Default 0.75.
  - Ratings start from the dungeon's tier: S 10, A 9, B 7.5, C 6, D 5, F 3. At 0.75, a Special A-Tier sigil (9.75) ranks above every regular A-Tier sigil but below a regular S-Tier sigil. Above 1, a Special sigil can pass the tier above it.
  - Sigils saved with an affix in earlier versions of dIVa are now Special, and the bonus starts at the largest of your old affix weights.

## Using the Sigil Views

1. Open the Sigils window by clicking the Key icon in the sidebar, and selecting the Stash or Best tab.
2. Use the search bar to find specific sigils or browse the available options.
3. Click on the Analyze icon to select the Tier Type to analyze Sigils for.
4. Use the Season dropdown to view sigils relevant to the current season.
5. To consume a sigil, click the checkmark button. For multiple sigils of the same type, a count will be displayed instead. Clicking this will bring you to a List view for that Sigil type.
6. To add a sigil to your inventory, click the + button.
7. To add a Special sigil, hold down the + button.
8. To mark or unmark a saved sigil as Special, hover over its row in the List view or in a sigil's list and click the star.
