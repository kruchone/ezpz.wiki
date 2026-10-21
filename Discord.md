ezpz connects your server to Discord in three independent ways. Use any combination.

| | What it does | Needs |
|---|---|---|
| **[1. Chat bridge](#1-chat-bridge)** | The game's own bot. In-game chat and a Discord channel flow both ways. | A Discord bot |
| **[2. Notifications](#2-notifications)** | ezpz posts server news to a channel. | A webhook link only |
| **[3. Commands & whitelist requests](#3-commands-and-whitelist-requests)** | ezpz's slash commands, and players asking for accounts. | The same bot as the chat bridge |

Click **Save** on the page to keep changes. Bridge settings are stored in the server's `.ini`; the rest in ezpz's settings.

## Creating the bot

The chat bridge and the commands use the same Discord bot. You create it once:

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**. Name it after your server.
2. In the **Bot** tab, click **Reset Token**, then **Copy**, and paste it into **Bot token** in ezpz. Treat the token like a password.
3. Still in the **Bot** tab, turn on **Message Content Intent** and save. Without it, Discord chat can't reach the game.
4. In ezpz, click **Invite bot**. ezpz builds the invite link and opens it; pick your Discord server and click **Authorize**.

**Invite bot** asks for exactly what both bots need:

| | |
|---|---|
| **Scopes** | `bot`, `applications.commands` |
| **Permissions** | View Channels, Send Messages, Read Message History, Embed Links |

If the bot is already in your server, opening the link again just updates its permissions. Administrator is never needed.

**Check setup** confirms that:
- the token works;
- the bot is in your server;
- it can see the channels you named;
- Message Content Intent is on.

## 1. Chat bridge

The bridge relays the game's global chat (`/all`) to a Discord channel and back. It's built into Project Zomboid; ezpz configures it.

| Setting | What it does |
|---|---|
| **Turn on the chat bridge** | Enables the game's bot (`DiscordEnable`). |
| **Bot token** | From step 2 above. Stored in the server's `.ini` in plain text, because the game reads it from there. |
| **Chat channel name** | The channel bridged to in-game chat. Type the name without `#`. |
| **Log channel name** | Optional. The game posts server events here. |
| **Command channel name** | Optional. Messages posted here run as server commands, so keep it admins-only. |

The game connects to Discord when the server starts, so restart after changing these. When the bridge connects, the game posts "Server connected" in the chat channel; that message comes from the game and can't be turned off.

## 2. Notifications

ezpz posts its own messages through a **webhook**, a posting link for one channel. No bot is involved.

To get one: in Discord, open the channel's **Edit Channel → Integrations → Webhooks → New Webhook**, then **Copy Webhook URL** and paste it into ezpz. You need the Manage Webhooks permission. Anyone with the link can post to the channel, so keep it private; ezpz stores it encrypted. **Send test message** checks it.

### Post when

| Option | Posts |
|---|---|
| **Server is online** / **Server stopped** | When the server comes up or shuts down. |
| **Crashes and automatic restarts** | Each crash, and when auto-restart gives up. |
| **Restart warnings** | Before scheduled, mod-update and game-update restarts. |
| **Game or mod update available** | When Steam has a newer server build or a mod was updated. |
| **Players joining and leaving** | Each join and leave, with the player count. |
| **Memory problems** | When the server keeps waiting for memory. |
| **New tickets** | When a player files a help ticket in game. |
| **Scheduled wipes** | 3 days, 1 day and 1 hour before a [scheduled wipe](Reset-and-Wipes#scheduled-wipes), when it starts, when the fresh world is up, and if it's cancelled, missed or skipped. |
| **Player deaths** | When a character dies, with how long they survived. |
| **Survival milestones** | When a character reaches 7, 14, 30, 60, 100, 180 or 365 days. |
| **Seasons (beta)** | Weekly standings, THE END IS NEAR and the finale's stages, the extraction point, and the final podium. See [Seasons](Seasons#discord). |
| **Live status message** | One message that edits itself; see below. |
| **Daily summary** | Once a day; see below. |

Deaths and milestones come from the server's PerkLog, so the **PerkLogs** server setting must be on (it is by default). Achievements from before you turn these on are never announced.

### Live status message

A single message that ezpz keeps editing: online or offline, the world's in-game day and date, who's playing, uptime, the next restart and the next wipe. Players appear within seconds; uptime moves in 10-minute steps. When ezpz closes, the message changes to "Status unknown".

With the live status message on, **Server is online**, **Server stopped** and **Players joining and leaving** stop posting separately, because the status message shows them.

The message stays where it was first posted, so newer posts push it up the channel. Pin it in Discord, or give it a channel of its own.

### Daily summary

Posts at **Daily summary time** (24-hour, on this PC; default 23:59):
- peak players, and who played;
- zombies killed and deaths;
- uptime, and crashes if any.

If ezpz is closed at that time, the summary posts the next time it runs. If ezpz starts after the summary time, it skips that day rather than post an almost empty summary.

## 3. Commands and whitelist requests

ezpz connects to Discord with the same bot as the chat bridge and adds slash commands. ezpz must be running for them to work; the game server doesn't.

| Setting | What it does |
|---|---|
| **Turn on ezpz's bot** | Connects ezpz's bot. The status line below Save shows whether it's connected and to which Discord servers. |
| **Admin role name** | People with this Discord role can use the admin commands and approve requests. Discord server administrators always can. |
| **Requests channel name** | Where whitelist requests are posted with **Approve** and **Deny** buttons. Make it admins-only, and don't use the command channel: the game runs everything posted there as a command. |

### Commands

| Command | Who | What it does |
|---|---|---|
| `/status` | Everyone | Online or offline, the world's day, players, uptime, next restart. |
| `/ladder` | Everyone | The [season](Seasons)'s top 10, and your rank if you're further down. |
| `/whitelist <username>` | Everyone | Asks for an account; see below. |
| `/start` | Admins | Starts the server. |
| `/restart [minutes]` | Admins | Restarts with an in-game warning, 5 minutes by default. `0` restarts now. |
| `/backup` | Admins | Makes an ezpz backup and reports when it's done. |

If the commands don't appear in Discord, click **Invite bot** again; older invites lacked the commands scope.

### Whitelist requests

On a whitelist-only server (**Anyone can join** off on [Settings](Settings)), players use `/whitelist <username>` to ask for an account. Usernames are 2–32 letters, numbers, dots, dashes and underscores.

1. The request is posted to the requests channel with **Approve** and **Deny** buttons. A **Whitelist requests** button also appears on [Players](Players).
2. An admin approves or denies it, in Discord or in ezpz. Approving needs the server running.
3. On approval, ezpz creates the account with a random password, and the bot sends the username and password to the player in a private message.

If the player doesn't accept private messages, the approver receives the password to pass on. Denying tells the player privately.

Requests are refused when the server is open (no whitelist needed), the username is taken, or the same Discord user already has a request waiting.
