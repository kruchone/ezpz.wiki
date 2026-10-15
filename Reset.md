Reset wipes the server back to a fresh state: a new map, new characters, or a clean slate. The page walks through four steps, and nothing is deleted until you confirm.

Only files that belong to this server ID inside the data folder are ever touched. The server install, mods, your backups and your own single-player saves are never deleted.

## 1. What kind of reset?

| Preset | Deletes | Keeps |
|---|---|---|
| **New world** (recommended) | Map, loot, zombies, vehicles, characters | Settings, mods, accounts, admins, whitelist, bans |
| **Fresh map, keep characters** (experimental) | The world, except `players.db` | Characters (skills and inventory), accounts, settings. Characters may load in odd spots; test it first. |
| **New world + wipe accounts** | The world and the account database | Settings and mods. The `admin` account is recreated from your admin password on the next start. |
| **Factory reset** | The world, accounts, config, sandbox rules, spawn regions and logs | The install, mods and backups. Back to Project Zomboid's defaults. |

## 2. Fine-tune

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

## 3. Review

Lists exactly what will be deleted and how much space it takes, so there are no surprises.

## 4. Confirm

Type the server ID and click **RESET SERVER**. If the server is running, ezpz offers to stop it first, saving the world. If the backup fails, the reset is cancelled.

To undo a reset, restore the pre-reset backup from [Backups](Backups).
