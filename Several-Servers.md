ezpz can keep several servers, for example a long-running world and a test server, and switch between them.

## Switching and adding

Click the server name at the top left. The menu lists your servers, marks the current one, and has **Add server…** and **Remove "<name>" from this list…**.

A new server opens the [setup wizard](Setup#the-setup-wizard). Switching reloads every page for the chosen server. If the current server is running, ezpz offers to stop it first (saving the world). Unsaved edits on any page are offered for saving before you switch.

## What each server has

Each server has its own ezpz settings: folders, server ID, admin password, Steam branch, memory, restarts, backups, Discord and mod-update choices. They're stored in `%APPDATA%\ezpz\servers\<id>.ini`.

Servers can **share** an install and data folder, telling them apart by server ID, or have their own. A separate install is useful for running a different Steam branch, such as `unstable`, next to your main server. Adding a server suggests folders; change them if you want them separate.

## One at a time

ezpz runs one server at a time and won't start one while any other Project Zomboid server is running on the PC. Running two big worlds at once rarely fits in memory, and both would want the same ports.

## Removing a server

**Remove "<name>" from this list…** removes only ezpz's settings for it. Its world, config, backups and install stay on disk, so you can add it back later with the same folders. Use [Reset & wipes](Reset-and-Wipes) first if you also want its files gone.
