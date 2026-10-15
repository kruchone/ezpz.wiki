The Console shows the server's live output and sends it commands. It also holds the crash and scheduled-restart settings.

## Output

Lines are coloured by source: ezpz's own messages in green, commands you sent in white, SteamCMD in blue, backups and resets in amber, the server's output in the default colour. Harmless, noisy messages, such as a mod having no animation folders, are collapsed into one grey line.

| Control | What it does |
|---|---|
| **Save world** | Sends `save`. |
| **Force kill** | Ends the server process without saving. Only for a frozen server. |
| **Clear** | Clears the output. |
| **Open logs folder** | Opens the server's log folder. |
| **ezpz log** | Opens ezpz's own log for today. See [Troubleshooting](Troubleshooting). |
| **Auto-scroll** | Keeps the newest line in view. |

## Sending commands

Type a server command, such as `players` or `servermsg "Hello"`, and press **Enter** or **Send**. **Up** and **Down** step through earlier commands. The game's `help` command lists them all; most ezpz pages send the common ones for you.

## Restarts

| Setting | What it does |
|---|---|
| **Auto-restart on crash** | If the server stops unexpectedly, ezpz starts it again after 15 seconds. After 3 crashes within 10 minutes it stops trying, so a broken mod or save doesn't loop forever. |
| **Scheduled restart every N hours** | Restarts the server on a timer. Players are warned in game at 15, 5 and 1 minutes. 0 turns it off. |
| **Update game on scheduled restart** | Updates the server through SteamCMD during each scheduled restart. |

Stopping always uses `quit`, which saves the world first. [Discord](Discord) and [Mods](Mods) can also trigger restarts.
