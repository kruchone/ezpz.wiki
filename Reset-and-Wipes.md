Reset wipes the server back to a fresh state: a new map, new characters, or a clean slate. The page walks through four steps, and nothing is deleted until you confirm.

Only files that belong to this server ID inside the data folder are ever touched. The server install, mods, your backups and your own single-player saves are never deleted.

## Scheduled wipes

Wipe the server automatically, for example a fresh world on the first of every month.

| Setting | What it does |
|---|---|
| **Wipe this server on a schedule** | Turns scheduled wipes on. |
| **Repeat** | **Every month** on a day (1–28, so every month has it), or **every few weeks** (1–12) on a weekday. Weeks are counted from the last wipe. |
| **At** | The time of day, 24-hour, on this PC. |
| **Wipe** | **New world**, **Fresh map, keep characters** or **New world + wipe accounts** (see the presets below). Factory reset isn't offered, because it would also wipe the server's settings. |
| **Start the server after the wipe** | Starts the fresh world straight away. Otherwise the server stays stopped until someone starts it. |

Click **Save schedule**. The line below shows when the next wipe is, and when the last one ran.

### What happens

1. **Warnings.** Players in game are warned 24 hours, 1 hour, 15, 5 and 1 minute before. With the **Scheduled wipes** notification on, [Discord](Discord) is told 3 days, 1 day and 1 hour before.
2. **At the scheduled time,** ezpz tells players, stops the server (saving the world) and makes a backup. If a [season](Seasons) is running, it ends here, before anything is deleted.
3. **If the backup fails,** the wipe is cancelled, nothing is deleted, the server is started again if it was running, and the failure is logged and posted to Discord. That date is skipped; the schedule carries on from the next one.
4. **ezpz deletes what the preset says,** then starts the server if you chose that. Discord gets a "fresh world is up" message once it's running.

The next wipe also shows in Discord's `/status` and live status message.

With [EZPZ Server Tools](EZPZ-Server-Tools), players also see a countdown to the wipe above their hotbar from a week before.

Scheduled wipes make **pre-wipe** backups. The newest 6 are kept (**Keep this many backups from scheduled wipes** on [Backups](Backups)). To undo a wipe, restore its pre-wipe backup.

### A missed wipe

A wipe only runs while ezpz is open. If ezpz was closed at the scheduled time (or busy for more than a couple of minutes), the wipe is **missed**, and nothing happens until an admin decides:
- [Home](Home-Page) lists it under **Needs attention** with **Wipe now** and **Skip it**, and the **Next wipe** tile says "missed";
- Discord is told once, with the **Scheduled wipes** notification on.

**Wipe now** runs the wipe as usual, backup first. **Skip it** deletes nothing and moves on to the next date. Until then, a running season keeps going. Saving the schedule also clears a missed wipe.

## Reset now

### 1. What kind of reset?

| Preset | Deletes | Keeps |
|---|---|---|
| **New world** (recommended) | Map, loot, zombies, vehicles, characters | Settings, mods, accounts, admins, whitelist, bans |
| **Fresh map, keep characters** (experimental) | The world, except `players.db` | Characters (skills and inventory), accounts, settings. Characters may load in odd spots; test it first. |
| **New world + wipe accounts** | The world and the account database | Settings and mods. The `admin` account is recreated from your admin password on the next start. |
| **Factory reset** | The world, accounts, config, sandbox rules, spawn regions and logs | The install, mods and backups. Back to Project Zomboid's defaults. |

### 2. Fine-tune

The preset ticks these for you; adjust them if you need something in between.

| Option | Deletes |
|---|---|
| **Delete world save** | The map, loot, zombies, vehicles and characters |
| **…but keep players.db** | Keeps the characters while deleting the rest of the world |
| **Delete accounts database** | Accounts, whitelist, roles and bans |
| **Delete config** | The `.ini`, SandboxVars and spawn files |
| **Delete logs** | The server's log files |

| Option | What it does |
|---|---|
| **Back up first** | Makes a backup before deleting. Strongly recommended; on by default. |
| **Start the server when done** | Starts the fresh server afterwards. |

### 3. Review

Lists exactly what will be deleted and how much space it takes, so there are no surprises.

### 4. Confirm

Type the server ID and click **RESET SERVER**. If the server is running, ezpz offers to stop it first, saving the world. If the backup fails, the reset is cancelled.

If a [season](Seasons) is running and the reset deletes the world, ezpz asks **End Season N here?** first: Yes ends the season and starts the next with the fresh world; No leaves it running.

To undo a reset, restore the pre-reset backup from [Backups](Backups).
