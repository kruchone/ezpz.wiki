Home opens first. It answers "is the server OK, and who's on?" without visiting other pages.

## Status and quick actions

The top shows whether the server is **Stopped**, **Starting**, **Running** or **Stopping**, with its public name, uptime, player count and the address to join on your network.

| Control | What it does |
|---|---|
| **Save world** | Saves the world now. The server also saves on its own timer and when it stops. |
| **Back up now** | Makes an ezpz backup. See [Backups](Backups). |
| **Open console** | Jumps to the [Console](Console). |
| **Message all players** | Sends a server message that every player sees in game. |

## Players right now

With the [EZPZ Server Tools](EZPZ-Server-Tools) mod, this list shows each online player's condition, updated every few seconds:

| Column | Shows |
|---|---|
| **Health** | Overall health. Amber below 80 %, red below 50 %. |
| **Injuries** | Bites, scratches, bleeding, deep wounds, fractures, burns, and infection. Red for infection, bites or bleeding. |
| **Moodles** | The moodles the player has, with their level (1–4), worst first. Amber at level 3 or higher. |
| **Needs** | Hunger, thirst and tiredness, in percent. |
| **Where** | Map coordinates, or the vehicle they're in. |

Hover a row to see everything, double-click to open the spot on pzmap.org, or right-click to open the player on [Players & Admin](Players-and-Admin). Without the mod, the list stays empty and says how to add it.

## At a glance

Six tiles with facts from other pages: the **EBS radio** frequency ([World & Weather](World-and-Weather)), **mods on**, **mod problems** ([Mods](Mods)), **last backup** ([Backups](Backups)), **next restart** ([Console](Console)) and the installed **server build**.

## Server updates

ezpz compares the installed server build with the newest one on your Steam branch, at startup and when you click **Check for updates**. Mod update status shows here too.

**Update now** stops the server (saving the world), updates it with SteamCMD, and starts it again. Players need the same game version, so update when Steam has updated their game too.

## Health

A plain verdict on whether the server has the right amount of memory, with a suggestion when it doesn't.

ezpz measures what the world actually needs, from Java's own memory log, not from Windows. Windows always shows the server holding most of its maximum, because Java reserves memory up front, so Task Manager isn't a useful guide.

| Verdict | Meaning |
|---|---|
| **Memory looks right** | The world fits and the game never waited for memory. |
| **Plenty** | The world uses much less than the max. You could lower it to leave more for Windows. |
| **Tight** | The world uses most of the max. Consider raising **Memory: max** on [Setup](Setup) before it runs short. |
| **A brief wait for memory during play** | The game paused once waiting for memory. Worth watching; raise the max if it happens again. |
| **Too small** | The game paused waiting for memory repeatedly. Players feel this as lag or rubber-banding. Raise the max. |

Until the server has run for a minute or two, the verdict says it's collecting data. A server ezpz didn't start shows **Restart to turn on memory monitoring**.

Pauses during the first few minutes, while the world loads, are normal and reported separately. The chart below shows memory in use after each Java cleanup against your maximum.

## Live server

Tiles with numbers from the game's built-in metrics server: players online, server FPS, zombies loaded and in the world, map cells loaded, animals, network in and out, packet loss, today's zombie kills and player deaths, and Java memory. They update every 5 seconds while Home is open, without writing anything to the server's logs. **Show all server stats in the console** prints the game's full statistics.

## This PC and Problems

**This PC** shows the computer's total and free memory. **Problems** lists anything that needs attention:
- pauses waiting for memory;
- out-of-memory errors;
- Java crash reports;
- a deadlocked server, which means it has frozen;
- a memory maximum set too high for the PC.
