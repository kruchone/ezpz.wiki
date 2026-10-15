**EZPZ Server Tools** is a small Project Zomboid mod that lets ezpz show each online player's condition: health, injuries, moodles, needs and position. Without it, ezpz can only see what the server writes to its logs and databases.

The mod reports; it doesn't change anything in the game. It adds no items, recipes or rules.

> **Status:** prototype. It isn't on the Steam Workshop yet, so for now it can only be installed by hand (see [Installing](#installing)). The source is in the repository's [`mod/`](https://github.com/kruchone/ezpz/tree/develop/mod) folder.

## What it shows

On [Home](Home-Page) (**Players right now**), on each player's character sheet ([Players & Admin](Players-and-Admin)), and as live dots on the [Map](Map):

| | |
|---|---|
| **Health** | Overall health, in percent |
| **Injuries** | Bites, scratches, bleeding, deep wounds, fractures and burns, by count. Infection, which the player themselves can't see. |
| **Moodles** | Every moodle the player has, with its level (1–4): hungry, thirsty, tired, panicked, in pain, sick, drunk, too hot or cold, heavy load and more |
| **Needs** | Hunger, thirst and tiredness, in percent; body temperature |
| **Where** | Map position, or the vehicle they're in and whether they're driving |
| **Other** | Zombie kills, hours survived, asleep or awake |

## How it works

1. Every 10 seconds, each player's own game sends a small summary of their character to the server. In multiplayer, the player's game is the authority on their body and moodles.
2. The server half collects everyone's summary and writes the online players to `<data folder>\Lua\ezpz_players.json` every 5 seconds.
3. ezpz reads that file while the server runs.

The player's name in the file comes from their connection, not from what their game sends.

**A note on trust:** a player's game reports its own data, so a cheater could send fake values. Use it for information, not for automatic decisions such as bans.

## Installing

Like every server mod, each player needs it: the server can't send mod files, and players' games only download Workshop mods. Until it's on the Workshop:

1. Copy the `EZPZServerTools` folder into the server's mods folder, `<data folder>\mods\`.
2. Each player copies it into their own `%USERPROFILE%\Zomboid\mods\` folder.
3. Tick **EZPZServerTools** on the [Mods](Mods) page (it's listed as **Local**), save, and restart the server.

Within a few seconds of someone joining, **Players right now** on Home fills in. If it doesn't, the note under the list says why.

Once it's on the Workshop, the Mods page will add it with one click, and players' games will download it automatically.
