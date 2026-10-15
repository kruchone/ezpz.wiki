A few ideas explain most of how ezpz behaves. Each section links to the page with the details.

## The server, its data and its ID

A Project Zomboid server is three separate things:

| | What it is | Default location |
|---|---|---|
| **Install** | The server program, downloaded from Steam. Identical for every server on the same version. | `C:\PZServer\server` |
| **Data folder** | Everything the server creates: world saves, config files, the account database, logs. | `C:\PZServer\data` |
| **Server ID** | A short name, such as `friends`, that picks one set of files inside the data folder. | |

The server ID names the config files (`friends.ini`, `friends_SandboxVars.lua`), the world save (`Saves\Multiplayer\friends`) and the account database (`db\friends.db`). Changing the ID gives you a different server with its own world and settings; the old files stay where they are.

The name players see in the server browser is separate. You set it on [Settings](Settings).

ezpz keeps the data folder apart from your own game's `%USERPROFILE%\Zomboid` folder, so nothing it does, including [Reset & wipes](Reset-and-Wipes), can touch your single-player saves. See [Files & Folders](Files-and-Folders).

## How ezpz runs the server

When you press **Start**, ezpz launches the server itself, using the command from the server's own `StartServer64.bat`, with your memory settings, server ID, data folder and admin password added. Because ezpz started it, ezpz owns the server's console: it can send commands and stop it cleanly with `quit`, which saves the world.

If ezpz finds a server that something else started, it shows that server's console from its log file and sends commands over **RCON**, the game's remote console. That needs an RCON port and password, which ezpz sets up when you save on [Settings](Settings).

ezpz runs **one server at a time**. It won't start a server while another Project Zomboid server is running on the PC.

## Settings take effect on restart

The server reads its settings when it starts. Changes on [Settings](Settings), [World rules](World-Rules) and [Mods](Mods) are saved to its files immediately, but most only apply after a restart. ezpz says so when you save, and offers to restart. Some [Settings](Settings) settings can be applied live.

## Where ezpz gets its information

ezpz never changes the game to learn about it. It reads what the server already produces:

| Source | Used for |
|---|---|
| **The console** | Server status, command replies, the emergency radio frequency |
| **Log files** in the data folder | Who joined and when, chat, admin actions, PvP, skill level-ups, deaths ([Logs](Logs), [Players](Players)) |
| **The account database** (`db\<id>.db`) | Accounts, roles, bans, help tickets |
| **The world save** (`players.db`) | Character names, alive or dead, last saved position |
| **The metrics server** built into the game | Live numbers on [Home](Home-Page) and [Performance](Performance): players, FPS, zombies, traffic |
| **The Java memory log** ezpz turns on | Memory health on [Performance](Performance) |
| **[EZPZ Server Tools](EZPZ-Server-Tools)** (optional mod) | Each online player's health, injuries and moodles |

Reading files instead of sending console commands keeps the server's own logs clean.

## Mods and players

Players' games only download **Workshop** mods, through Steam, when they join. The server never sends mod files itself. A mod copied straight into the server's `mods` folder works only for players who copied it too. See [Mods](Mods).

Every player must be on the same game version and Steam branch as the server.

## Restarts

ezpz restarts the server for four reasons:

- **A crash**, if auto-restart is on ([Console](Console)).
- **A schedule**, every few hours ([Console](Console)).
- **A mod update**, if you chose that ([Mods](Mods)).
- **An admin**, from ezpz or [Discord](Discord).

Planned restarts warn players in game first.

## Safety nets

- **Backups**: ezpz makes a safety backup before every [Reset & wipes](Reset-and-Wipes) and every restore, whatever your [Backups](Backups) settings.
- **World rules**: saving keeps the previous file as a `.bak` copy.
- **Unsaved changes**: leaving a page with unsaved edits asks whether to save them.
- **The ezpz log**: everything ezpz does is recorded in a daily log for troubleshooting. See [Troubleshooting](Troubleshooting).
