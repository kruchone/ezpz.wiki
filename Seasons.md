> **Beta.** Seasons works, but hasn't been through many real seasons yet. If something looks off, the [audit log](#overrides-and-the-audit-log) and ezpz's log (Console page > **ezpz log**) show what happened; please [report it](https://github.com/kruchone/ezpz/issues).

A **season** runs from one [scheduled wipe](Reset-and-Wipes#scheduled-wipes) to the next. Players are ranked on a ladder by how well they survived all round. The last hours before the wipe are **THE END IS NEAR**, and the winners get a symbolic reward when they join the next season.

Seasons are on the **Seasons (Beta)** page, under **Extra** in the menu. With [EZPZ Server Tools](EZPZ-Server-Tools), players also see the countdown, the ladder and THE END IS NEAR in game.

## Starting

1. Turn on [scheduled wipes](Reset-and-Wipes#scheduled-wipes). Seasons run between them.
2. Tick **Run seasons on this server** and click **Save seasons settings**.
3. Season 1 starts with the next scheduled wipe. To start it now, without a wipe, click **Start Season 1 now…**.

The status line shows the season number, its day and when it ends. Below it, a second line says whether players can see the season in game, which takes EZPZ Server Tools.

## The ladder

Each player is scored in seven categories. Each category becomes a score from 0 to 100 by their place among the qualifying players, so no single number dominates. The **Survivor Score** is the weighted total.

| Category | Measures | Comes from |
|---|---|---|
| **Endurance** | The longest single life this season | The server's PerkLog |
| **Skills** | Skill levels gained this season | The PerkLog |
| **Slayer** | Zombie kills, across all lives | EZPZ Server Tools |
| **Explorer** | Distinct 100×100 map areas visited | EZPZ Server Tools |
| **Resilience** | Deaths per 10 hours played (fewer is better) | The PerkLog and the connection log |
| **Final Stand** | Alive when the season ends, or better, [evacuated](#the-finale) | The world save at the wipe |
| **PvP** | Players killed | EZPZ Server Tools |

The default weights are 30, 20, 20, 10, 10, 10 and 0 (PvP is off). They're editable under **Rules** and must add up to 100. Without EZPZ Server Tools, Slayer and Explorer can't be counted, so they're left out and the other categories count for more.

**Standings** shows everyone who played: rank, score and each category. Hover a player for their place in each category. The standings refresh every minute while the server runs.

### Fairness

| Rule | Default |
|---|---|
| **Hours played to qualify** | 3. Below that, a player is listed but not ranked. |
| **Leave out admins, moderators and GMs** | On |
| **Leave out anyone who had god mode, invisibility or no-clip this season** | On, from the admin and console logs |
| **Kills counted per hour** | 300. Kills above this many per hour played don't count, which blunts AFK zombie farms. |
| **Ties** | Broken by Endurance |

After a **Fresh map, keep characters** wipe, characters keep their history. Endurance and Slayer then count only what happened since the season began, not each character's whole life.

EZPZ Server Tools data comes from each player's own game, so a cheater could fake kills or areas visited. The kill cap and [disqualifying](#overrides-and-the-audit-log) are the safeguards.

### Titles

The overall winner is **The Survivor**. Category leaders get titles:

| Category | Title |
|---|---|
| Endurance | Last One Standing |
| Skills | Jack of All Trades |
| Slayer | Butcher of Knox |
| Explorer | Wanderer |
| Resilience | Unkillable |
| PvP | Apex Predator |

**Show the ladder to players during the season** (on by default): off keeps the standings secret, in game and on Discord, until THE END IS NEAR.

## THE END IS NEAR

The last hours before the season-ending wipe. **THE END IS NEAR (hours)** sets how many: default 24, from 1 to 72.

- Players are warned in game when it starts, and again 6 hours and 1 hour before the wipe. Discord gets the start, with the current top 3.
- With EZPZ Server Tools, the countdown above players' hotbars turns red, and a banner shows once per session.
- Home lists it under **Needs attention**.

### The finale

Optional effects that turn the last hours into an event. They build in three stages, and players are told at each one:

1. **From the start:** "The dead are restless."
2. **The second half:** "The storm is getting worse." This and the last stage are also posted to Discord.
3. **The last hour** (or the last tenth, for long finales): "This is it."

| Effect | What it does |
|---|---|
| **Horde waves** | A horde spawns next to a random player, more often and bigger at each stage. **How hard**: Light is about one wave an hour of 8–20 zombies; Heavy every 20–40 minutes, 15–40; Brutal every 12–30 minutes, 25–70. Each extra player online adds a quarter. |
| **Eternal storm** | A thunderstorm for the whole finale, with thunder near players from the second stage and lightning strikes in the last hour. |
| **The helicopter keeps coming** | Every 2 hours, then every hour, then every half hour. It drags hordes behind it. |
| **Last helicopter out** | From the second stage, an extraction point is announced in game, with reminders, and on Discord with a map link. Living characters within the radius (default 50 tiles) when the wipe hits are **evacuated**: the best Final Stand score, and named in the results and the Hall of Fame. The point is the one you set (x,y from the [Map](Map)), or else the area most players have visited this season. With EZPZ Server Tools 0.3, the countdown bar shows its distance and direction. |
| **Double points** | During THE END IS NEAR, level-ups, zombie kills and player kills count twice. |

Effects only run while players are in the game: with EZPZ Server Tools, only once a player's character is reported, so nobody on the character screen gets a horde. The world is wiped right after, so nothing lasts. Every action is in ezpz's log.

## The end of a season

The scheduled wipe ends the season, after its backup and before anything is deleted:

1. The final standings and titles are saved to the **Hall of Fame**.
2. Rewards are queued for the winners.
3. Discord gets the podium, the titles and who was evacuated.
4. Season N+1 starts with the fresh world.

A manual reset on [Reset & wipes](Reset-and-Wipes) asks **End Season N here?** first. Yes ends the season the same way; No leaves it running through the reset.

If a scheduled wipe was [missed](Reset-and-Wipes#a-missed-wipe) because ezpz was closed, the season keeps running until an admin wipes or skips it.

## Rewards

A symbolic item, given when the winner first plays in the next season:

| For | Default |
|---|---|
| 1st place (The Survivor) | Gold Sports Medal |
| 2nd place | Silver Sports Medal |
| 3rd place | Bronze Sports Medal |
| Each player with a category title | Trophy (one each, naming every title they hold) |

Pick any item with the item boxes; the defaults have no stats. A reward goes out once the winner is playing a character: with EZPZ Server Tools, when the mod reports them; without it, after 5 minutes online. They also get a server message, and with the mod, a reward notice.

**Rewards so far** lists every reward and whether it's been given. If an item isn't one the server knows (for example, from a mod that was removed), the reward waits and is shown in red: right-click it and choose **Change the item…**.

## Overrides and the audit log

For fixing mistakes and testing. Each asks for a reason, which goes in the **audit log** with who did it and the before and after values.

| Button | What it does |
|---|---|
| **Start Season 1 now…** | Starts the first season without a wipe. |
| **Reset this season…** | Starts the current season again from now: scores, kills, areas and adjustments are cleared. No wipe happens. |
| **Adjust score…** | Adds or takes away points from the selected player's Survivor Score. |
| **Disqualify… / Reinstate…** | Takes the selected player off the ladder, or puts them back. |

## Discord

With the **Seasons (beta)** notification on [Discord](Discord#post-when):
- a weekly standings post, at a day and time you choose (default Sunday 20:00), skipped while the ladder is hidden;
- THE END IS NEAR, the finale's later stages and the extraction point;
- the final podium.

`/ladder` shows the top 10. If you're outside them and your Discord name matches your username, it adds your own rank.

## Files

| File | What it is |
|---|---|
| `%APPDATA%\ezpz\servers\<id>.seasons.json` | The current season, the Hall of Fame, rewards and the audit log |
| `<data folder>\Lua\ezpz_season.txt` | Written by ezpz for EZPZ Server Tools: countdowns, the ladder, reward notices |
| `<data folder>\Lua\ezpz_events.json` | Deaths reported by EZPZ Server Tools, for PvP. Trimmed past 512 KB. |
