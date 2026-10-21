A backup is a `.zip` of one server's world, its account database and its config. Backups protect against griefing, corruption, bad mods and mistakes.

Whatever you choose here, ezpz always makes a safety backup before a [Reset & wipes](Reset-and-Wipes) or a restore.

## Who makes backups

| Choice | What happens |
|---|---|
| **ezpz** (recommended) | ezpz backs up when the server starts, and optionally every few hours while it runs. The game's own start and timed backups are turned off, so the world isn't copied twice. |
| **Project Zomboid's built-in backups** | The game backs up on start, on a timer and when the game version changes. ezpz's automatic backups are turned off. |
| **Both, for redundancy** | Two independent copies. Uses twice the disk space and takes a little longer to start. |

ezpz compresses its backups; the game's are stored uncompressed, so they take about three times the space for the same world.

## ezpz backups

| Setting | What it does |
|---|---|
| **Back up when the server starts** | Backs up just before each start. |
| **Also every N hours while it runs** | Timed backups, 0 = off. The world is saved first. |
| **Keep this many automatic backups** | Older automatic backups are deleted beyond this number. |
| **Keep this many backups from scheduled wipes** | Each [scheduled wipe](Reset-and-Wipes#scheduled-wipes) backs up the whole world first. Older pre-wipe backups are deleted beyond this number (default 6). |

Manual, manual-reset (pre-reset) and pre-restore backups are never deleted automatically. ezpz backups go to the **Backups folder** set on [Setup](Setup).

## Project Zomboid's backups

| Setting | What it does |
|---|---|
| **Back up when the server starts** | The game's startup backup. |
| **Also every N minutes while it runs** | The game's timed backup, 0 = off. |
| **Back up the config when the game version changes** | Keeps the old config when the server is updated. |
| **Keep this many of each kind** | How many startup, timed and version backups the game keeps. |

These are written to the server's config, so they take effect at the next start. The game keeps its backups in `<data folder>\backups`.

## Your backups

One list holds both kinds, newest first:

| Column | Shows |
|---|---|
| **When / Made by / Kind** | Date, ezpz or PZ, and why: start, scheduled, manual, pre-reset, pre-wipe, pre-restore, version. |
| **Contains** | World, accounts, config, or a subset. |
| **World version / Size / File** | Details of the backup. |

| Button | What it does |
|---|---|
| **Back up now** | Makes a manual ezpz backup. If the server is running, it saves the world first. |
| **Restore selected…** | Restores the selected backup (or double-click it). |
| **Delete selected** | Deletes the backup file. |
| **Open ezpz backups / Open PZ backups** | Opens the folders. |

## Restoring

ezpz asks to confirm, offers to stop the server if it's running (saving the world first), and then:

1. makes a safety backup of the current state;
2. replaces only what the backup contains, so a config-only backup leaves the world alone.

Everything else is left as it is. Start the server again when it's done.
