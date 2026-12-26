[English](Playing-with-CyreneLauncher) | 简体中文

[CyreneLauncher](https://github.com/Mar7thDev/CyreneLauncher) 会在你的电脑上运行 March7thHoney，并让游戏连接到它。本页介绍首次设置和日常使用。

## 准备

- x64 的 Windows 电脑，并有管理员权限。
- 包含 `StarRail.exe` 的《崩坏：星穹铁道》客户端目录，版本需要受启动器支持（见[版本兼容性](#版本兼容性)）。本项目不提供游戏客户端。

## 版本兼容性

- 4.8.51 客户端（`OSBETAWin4.8.51`，即 5.0 测试版）：使用 CyreneLauncher 1.3.0 或更高版本，搭配 March7thHoney 1.4.3。
- 4.7.51 客户端（`OSBETAWin4.7.51`，即 4.8 测试版）：使用 CyreneLauncher 1.2.5 或更高版本，搭配 [March7thHoney 1.3.2](https://github.com/Mar7thDev/March7thHoney/releases/tag/v1.3.2)。启动器下载的是最新服务端，已不支持这个客户端：请自行把 1.3.2 解压到 `server` 文件夹，并在启动器询问是否更新时选**否**。
- 1.2.4 及更早的启动器与 4.7.51 及之后的客户端不兼容。
- 最新版启动器不再支持 4.7 及更早的客户端。

## 首次设置

1. 从 [CyreneLauncher 最新发布](https://github.com/Mar7thDev/CyreneLauncher/releases/latest)下载 `cyrene-launcher.exe`，放在单独的文件夹里。启动器会在旁边存放服务端、补丁和下载文件夹。
2. 右键 `cyrene-launcher.exe`，选择**以管理员身份运行**。安装让游戏与本地服务端通信的证书需要管理员权限。如果杀毒软件报毒，请把启动器加入排除列表。
3. 如果启动器提示更新自身，请同意。
4. 点击**选择游戏文件**，选择游戏目录里的 `StarRail.exe`，不要选择官方的米哈游启动器。
5. 打开**设置**，确认**服务器**为**本地端测试服（默认）**。
6. 启动器询问是否下载本地服务端时，选择**是**。它会把最新的 [March7thHoney 发布版](https://github.com/Mar7thDev/March7thHoney/releases)下载到 `server` 文件夹。发布包已带资源缓存，无需其他设置。

## 注册账号

1. 点击**开始游戏**。启动器会先在单独的控制台窗口中启动服务端，再启动游戏。
2. 在游戏里输入任意账号和密码登录。本地服务端会在首次登录时自动创建账号，之后用同一组账号密码登录即可。

也可以在服务端运行时，用浏览器打开 <http://localhost:21000/login-platform/register.html> 注册。1.4.1 之前的服务端不会在登录时建号，需要先这样注册。如果注册页要求邮箱验证码，请关闭服务端控制台窗口，打开 `server\Config.json`，把 `RequireEmailCodeForRegistration` 设为 `false`，再重新开始游戏。

## 游玩

- 每次游玩都点击**开始游戏**。本地服务端未运行时，启动器会先启动它。
- 关闭游戏后，服务端仍在控制台窗口中运行，关闭该窗口即可停止。
- 账号和存档保存在 `server` 文件夹的 `Config\Database` 中。各服务器的账号和存档互不相通。
- 可以用[游戏内指令](In-Game-Commands-zh-CN)获取角色、光锥、遗器、材料和等级。

## 更新

启动器启动时会检查自身和本地服务端的新版本，安装前会先询问。服务端更新会替换程序文件，保留 `Config.json` 和 `Config\Database`。大版本更新前仍建议先备份 `server` 文件夹。

## 启动器的其他工具

- **语言**：切换游戏的文本和语音语言。
- **差异**：把 HDiff 或 LDiff 更新包应用到游戏客户端。
- 菜单中的**打开服务器文件夹**会打开本地服务端所在的文件夹。

## 连接其他服务器

要加入别人架设的服务器，打开**设置**，把**服务器**设为**自定义网址**，填入服主提供的地址，例如 `http://example.com:21000`。该服务器的账号与本地账号互不相通。服主请阅读[部署服务端](Deploying-a-Server-zh-CN)。

遇到问题请查看[常见问题](Troubleshooting-zh-CN)。
