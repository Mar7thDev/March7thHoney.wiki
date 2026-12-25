English | [简体中文](Troubleshooting-zh-CN)

## The launcher says "March7thHoney mode needs StarRail.exe"

You selected the official launcher. Use **Change Game Path** in the menu and choose `StarRail.exe` inside the game folder.

## The game does not start, closes at once or cannot log in after a client update

Check that your launcher and server match your client. March7thHoney 1.4.0 and later accept only the 4.8.51 client (`OSBETAWin4.8.51`); a 4.7.51 client needs March7thHoney 1.3.2. Launchers 1.2.4 and earlier are not compatible with 4.7.51 and later clients, and the latest launcher no longer supports 4.7 or earlier clients. See [Version compatibility](Home#version-compatibility).

## "Local server did not become ready"

Read the error in the March7thHoney console window. A common cause is another program, or a second copy of the server, already using port 21000.

## The account does not exist

A local server from 1.4.1 on creates the account at the first login, so update it from the launcher's **Settings**. On an older server, register at <http://localhost:21000/login-platform/register.html> while the server is running. On someone else's server, use the registration page of that server. See [Create an account](Playing-with-CyreneLauncher#create-an-account).

## Every login fails with -202 "Invalid login data"

The server is missing its login key in `Config/Security/`. Some server packages before 1.3.1 had this problem; update the local server from the launcher's **Settings**, or install the latest release.

## Certificate, permission or antivirus errors

Run the launcher as administrator; it needs this to install its certificate. If your antivirus quarantines the launcher or its files, restore them and add the launcher folder to the exclusion list.

## Stuck in a scene or a loading screen

- Send `/scene reload` to the server contact or run it in the player console.
- If loading stops at about 90% after `/scene unlockall`, run `/scene reset <floorId>`.
- If you cannot log in at all, an administrator can run `/unstuck <UID>` from the admin panel while you are offline; it moves you back to the default scene.

## Something behaves differently after an update

Check the server console and its logs. If the problem persists, try a fresh account to rule out old save data, then report it in the [issue tracker](https://github.com/Mar7thDev/March7thHoney/issues) with your client version, launcher version, server version and the server log. Community support is on [Discord](https://discord.gg/CyreneEchoes).
