Logs gathers the server's own log files into one timeline, newest first, to answer "who said or did what, and when". It includes older runs from the last 30 days; the game archives each run's logs when it starts and keeps them forever, so older logs stay in the logs folder (**Open logs folder**) but aren't loaded, to keep ezpz light on a long-running server.

## What's included

| Type | From | Examples |
|---|---|---|
| **Chat** | `chat.txt` | Messages in every chat channel, and server messages |
| **Admin** | `admin.txt` | Roles granted, items given, teleports, hordes spawned |
| **Console** | `DebugLog-server.txt` | Commands sent from the server console or RCON |
| **PvP** | `pvp.txt` | Player hits and kills, PvP safety toggles |
| **Action** | `ClientActionLog.txt` | Entering and leaving vehicles, and similar actions |
| **Join** | `user.txt` | Connecting, joining, disconnecting |
| **Skill** | `PerkLog.txt` | Skill level-ups |

Admin actions the game marks as important, such as spawning hordes, are shown in red. ezpz's own background checks and the game's internal noise are left out. Passwords in `setpassword` commands are hidden.

## Finding things

| Control | What it does |
|---|---|
| **Search** | Matches the text, the player and the location. |
| **Player** | Shows lines by that player, or that mention them. |
| **Type checkboxes** | Show or hide each type. |
| **Time range** | Last hour, today, last 3 days, last 7 days, or everything. |
| **Refresh** | Re-reads the logs. They also refresh every 10 seconds while the page is open. |

Selecting a line shows the original log line and its file. **View logs** on [Players](Players) opens this page filtered to one player.

## Right-click menu

- **Show only this player**
- **Open this player on the Players page**
- **Show everything around this time**: clears the filters and keeps the line selected, for context.
- **View this spot on pzmap.org**: for lines with a location. Double-clicking such a line does the same.
- **Copy line**
- **Open the log file**
