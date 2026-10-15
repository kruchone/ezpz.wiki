Configure edits the server's settings file, `<data folder>\Server\<id>.ini`. The common settings have plain fields; every other setting is in a searchable list below them.

Settings apply when the server starts. To push saved settings to a running server without restarting, click **Apply live (reloadoptions)**. Some settings still need a restart. Leaving the page with unsaved changes asks whether to save them.

## Common settings

| Setting | `.ini` key | What it does |
|---|---|---|
| **Server name (shown to players)** | `PublicName` | The name in the server browser and on [Discord](Discord) posts. |
| **Description** | `PublicDescription` | Shown in the server browser. |
| **Welcome message** | `ServerWelcomeMessage` | Shown in chat when a player joins. |
| **List in public server browser** | `Public` | Off keeps the server out of the public list; people join by address. |
| **Join password** | `Password` | Needed to join. Empty means no password. |
| **Anyone can join** | `Open` | Off makes the server whitelist-only: only players with an account can join. See below. |
| **Max players** | `MaxPlayers` | Players allowed online at once. |
| **PvP enabled** | `PVP` | Whether players can hurt each other. |
| **Pause when nobody is online** | `PauseEmpty` | Stops game time while the server is empty. |
| **Autosave every (minutes)** | `SaveWorldEveryMinutes` | How often the world saves. 0 saves only on shutdown. |
| **Game port (UDP)** | `DefaultPort` | The port players connect to. Default 16261. |
| **Second UDP port** | `UDPPort` | Also used by players. Default 16262. Forward both. |
| **RCON port (TCP)** | `RCONPort` | Lets ezpz control a server it didn't start. Don't forward this port. |
| **RCON password** | `RCONPassword` | ezpz sets one if it's empty. |

### Open vs whitelist-only

On an **open** server, anyone can join by choosing a username and password; the account is created on first join. On a **whitelist-only** server, only existing accounts can log in. Switching to whitelist-only keeps every existing account. New accounts come from `adduser`, or from [Discord whitelist requests](Discord#whitelist-requests).

## World rules, spawns & imports

| Button | What it does |
|---|---|
| **Sandbox (world rules)** | Opens [Sandbox](Sandbox). |
| **Edit spawn regions** | Opens the spawn regions file in Notepad. |
| **Edit .ini in Notepad** | Opens the whole settings file. |
| **Import .ini / .lua file…** | Imports settings or sandbox rules made with the game's own **Host** menu, so you can design a game in the game and copy it here. |
| **Open config folder** | Opens the folder holding the server's config files. |

## All settings

Every setting in the `.ini` file as a name and value, with a **Filter** box to find one by name. Edit a value in place and save.
