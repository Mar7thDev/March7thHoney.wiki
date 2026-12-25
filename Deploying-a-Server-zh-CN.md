[English](Deploying-a-Server) | 简体中文

本页面向为其他玩家运行 March7thHoney 的服主。只在自己电脑上游玩的话，[CyreneLauncher](Playing-with-CyreneLauncher-zh-CN) 更简单：它会替你下载并运行服务端。

## 选择发布包

| 方式 | 平台 | 资源缓存 | 说明 |
| --- | --- | --- | --- |
| [发布页](https://github.com/Mar7thDev/March7thHoney/releases)的 `win-x64.zip` | Windows x64 | 已包含 | 解压后运行 `March7thHoney.exe` |
| CI 构建产物 `March7thHoney-win-x64`、`March7thHoney-linux-x64`、`March7thHoney-linux-arm64` | Windows、Linux | 不包含 | `main` 分支的自包含构建 |
| 从源码运行 | Windows、Linux、macOS（x64 与 arm64） | 不包含 | 需要 .NET SDK 10（10.0.100 或更高）和 Git |

请使用与玩家客户端相同目标版本的服务端；每个发布版都注明了目标客户端。March7thHoney 1.4.0 和 1.4.1 面向 4.8.51（`OSBETAWin4.8.51`）客户端，1.3.1 和 1.3.2 面向 4.7.51（`OSBETAWin4.7.51`）客户端。

## 从源码运行

```bash
git clone https://github.com/Mar7thDev/March7thHoney.git
cd March7thHoney
dotnet run --project Program/Program.csproj
```

仓库不包含游戏资源。可以从对应版本的发布包复制 `Config/Resource.bin`，或按[从客户端导出重建资源缓存](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.zh-CN.md)自行生成。

在 Linux 上用 systemd 服务运行并管理更新，请参阅[原生 Linux 部署](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.zh-CN.md)。

## 首次启动

服务端从工作目录读取 `Config/`，首次启动时生成 `Config.json`。修改 `Config.json` 前先停止服务端，改完再启动。

## 网络

设置玩家使用的地址，并在防火墙中开放两个端口：

```json
"HttpServer": {
  "BindAddress": "0.0.0.0",
  "PublicAddress": "example.com",
  "Port": 21000,
  "UseSSL": false
},
"GameServer": {
  "BindAddress": "0.0.0.0",
  "PublicAddress": "example.com",
  "Port": 23300
}
```

- `HttpServer.Port`（TCP，默认 21000）提供登录、注册页和网页控制台。
- `GameServer.Port`（UDP，默认 23300）承载游戏流量。
- 如果由反向代理终止 HTTPS，请保持 `UseSSL` 为 false，并代理到 `http://127.0.0.1:21000`。UDP 仍需单独的转发规则。

玩家用 CyreneLauncher 连接：**设置** → **服务器** → **自定义网址**，填入你的 HTTP 地址，例如 `http://example.com:21000`。

## 账号

- 玩家在 `http://<你的地址>:21000/login-platform/register.html` 注册。注册默认开启（`ServerOption.Auth.EnableRegistration`）。
- `ServerOption.AutoCreateUser`（默认关闭）会在登录时自动创建不存在的账号，但开启 `RequireEmailCodeForRegistration` 时不会。从 1.4.1 起，对外地址为 `127.0.0.1` 或 `localhost` 的服务端始终会自动创建。公开服务器请保持关闭。
- 如需由自己的网站开通账号，请参阅[网站游戏账号接口](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.zh-CN.md)。

## 管理后台

在 `Config.json` 中把 `MuipServer.AdminKey` 设为足够长的随机密钥；未配置密钥时后台不会启用。然后在 `http://<你的地址>:21000/admin/index.html` 用该密钥登录。账号清理以及设备、IP 封锁请参阅[账号运维与安全](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.zh-CN.md)。

## 向他人开放之前

- **指令权限**：`ServerOption.DefaultPermissions` 默认为 `["*"]`，所有账号都能执行全部指令，包括 `/giveall`。请加以限制。
- **登录密钥**：`Config/Security/` 中附带的 RSA 密钥对是与 CyreneLauncher 共用的公开测试材料，在他人可访问的服务器上起不到保护作用。

## 更新与备份

更新前请备份 `Config.json`、`Config/Database/`（或你的 MySQL 数据库）、自定义配置和资源。Windows 发布包可以直接解压覆盖现有安装，会保留 `Config.json` 和 `Config/Database/`。回滚程序不会回滚数据库或资源的迁移。
