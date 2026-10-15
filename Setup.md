Setup gets a server installed and reachable. Work through it from top to bottom; each step in the checklist turns green when it's done, and the **Next** line shows what's left.

## Folders, server name & admin

| Setting | What it means |
|---|---|
| **Server install folder** | Where the server program goes, about 4 GB. Several servers can share one install. Default `C:\PZServer\server`. |
| **SteamCMD folder** | Where Valve's SteamCMD downloader lives. ezpz downloads it here the first time you install. Default `C:\PZServer\steamcmd`. |
| **Server data folder** | World saves, config files, the account database and logs. Default `C:\PZServer\data`. Kept apart from your game's own `Zomboid` folder. |
| **Backups folder** | Where ezpz's backups go. Default `C:\PZServer\backups`. |
| **Server name (ID)** | The internal ID that names this server's files: letters, numbers, `-` and `_`. Not what players see; that's on [Settings](Settings). See [Concepts](Concepts). |
| **Admin password** | Password for the built-in `admin` account. Log in as `admin` in game to get admin powers. Stored encrypted on this PC. |
| **Steam branch** | `public` is the current stable Build 42 (recommended). `unstable` gets test builds. Players must be on the same branch. |
| **Memory: start / max (GB)** | How much memory the server starts with and may grow to. 8 GB max suits a few friends; 10 GB or more for big or modded worlds. Leave several GB for Windows. [Performance](Performance) tells you whether the max is right. |

Click **Save** after changing anything here. If you already have SteamCMD or a server installed elsewhere, point the folders at them and ezpz uses them as they are.

## Install / update

| Button | What it does |
|---|---|
| **Install / Update server** | Downloads or updates the server through SteamCMD, with an anonymous login (no Steam account). Progress shows on the [Console](Console). Stop the server first. |
| **Verify files** | Checks every server file against Steam and repairs anything damaged. |
| **Open install folder** | Opens the install folder in Explorer. |

## First start & network

| Button | What it does |
|---|---|
| **Generate default config** | Starts the server once so Project Zomboid writes its default config files, then stops it. Can take several minutes the first time. |
| **Set up Windows Firewall** | Adds the firewall rules described in [Networking & Firewall](Networking-and-Firewall). Windows asks for permission once. |
| **Show my public IP** | Looks up the address players outside your network use to join. |
| **Open data folder** | Opens the data folder in Explorer. |

Players outside your home network also need two UDP ports forwarded on your router. See [Networking & Firewall](Networking-and-Firewall).
