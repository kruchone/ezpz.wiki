**EZPZ Server Tools** is ezpz's companion mod for Project Zomboid (Build 42). It does two things:
- **For ezpz:** each online player's condition (health, injuries, moodles, needs and position) on [Home](Home-Page), [Players](Players) and the [Map](Map), and the data [Seasons](Seasons) need for Slayer, Explorer and PvP.
- **For players:** a countdown above the hotbar to the next restart and wipe, and the season in game: the ladder, THE END IS NEAR and reward notices.

It adds no items, recipes or rules, and changes nothing in the game. It needs ezpz on the server PC to be useful.

It's on the Steam Workshop: [EZPZ Server Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=3823711409) (item `3823711409`, mod ID `EZPZServerTools`). The source is in the repository's [`mod/`](https://github.com/kruchone/ezpz/tree/develop/mod) folder.

## Adding it

On the [Mods](Mods) page, the **EZPZ Server Tools** card at the top shows whether it's installed and working. Click **Add EZPZ Server Tools**: ezpz adds the Workshop item, downloads it, ticks it, saves, and offers to restart the server. Players' games download it automatically when they join.

The card's status line:

| Status | Meaning |
|---|---|
| **Not installed** | Click **Add EZPZ Server Tools**. |
| **Added…** | It's in the server's mod list. It starts reporting once the server runs with it, so restart if you added it while the server was running. |
| **Active** | Reporting, with its version and the time of the last report. |
| **Too old** | Running, but older than 0.2, which has no in-game panels. Workshop updates arrive when the server restarts. |

If a copy is also in the server's own mods folder (from installing it by hand), the card says so and offers to delete it: the same mod in two places can load the wrong version. Pages that need the mod say so where something is missing; click the note to get to the card.

## What ezpz sees

On Home (**Players right now**), each player's character sheet, and as live dots on the Map:

| | |
|---|---|
| **Health** | Overall health, in percent |
| **Injuries** | Bites, scratches, bleeding, deep wounds, fractures and burns, by count. Infection, which the player themselves can't see. |
| **Moodles** | Every moodle the player has, with its level (1–4) |
| **Needs** | Hunger, thirst and tiredness, in percent; body temperature |
| **Where** | Map position, or the vehicle they're in and whether they're driving |
| **Other** | Zombie kills, hours survived, asleep or awake |

## What players see

| Panel | Shows |
|---|---|
| **Countdown bar** | Just above the hotbar: the next restart (within the hour) and wipe (within a week). During a [season](Seasons), the season and its day; during THE END IS NEAR it turns red, and shows the extraction point's distance and direction when there is one. Click it for the season panel. |
| **THE END IS NEAR banner** | Once per session, when THE END IS NEAR is on. Click to dismiss. |
| **Season panel** | Your rank and categories, the top 5, and the extraction point. Opens above the bar; click to close. Hidden while the ladder is secret. |
| **Reward notice** | When a reward from last season arrives. |

Panels only appear when there's something to show, and only while ezpz is running: without word from ezpz for a couple of minutes, they hide.

### Previewing the panels

Admins and moderators have an **EZPZ Server Tools** button in the game's **Admin panel**. It opens a preview pane with a switch for each panel, which shows it with sample data on your screen only. Nobody else sees it, and nothing reaches the server or ezpz. **Hide all previews** turns them all off. Use it to check how the panels look at your resolution and UI size.

## How it works

1. Every 10 seconds, each player's own game sends a summary of their character to the server. Their game also reports their death, and who killed them if it was another player.
2. The server half writes the online players to `<data folder>\Lua\ezpz_players.json`, and appends deaths to `Lua\ezpz_events.json`.
3. ezpz reads those, and writes `Lua\ezpz_season.txt`: countdowns, the ladder and reward notices.
4. Every 5 seconds, the server half sends each player what their panels need. Times are sent as "seconds from now", so players' clocks don't matter.

The player's name always comes from their connection, not from what their game sends.

**A note on trust:** a player's game reports its own data, so a cheater could send fake values. Use it for information, not for automatic decisions such as bans. For seasons, the kill cap and disqualifying are the safeguards.

## Without the Workshop

For a test server, or if Steam's Workshop is down, the mod can be installed by hand. The repository's `mod\package.ps1` builds `dist\EZPZServerTools-<version>.zip` with an `install.cmd`:
- Players double-click `install.cmd`, which copies the mod into `%USERPROFILE%\Zomboid\mods`.
- For the server, run `install.cmd "<data folder>"`, then tick **EZPZServerTools** on the Mods page (listed as **Local**) and restart.

Every player then needs the same version installed, or the game won't let them join. Don't mix a hand-installed copy with the Workshop one.
