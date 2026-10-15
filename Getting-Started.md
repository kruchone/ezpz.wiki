This page takes you from nothing to a running server that friends can join. Plan on 15–30 minutes, most of it waiting for downloads.

## Requirements

| | |
|---|---|
| **Windows** | Windows 10 or 11, 64-bit. ezpz uses .NET Framework 4.8, which Windows already includes. |
| **Memory** | About 4 GB for Windows plus what you give the server. 8 GB for the server suits a few friends; big or heavily modded worlds want 10 GB or more. 16 GB of RAM in the PC is a comfortable minimum. |
| **Disk** | About 7 GB for the server, plus the world, mods and backups. Have 15 GB or more free. |
| **Network** | An internet connection. For players outside your home, access to your router to forward two UDP ports. |

You **don't** need Project Zomboid, Steam or a Steam account on the server PC. The dedicated server is a free, separate download, and ezpz fetches it with Valve's SteamCMD using an anonymous login. You also don't need administrator rights, except once for the firewall, through the normal Windows prompt.

Players need Project Zomboid on Steam, on the same version as the server.

## 1. Download and run ezpz

1. Download `ezpz.exe` from the [latest release](https://github.com/kruchone/ezpz/releases/latest) and put it in any folder.
2. Run it. Don't run it as administrator.

Windows SmartScreen may warn that the app is unrecognised, because it isn't code-signed. Click **More info → Run anyway**, or [build it yourself](Building-from-Source).

ezpz opens with a splash screen while it loads, then the **setup wizard**, which walks you through steps 2 to 5 below one screen at a time. Follow it, or click **Skip to the full app** and use the pages directly as described here.

## 2. Work through Setup

Open **Setup**. Its checklist turns green as you complete each step; the **Next** line always tells you what to do.

1. **Folders, server name and admin password.** The defaults (`C:\PZServer\...`) are fine. Choose a server ID, such as `friends`, and an admin password, then **Save**. See [Setup](Setup) for what each field means.
2. **Install / Update server.** Downloads SteamCMD, then the server, about 4 GB. Progress shows on the Console page.
3. **Generate default config.** Starts the server once so it writes its default settings files, then stops it. The first start can take several minutes.
4. **Set up Windows Firewall.** Lets players reach the server and keeps its private ports private. Windows asks for permission once.

## 3. Choose your settings

- **[Settings](Settings)**: the name players see, a join password, max players, PvP, and whether the server is open to anyone or whitelist-only.
- **[World rules](World-Rules)**: zombie population, loot, day length and other world rules. Set these before the world is created; some only affect areas nobody has visited yet.
- **[Mods](Mods)**: optional. Paste Workshop links and tick the mods to load.

## 4. Start the server

Press **Start** at the top right. The status shows **Starting**, then **Running** once the server accepts players (usually 1–3 minutes). The [Home](Home-Page) page then shows the address to join.

## 5. Let players in

- **On your home network:** players join with the address shown on Home, such as `192.168.1.10:16261`.
- **Over the internet:** forward **UDP 16261 and 16262** on your router to this PC. Players then join with your public IP and port 16261. The Setup page's **Show my public IP** gives you the address. See [Networking & Firewall](Networking-and-Firewall).

To log in as admin in game, use the username `admin` and the admin password from Setup.

## Next steps

- Turn on [Backups](Backups), so a bad night can be undone.
- Set a scheduled restart on the [Console](Console) page. Long-running servers stay healthier.
- Connect [Discord](Discord) for a chat bridge, notifications and commands.
