Players & Admin lists everyone with an account or who has ever joined, and holds every per-player admin action.

## The player list

| Column | From |
|---|---|
| **Player** | Username. A dot marks players online now. |
| **Role** | admin, moderator, gm, observer, priority, user, or banned. |
| **Last seen** | Now, a time, or **never joined** for accounts that haven't logged in yet. |
| **Steam ID / IP** | From the server's connection logs. |

The list combines the connection logs with the server's account database, so it includes accounts made by a whitelist approval. Who's online updates live from the connection log, without console commands. **Show offline players** hides or shows everyone else.

Buttons appear at the top when there's something to handle: **Whitelist requests** ([Discord](Discord#whitelist-requests)), **Tickets** and **Bans**.

## Actions

Select a player, then use the panel on the right.

| Section | Actions |
|---|---|
| **Role** | Set a role. **Make admin**, **Moderator** and **Remove role** are shortcuts. |
| **Moderation** | Kick, ban, ban including the IP address, unban, mute and unmute voice chat, view their [Logs](Logs), set a new password, remove from the whitelist. |
| **Admin powers** | God mode, invisibility and no-clip, on or off. |
| **Teleport** | Send the player to another online player, or bring that player to them. |
| **Give** | Items, XP in any skill, or a vehicle spawned next to them. |
| **Trouble near them** | Spawn a horde, a lightning strike or thunder. |

The bottom bar broadcasts a message to everyone, checks for mod updates, and lists every server command.

### Roles

| Role | Can |
|---|---|
| **admin** | Everything |
| **moderator** | Everything except editing roles, reloading Lua and changing server options |
| **gm** | Teleport, god mode, give XP and items, and other game changes |
| **observer** | Teleport, god mode and enter safehouses, but not change anything |
| **priority** | Join ahead of others when the server is full |
| **user** | Play normally |

### Item and vehicle pickers

Type part of a name or ID, such as "fire axe" or "ambulance", and pick from the list. The list is built from the server's own files and its enabled mods, so it always matches your server, modded items included. The chosen item's name shows under the box. ezpz asks before sending an ID the server doesn't know.

## Character sheet

Selecting a player shows their current character below the list:

- **Name and state**: the character's in-game name, and whether they're alive.
- **Survival**: days survived, and which character this is (earlier ones died).
- **Position**: last saved position, linked to pzmap.org.
- **Skills**: trained skills with levels, in the game's own groups. **Show untrained skills** lists the rest.
- **Recent level-ups**.
- **Right now**: health, injuries, moodles and needs, with [EZPZ Server Tools](EZPZ-Server-Tools).
- **Network**: data exchanged with them this session, while online.

Skills and level-ups come from the server's PerkLog; name, state and position from the world save.

## Tickets

Players can file help tickets from the game's ticket window. **Tickets** lists them, with unanswered ones in amber. Select one to read it and its answers, then type an answer and click **Answer**: the player sees it in game, from "admin". **Delete ticket** removes it and its answers.

New tickets are written to the ezpz log, flash the taskbar, and can be posted to [Discord](Discord).

## Bans

**Bans** lists every active ban:

| Type | Blocks |
|---|---|
| **Account** | That username |
| **Steam ID** | Anyone using that Steam account |
| **IP address** | Anyone connecting from that address |

Steam ID and IP bans show the reason given; the game doesn't store a reason for account bans. **Unban** lifts the selected ban. The server must be running, because the game applies unbans itself.
