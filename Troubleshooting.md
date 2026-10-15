## Start here: the ezpz log

ezpz records what it does in a daily log: starts and stops, backups, commands it sent, startup problems, and every error with its full details. Open it from the [Console](Console) with **ezpz log**, or find it at `%APPDATA%\ezpz\logs\ezpz-<date>.log`. Logs are kept for 14 days. Passwords and Discord webhook links are never written to it.

The game server's own output isn't copied there; it's in `<data folder>\server-console.txt`, and the Console page shows it live.

## Reporting a bug

[Open an issue](https://github.com/kruchone/ezpz/issues) with:
- what you did and what you expected;
- the ezpz version (in the title bar);
- the ezpz log for that day.

If an **Unexpected error** box appeared, it names the log file to attach.

## Common problems

**Windows SmartScreen won't run ezpz.**
The app isn't code-signed. Click **More info → Run anyway**, or [build it yourself](Building-from-Source).

**The splash screen lists problems.**
Something didn't load, such as a locked file or a missing folder. The list explains each in plain words. **Continue anyway** opens ezpz with the rest working; **Copy details** copies them for a bug report.

**"Another Project Zomboid server is already running."**
ezpz runs one server at a time. Stop the other one, or switch to it with the server menu at the top left. Right after a restart, ezpz waits up to 20 seconds for the old process to close.

**Players can't connect.**
See [Networking & Firewall](Networking-and-Firewall). Also check that they're on the same game version and Steam branch as the server ([Setup](Setup)).

**A player gets "missing mod" when joining.**
The mod is local (in the server's `mods` folder) and they don't have it. Players only download Workshop mods. See [Mods](Mods#local-mods).

**Players can't join after a mod updated.**
Their game downloaded the new version, but the server is still running the old one. Restart the server, or set [Mods](Mods#mod-updates) to restart on its own.

**Lag or rubber-banding.**
Check the memory verdict on [Performance](Performance). **Too small** means raise **Memory: max** on [Setup](Setup).

**The Discord bot or commands don't work.**
Click **Check setup** on [Discord](Discord), and **Invite bot** again if commands are missing. The bot's status line on the Discord page shows whether ezpz's bot is connected.

**Something looks wrong after a change.**
Restore a backup from [Backups](Backups). World rules saves also keep a `.bak` copy of the previous file.
