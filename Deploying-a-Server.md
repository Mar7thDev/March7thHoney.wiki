English | [简体中文](Deploying-a-Server-zh-CN)

This page is for hosts who run March7thHoney for other players. To play on your own computer, [CyreneLauncher](Playing-with-CyreneLauncher) is simpler: it downloads and runs the server for you.

## Choose a package

| Option | Platforms | Resource cache | Notes |
| --- | --- | --- | --- |
| Release package `win-x64.zip` from the [releases page](https://github.com/Mar7thDev/March7thHoney/releases) | Windows x64 | Included | Extract and run `March7thHoney.exe` |
| CI build artifacts `March7thHoney-win-x64`, `March7thHoney-linux-x64`, `March7thHoney-linux-arm64` | Windows, Linux | Not included | Self-contained builds of `main` |
| From source | Windows, Linux, macOS on x64 and arm64 | Not included | Needs the .NET SDK 10 (10.0.100 or later) and Git |

Use a server release that targets the same client as your players; each release lists its target client. March7thHoney 1.4.0 and 1.4.1 target the 4.8.51 (`OSBETAWin4.8.51`) client; 1.3.1 and 1.3.2 target 4.7.51 (`OSBETAWin4.7.51`).

## Run from source

```bash
git clone https://github.com/Mar7thDev/March7thHoney.git
cd March7thHoney
dotnet run --project Program/Program.csproj
```

The repository does not contain game resources. Copy `Config/Resource.bin` from the matching release package, or build the cache as described in [rebuilding the resource cache from a client export](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/resource-cache-from-client-export.md).

For a Linux server with a systemd service and managed updates, follow the [native Linux guide](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/getting-started/native-linux.md).

## First start

The server reads `Config/` from its working directory and writes `Config.json` on the first start. Stop the server before editing `Config.json`, then start it again.

## Network

Set the addresses players use and open both ports in the firewall:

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

- `HttpServer.Port` (TCP, default 21000) serves login, the registration page and the web consoles.
- `GameServer.Port` (UDP, default 23300) carries game traffic.
- If a reverse proxy terminates HTTPS, keep `UseSSL` false and proxy to `http://127.0.0.1:21000`. UDP still needs its own forwarding rule.

Players connect with CyreneLauncher: **Settings** → **Server** → **Custom URL**, then enter your HTTP address, for example `http://example.com:21000`.

## Accounts

- Players register at `http://<your address>:21000/login-platform/register.html`. Registration is on by default (`ServerOption.Auth.EnableRegistration`).
- `ServerOption.AutoCreateUser` (off by default) creates a missing account at login, unless `RequireEmailCodeForRegistration` is on. A server whose public address is `127.0.0.1` or `localhost` always does so, from 1.4.1 on. Leave it off on a public server.
- To provision accounts from your own website, see the [web account API](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/api/web-account-api.md).

## Admin panel

Set `MuipServer.AdminKey` in `Config.json` to a long random secret; the admin panel stays disabled until a key is configured. Then sign in at `http://<your address>:21000/admin/index.html` with that key. See [account operations and security](https://github.com/Mar7thDev/March7thHoney/blob/main/docs/operations/account-security.md) for account clean-up and device or IP blocks.

## Before opening the server to others

- **Command permissions**: `ServerOption.DefaultPermissions` is `["*"]` by default, so every account may run every command, including `/giveall`. Restrict it.
- **Login key**: the RSA key pair shipped in `Config/Security/` is public test material shared with CyreneLauncher, so it protects nothing on a server others can reach.

## Updates and backups

Before an update, back up `Config.json`, `Config/Database/` (or your MySQL database), custom configuration and resources. The Windows release package can be extracted over an existing installation; it keeps `Config.json` and `Config/Database/`. Rolling back the program does not roll back database or resource migrations.
