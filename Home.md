English | [简体中文](Home-zh-CN)

Welcome to the March7thHoney wiki. March7thHoney is a Honkai: Star Rail server written in C#. This wiki explains how to play on it, how to host it for other players and what to do when something goes wrong.

## Where to start

| I want to... | Read |
| --- | --- |
| Play on my own computer | [Playing with CyreneLauncher](Playing-with-CyreneLauncher) |
| Get characters, items and levels in game | [In-game commands](In-Game-Commands) |
| Host a server for other players | [Deploying a server](Deploying-a-Server) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## CyreneLauncher

[CyreneLauncher](https://github.com/Mar7thDev/CyreneLauncher) is the easiest way to play. It downloads March7thHoney, keeps it updated, starts it, and launches the game connected to it. You do not have to build anything or edit the game files.

## Version compatibility

The launcher and the server must match your game client:

| Game client | CyreneLauncher | March7thHoney server |
| --- | --- | --- |
| 4.8.51 (`OSBETAWin4.8.51`, the 5.0 beta) | 1.3.0 or later | [1.4.3](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.4.3); the launcher downloads it for you |
| 4.7.51 (`OSBETAWin4.7.51`, the 4.8 beta) | 1.2.5 or later | [1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2); see the note below |

- March7thHoney 1.4.0 and later use the 5.0 protocol, so a 4.7.51 client cannot connect to it. To stay on 4.7.51, answer **No** when the launcher offers to update the local server. For a new setup, extract `win-x64.zip` from [1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2) into the launcher's `server` folder yourself.
- The new 5.0 gameplay and story have not been verified on a real client yet.
- Launchers 1.2.4 and earlier are not compatible with 4.7.51 and later clients.
- The latest launcher no longer supports 4.7 or earlier clients.

## Project documentation

These guides are maintained in the repository and always describe `main`:

| Guide | English | Simplified Chinese |
| --- | --- | --- |
| Project overview and quick start | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/README.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/project-overview/README.zh-CN.md) |
| Full documentation index | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/README.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/README.zh-CN.md) |
| Native Linux deployment | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.zh-CN.md) |
| Building the resource cache from a client export | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.zh-CN.md) |
| Account operations and security | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.zh-CN.md) |
| MUIP API | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/muip-api.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/muip-api.zh-CN.md) |
| Web account API | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.zh-CN.md) |
| Contributing | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/CONTRIBUTING.md) | [Read](https://github.com/Mar7thDev/March7thHoney/blob/main/CONTRIBUTING.zh-CN.md) |

Downloads are on the [releases page](https://github.com/Mar7thDev/March7thHoney/releases). Report bugs in the [issue tracker](https://github.com/Mar7thDev/March7thHoney/issues), and report vulnerabilities privately as described in the [security policy](https://github.com/Mar7thDev/March7thHoney/blob/main/SECURITY.md). Community support is on [Discord](https://discord.gg/CyreneEchoes).
