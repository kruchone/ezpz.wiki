Where ezpz and the server keep their files. The four main folders can be changed on [Setup](Setup).

## Main folders

| Folder | Default | Holds |
|---|---|---|
| **Server install** | `C:\PZServer\server` | The server program, and downloaded Workshop mods (`steamapps\workshop`) |
| **SteamCMD** | `C:\PZServer\steamcmd` | Valve's downloader |
| **Data folder** | `C:\PZServer\data` | Everything the server creates (below) |
| **Backups** | `C:\PZServer\backups` | ezpz's backups |

## Inside the data folder

The server is started with `-cachedir=<data folder>`, so it writes here instead of your own `%USERPROFILE%\Zomboid`. Paths for a server with the ID `friends`:

| Path | What it is |
|---|---|
| `Server\friends.ini` | Server settings ([Settings](Settings)) |
| `Server\friends_SandboxVars.lua` | World rules ([World rules](World-Rules)) |
| `Server\friends_spawnregions.lua` | Spawn regions |
| `Saves\Multiplayer\friends\` | The world save, including `players.db` (characters) and `vehicles.db` |
| `db\friends.db` | Accounts, roles, bans and help tickets |
| `Logs\` | The current run's logs; `logs_<date>\` folders hold earlier runs |
| `server-console.txt` | The server's console output for the current run |
| `backups\` | Project Zomboid's own backups |
| `mods\` | Local mods ([Mods](Mods#local-mods)) |
| `Lua\ezpz_players.json` | Online players' condition, written by [EZPZ Server Tools](EZPZ-Server-Tools) |
| `Lua\ezpz_events.json` | Deaths, appended by EZPZ Server Tools (for PvP on the [season](Seasons) ladder). Trimmed past 512 KB. |
| `Lua\ezpz_season.txt` | Written by ezpz for EZPZ Server Tools: countdowns, the ladder, reward notices |
| `ezpz\gc.log` | Java memory log, for the memory health on [Performance](Performance). Java keeps the last few runs as `gc.log.0`–`gc.log.4`. |

## ezpz's own files

All in `%APPDATA%\ezpz\`:

| Path | What it is |
|---|---|
| `servers\<id>.ini` | Each server's ezpz settings. The admin password and Discord webhook are encrypted with Windows (DPAPI), readable only by your Windows account. |
| `servers\<id>.discord.json` | Open whitelist requests, the live status message, the day's numbers for the summary, announced milestones |
| `servers\<id>.seasons.json` | [Seasons](Seasons): the current season, the Hall of Fame, rewards and the audit log |
| `servers\<id>.memory.json` | The memory history behind the chart on [Performance](Performance) (90 days at most) |
| `ezpz.ini` | Which server is active |
| `logs\ezpz-<date>.log` | ezpz's own log, one per day, kept 14 days. See [Troubleshooting](Troubleshooting). |

## Not touched

ezpz never reads or changes your own game's `%USERPROFILE%\Zomboid` folder, so single-player saves are safe from every ezpz action, including [Reset & wipes](Reset-and-Wipes).
