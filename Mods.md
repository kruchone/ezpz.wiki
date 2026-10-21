The Mods page adds Steam Workshop mods to the server, chooses which load and in what order, and watches for mod updates while the server runs.

## EZPZ Server Tools

The card at the top of the page is for ezpz's own companion mod. It shows whether it's installed and reporting, what it unlocks, and adds it in one click. See [EZPZ Server Tools](EZPZ-Server-Tools#adding-it).

## Workshop items and mod IDs

A Workshop **item** is what you subscribe to on Steam; it has a number, like `3794207681`. One item can contain several **mods**, each with its own **mod ID**, like `FittedSheets`. The server needs both:

- `WorkshopItems=` lists the items to download.
- `Mods=` lists the mod IDs to load, in load order.
- `Map=` lists map folders, for mods that add map areas.

ezpz writes all three for you, in the format Build 42 expects (`Mods=\ModA;\ModB`).

## Adding mods

Paste one or more Workshop links, item numbers or a collection link into the box and click **Add**. ezpz looks the items up, downloads them with SteamCMD into the server's own Workshop folder, and reads each mod's real ID from its `mod.info`. Then tick the mods to load.

| Button | What it does |
|---|---|
| **Download / update all** | Downloads every item again, picking up updates. |
| **Load earlier / Load later** | Moves the selected mod in the load order. Mods that others depend on should load first. |
| **Remove item** | Takes the selected Workshop item off the server. Its downloaded files are left alone. |
| **Workshop page** | Opens the item on Steam. |
| **Open files** | Opens the item's folder. |
| **Save to server config** | Writes `WorkshopItems=`, `Mods=` and `Map=`. Mods change when the server restarts; ezpz offers to restart. |
| **Discard changes** | Reloads the list from the server config. |

## Status and warnings

Each mod shows a status: **Loaded** (the server loaded it last run), **On** (ticked, loads at the next restart), **Off**, **Update available**, **No B42 version** or **Missing**.

The box under the list warns about:
- a mod that needs another mod you haven't ticked;
- a mod with no Build 42 version;
- an item that contains several mods, so you pick the right one;
- a ticked mod that can't be found.

## Local mods

Mods copied straight into the server's own mods folder (`<data folder>\mods`) are listed as **Local**. The server loads them, but players' games don't download them: each player needs the same mod in their own `%USERPROFILE%\Zomboid\mods` folder, or they can't join. Use local mods for testing, private groups that share files by hand, or server-only mods. Publish anything players need to the Workshop.

## Mod updates

When a mod author updates a mod, players' games download the new version and can no longer join a server still running the old one. While the server runs, ezpz checks the Workshop every 10 minutes. **When a mod updates** sets what happens:

| Choice | What happens |
|---|---|
| **Just tell me** | Shows the update here and under **Needs attention** on [Home](Home-Page), and posts to [Discord](Discord) if enabled. |
| **Restart after a 5-minute warning** | Warns players in game, then restarts to install the update. |
| **Restart when nobody is online** | Waits until the server is empty, then restarts. |

**Check now** checks immediately. A pending restart can be cancelled with **Cancel restart**, which also tells players in game.
