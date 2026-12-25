English | [简体中文](Playing-with-CyreneLauncher-zh-CN)

[CyreneLauncher](https://github.com/Mar7thDev/CyreneLauncher) runs March7thHoney on your computer and starts the game connected to it. This page covers a first-time setup and everyday use.

## What you need

- Windows on an x64 PC, with administrator rights.
- A Honkai: Star Rail client folder containing `StarRail.exe`, at a version the launcher supports (see [Version compatibility](#version-compatibility)). This project does not distribute the game client.

## Version compatibility

- For the 4.8.51 client (`OSBETAWin4.8.51`, the 5.0 beta), use CyreneLauncher 1.3.0 or later with March7thHoney 1.4.1.
- For the 4.7.51 client (`OSBETAWin4.7.51`, the 4.8 beta), use CyreneLauncher 1.2.5 or later with [March7thHoney 1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2). The launcher downloads the latest server, which no longer accepts this client: extract 1.3.2 into the `server` folder yourself and answer **No** when the launcher offers an update.
- Launchers 1.2.4 and earlier are not compatible with 4.7.51 and later clients.
- The latest launcher no longer supports 4.7 or earlier clients.

## First-time setup

1. Download `cyrene-launcher.exe` from the [latest CyreneLauncher release](https://github.com/Mar7thDev/CyreneLauncher/releases/latest) and put it in a folder of its own. The launcher keeps its server, patch and download folders next to itself.
2. Right-click `cyrene-launcher.exe` and choose **Run as administrator**. Administrator rights are needed to install the certificate that lets the game talk to the local server. If your antivirus flags the launcher, add it to the exclusion list.
3. If the launcher offers to update itself, accept.
4. Click **Select Game file** and choose `StarRail.exe` inside the game folder. Do not choose the official HoYoPlay launcher.
5. Open **Settings** and check that **Server** is set to **Local server – Test (Default)**.
6. When the launcher asks whether to download the local server, choose **Yes**. It downloads the latest [March7thHoney release](https://github.com/Mar7thDev/March7thHoney/releases) into the `server` folder. The package already contains the resource cache, so no further setup is needed.

## Create an account

1. Click **Start Game**. The launcher first starts the server in its own console window, then the game.
2. Log in to the game with any username and password. The local server creates the account at the first login. Use the same username and password from then on.

You can also register in a browser at <http://localhost:21000/login-platform/register.html> while the server is running. Servers before 1.4.1 need this step, because they do not create accounts at login. If the page asks for an email code, close the server console window, open `server\Config.json`, set `RequireEmailCodeForRegistration` to `false` and start the game again.

## Playing

- Click **Start Game** each time you want to play. The launcher starts the local server if it is not already running.
- The server keeps running in its console window after you close the game. Close that window to stop it.
- Accounts and saves are kept in the `server` folder, in `Config\Database`. Each server has its own accounts and saves.
- Use the [in-game commands](In-Game-Commands) to get characters, Light Cones, relics, materials and levels.

## Updates

When you start the launcher, it checks for new versions of itself and of the local server, and asks before installing them. A server update replaces the program files and keeps `Config.json` and `Config\Database`. Back up the `server` folder before a major update anyway.

## Other launcher tools

- **Language**: switches the in-game text and voice language.
- **Diff**: applies HDiff or LDiff update packages to the game client.
- **Open server folder** in the menu opens the folder of the local server.

## Playing on another server

To join a server hosted by someone else, open **Settings**, set **Server** to **Custom URL** and enter the address the host gives you, for example `http://example.com:21000`. Accounts on that server are separate from your local ones. Hosts should follow [Deploying a server](Deploying-a-Server).

If something does not work, see [Troubleshooting](Troubleshooting).
