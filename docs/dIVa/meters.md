---
title: Meters
---

The Gold and Experience Meters show how fast you earn, per second, while you play. Each meter learns your usual pace and tells you live whether you are ahead of it or behind it.

<div className="side-by-side">

![Gold Meter, Diablo IV](/images/dIVa/meter/gold-d4.png)
![Gold Meter, WoW: Forever](/images/dIVa/meter/gold-wowf.png)

</div>

Meters by game:

- **Gold Meter:** Diablo IV, Path of Exile, Path of Exile 2, and WoW: Forever.
- **Experience Meter:** Diablo IV, Path of Exile, Path of Exile 2, and WoW: Forever.

### Functionality

- **Gold/second** or **Experience/second:** The headline number, your gold or experience per second this session.
- **Pace Bar:** Shows how this session compares with your usual pace. See [Pace Bar](#pace-bar).
- **Time:** How long the meter has been running.
- **Total:** Gold or experience collected this session.
- **Current High:** Your biggest single gain this session.
- **Recent Average:** Your usual gold or experience per second for this alias. Recent play counts the most, so it follows you as your character and farming spots change. It appears once dIVa has learned your pace.
- **Start** and **Stop:** Start and stop the meter. While the game is not running, Start is disabled and the tooltip says **Game is not running.** With no character loaded, it says **No character active**.
- **Close:** Stops the meter and closes it.
- **Max level:** The Experience Meter cannot start once your character is at max level. In Diablo IV, it keeps counting Paragon experience after level 70.
- **Event warning:** When game events for a meter are unavailable or unstable, a warning shows under the meter.

<a id="pace-bar"></a>

## Pace Bar

The bar under the headline number shows how this session is going compared with your Recent Average.

<div className="side-by-side">

![Learning your pace](/images/dIVa/meter/overlay-learning.png)
![Ahead of your recent average](/images/dIVa/meter/overlay-pace.png)

</div>

### Learning Your Pace

The first time you use a meter on an alias, dIVa needs about 3 minutes of play to learn your pace. The clock starts with your first gain.

- The bar fills up and reads **Learning your pace**, with how far along it is, for example **Learning your pace 32%**.
- Each gain flashes on the bar, for example **+340**.
- Once learned, the bar switches to comparing your pace. From then on it compares from the moment you press Start.

### Comparing Your Pace

- The line in the middle of the bar is your Recent Average.
- **Ahead:** The bar fills to the right, and the label shows how far ahead you are, for example **+8%**.
- **Behind:** The bar fills to the left, for example **-45%**.
- **≈** means you are within 3% of your Recent Average.
- At the start of a session, the bar moves gently, so one big gain or a slow first minute does not swing it to the edge.

Every session you finish updates your Recent Average.

<a id="wow-forever-gold"></a>

### WoW: Forever Gold

WoW: Forever tracks your purse, shown in gold, silver, and copper:

- **Time:** How long the meter has been running.
- **Recent Average:** Your usual gold per second.
- **Last Change:** The most recent gain or loss.
- **Earned:** Everything gained this session, from loot, quests, sales, and auction mail.
- **Spent:** Everything spent this session, such as repairs and purchases.
- **Session:** Earned minus Spent.

### In-Game Overlay

![Meters in-game, WoW: Forever](/images/dIVa/meter/overlay-wowf.jpg)

- The in-game overlay shows a shorter version of the meter: the headline number, the Pace Bar, and your Recent Average on the right.
- Next to the headline number, the overlay shows your **Current High** (↗). For WoW: Forever gold, it shows your **Last Change** instead.
- Open a meter from the in-game strip. The icon highlights only while that meter is the in-game widget.
- On the Dashboard, meter icons sit in the [right column](./dashboard.md#sidebar-navigation) and stay highlighted while the meter is open on the dashboard or in-game. See [In-Game Overlay](./in-game-overlay.md).
