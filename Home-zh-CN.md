[English](Home) | 简体中文

欢迎来到 March7thHoney Wiki。March7thHoney 是用 C# 编写的《崩坏：星穹铁道》服务端。本 Wiki 介绍如何在上面游玩、如何为其他玩家架设服务端，以及遇到问题时该怎么办。

## 从哪里开始

| 我想…… | 阅读 |
| --- | --- |
| 在自己的电脑上游玩 | [使用 CyreneLauncher 游玩](Playing-with-CyreneLauncher-zh-CN) |
| 在游戏里获取角色、物品和等级 | [游戏内指令](In-Game-Commands-zh-CN) |
| 为其他玩家架设服务端 | [部署服务端](Deploying-a-Server-zh-CN) |
| 解决问题 | [常见问题](Troubleshooting-zh-CN) |

## CyreneLauncher

[CyreneLauncher](https://github.com/Mar7thDev/CyreneLauncher) 是最简单的游玩方式。它会下载 March7thHoney、保持更新、启动服务端，并让游戏连接到它。不需要自己编译，也不需要修改游戏文件。

## 版本兼容性

启动器和服务端都要与游戏客户端匹配：

| 游戏客户端 | CyreneLauncher | March7thHoney 服务端 |
| --- | --- | --- |
| 4.8.51（`OSBETAWin4.8.51`，即 5.0 测试版） | 1.3.0 或更高 | [1.4.0](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.4.0)，由启动器自动下载 |
| 4.7.51（`OSBETAWin4.7.51`，即 4.8 测试版） | 1.2.5 或更高 | [1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2)，见下方说明 |

- March7thHoney 1.4.0 使用 5.0 协议，4.7.51 客户端无法连接。要继续使用 4.7.51，请在启动器询问是否更新本地服务端时选**否**；全新安装时，请自行把 [1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2) 的 `win-x64.zip` 解压到启动器的 `server` 文件夹。
- 1.4.0 的 5.0 新玩法和剧情尚未在真实客户端上验证。
- 1.2.4 及更早的启动器与 4.7.51 及之后的客户端不兼容。
- 最新版启动器不再支持 4.7 及更早的客户端。

## 项目文档

以下文档在仓库中维护，始终对应 `main` 分支：

| 文档 | 英文 | 简体中文 |
| --- | --- | --- |
| 项目概览与快速开始 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/README.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/project-overview/README.zh-CN.md) |
| 完整文档索引 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/README.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/README.zh-CN.md) |
| 原生 Linux 部署 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.zh-CN.md) |
| 从客户端导出重建资源缓存 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.zh-CN.md) |
| 账号运维与安全 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.zh-CN.md) |
| MUIP API | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/muip-api.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/muip-api.zh-CN.md) |
| 网站游戏账号接口 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.zh-CN.md) |
| 贡献指南 | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/CONTRIBUTING.md) | [阅读](https://github.com/Mar7thDev/March7thHoney/blob/main/CONTRIBUTING.zh-CN.md) |

下载请前往[发布页](https://github.com/Mar7thDev/March7thHoney/releases)。问题反馈请提交到 [Issues](https://github.com/Mar7thDev/March7thHoney/issues)；安全漏洞请按[安全策略](https://github.com/Mar7thDev/March7thHoney/blob/main/SECURITY.zh-CN.md)私下报告。社区支持在 [Discord](https://discord.gg/CyreneEchoes)。
