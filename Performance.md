Performance shows how the server is running: its version, memory, the game's own numbers, and anything that looks wrong. [Home](Home-Page) shows the short version.

## Server version

The installed server build, compared with the newest one on your Steam branch. ezpz checks at startup and when you click **Check for updates**. Mod update status shows here too.

**Update now** stops the server (saving the world), updates it with SteamCMD, and starts it again. Players need the same game version, so update when Steam has updated their game too.

## Memory

A plain verdict on whether the server has the right amount of memory, with a suggestion when it doesn't.

ezpz measures what the world actually needs, from Java's own memory log, not from Windows. Windows always shows the server holding most of its maximum, because Java reserves memory up front, so Task Manager isn't a useful guide.

| Verdict | Meaning |
|---|---|
| **Memory looks right** | The world fits and the game never waited for memory. |
| **Plenty** | The world uses much less than the max. You could lower it to leave more for Windows. |
| **Tight** | The world uses most of the max. Consider raising **Memory: max** on [Setup](Setup) before it runs short. |
| **A brief wait for memory during play** | The game paused waiting for memory in the last hour. Worth watching; raise the max if it keeps happening. After an hour it becomes a note under the verdict ("Earlier this run: 1 brief wait at 19:19, none since"). |
| **Too small** | The game paused waiting for memory 3 or more times within 6 hours, or for a second in total. Players feel this as lag or rubber-banding. Raise the max. |

Until the server has run for a minute or two, the verdict says it's collecting data. A server ezpz didn't start shows **Restart to turn on memory monitoring**.

**Memory: start / max (GB)** set how much memory Java gives the server; click **Save memory settings**, and they apply at the next start (ezpz offers to restart). They are the same settings as on [Setup](Setup).

The chart shows memory in use after Java's cleanups against your maximum. Pauses during the first few minutes, while the world loads, are normal and reported separately.

Pick a range: **1 hour**, **6 hours**, **24 hours**, **7 days**, **30 days** or **This run**. Dotted lines are restarts; gaps are when the server was off. Hover for the time and amount. ezpz keeps this history itself, across restarts: one point a minute for 48 hours and one every 15 minutes for 90 days, a few hundred KB at most. The first time, it fills in from the last few runs' Java logs.

**Recent runs** lists the last 20 runs: when each started, how long it ran, the most memory the world needed, the max, and any waits for memory. The line under it says whether the world's needs are steady or growing over the last few runs, which they usually do as players explore more of the map.

## Live server

Numbers from the game's built-in metrics server:
- players online and server FPS;
- zombies loaded and in the world, map cells loaded, animals;
- network in and out, packet loss;
- today's zombie kills and player deaths;
- Java memory now.

They update every 5 seconds while Home or Performance is open, without writing anything to the server's logs. **Show all server stats in the console** prints the game's full statistics.

## This PC

The computer's total and free memory, the server process's memory and CPU use, and your memory settings.

## Problems

Anything that needs attention:
- pauses waiting for memory;
- out-of-memory errors;
- Java crash reports;
- a deadlocked server, which means it has frozen;
- a memory maximum set too high for the PC.

These also appear under **Needs attention** on [Home](Home-Page).
