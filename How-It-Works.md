Technical notes on how ezpz does what it does, for the curious and for contributors. For the user-level picture, see [Concepts](Concepts).

## Launching the server

ezpz reads the server's own `StartServer64.bat` and runs its `java.exe` line directly. It swaps in your memory settings and adds:
- `-servername`, `-cachedir` and `-adminpassword`;
- a Java memory log (`-Xlog:gc`, written to `<data folder>\ezpz\gc.log`, rotated at 5 × 20 MB);
- `-DprometheusPort=<free local port>`, which turns on the game's metrics server.

Because ezpz owns the process's console, it sends commands through standard input and stops the server with `quit`.

## A server ezpz didn't start

If ezpz finds a server already running, it follows `server-console.txt` for output and sends commands over RCON. Saving on [Settings](Settings) sets an RCON password if none exists.

## Memory health

The figures, chart and verdict on [Performance](Performance) come from the Java memory log. Pauses where the game waited for memory ("allocation stalls") are the clearest sign the max is too small. Java logs one line per waiting thread, so simultaneous lines count as one pause. Pauses in the first 3 minutes (world loading) are reported separately as normal.

## Live numbers

The live numbers on Home and Performance come from the game's built-in Prometheus metrics server, read every 5 seconds while either page is open. Unlike console commands, this leaves nothing in the server's logs. For a server started without it, ezpz falls back to the `stats` console command once a minute. Per-player network traffic on the character sheet comes from the same metrics (`packet_*_bytes` with a `client` label).

## Players

The player list is built from the server's `*_connections.txt` logs (role, Steam ID, IP), merged with the account database (`db\<id>.db`, SQLite). Who's online is followed live from the connection log (`fully-connected` and `disconnect` events), so ezpz doesn't poll; a quiet `players` check every 5 minutes corrects anything the log missed.

ezpz reads the SQLite databases (accounts, bans, tickets, and the world's `players.db`) through `winsqlite3.dll`, which ships with Windows 10 and 11. They're opened read-only, except when answering or deleting a ticket, which runs the same SQL the game uses.

Character sheets come from `*_PerkLog.txt`: skill snapshots at each login, level-ups, hours survived, and `[Died]` lines.

## Mods

Workshop items are downloaded with SteamCMD (anonymous login) into the server's own Workshop folder, where the server looks for them. Titles and collections come from Steam's public Web API. `Mods=` is written with a leading backslash on each ID (`Mods=\ModA;\ModB`), the format Build 42 servers accept. Whether each mod loaded is read from the server log.

**Mod updates:** the server records when each installed mod was last updated (`steamapps\workshop\appworkshop_108600.acf`). ezpz compares that with the Workshop's update times every 10 minutes while the server runs.

**Item picker:** the item and vehicle lists are parsed from the install's `media\scripts` and the enabled mods' scripts, with English names from their translation files.

## Server updates

ezpz compares the installed build (from the server's Steam manifest) with the newest build on your branch, using `steamcmd +app_info_print 380870`.

## Discord

- **Chat bridge:** the game's built-in bot (Javacord), configured through `DiscordEnable`, `DiscordToken`, `DiscordChatChannel`, `DiscordLogChannel` and `DiscordCommandChannel` in the server `.ini`. Channels are matched by name.
- **Notifications:** plain webhook posts. The live status message is posted with `?wait=true` and then edited in place.
- **ezpz's bot:** a second gateway session of the same bot. It asks only for the Guilds intent, so it never sees chat. Its slash commands are registered one at a time, which leaves any other commands alone.
- **Whitelist approval:** runs `adduser` with a random password and sends it to the player by private message.
- **Saved state:** open requests, the status message, the day's numbers and announced milestones are kept in `%APPDATA%\ezpz\servers\<id>.discord.json`.

## Firewall

The Setup step adds two rules: allow the game's UDP ports, and block inbound TCP to the server's `java.exe` from other machines. Windows otherwise allows `java.exe` on first launch.

## EBS frequency

Read from the server's startup log, where the game prints the channel it picked for the world.
