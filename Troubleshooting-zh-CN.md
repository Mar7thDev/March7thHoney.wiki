[English](Troubleshooting) | 简体中文

## 启动器提示“March7thHoney 模式需要选择 StarRail.exe”

你选择的是官方启动器。请用菜单里的**更改游戏路径**，选择游戏目录中的 `StarRail.exe`。

## 客户端更新后游戏无法启动、立即退出或无法登录

请确认启动器和服务端都与客户端匹配。March7thHoney 1.4.0 只支持 4.8.51 客户端（`OSBETAWin4.8.51`），4.7.51 客户端要用 March7thHoney 1.3.2。1.2.4 及更早的启动器与 4.7.51 及之后的客户端不兼容，最新版启动器也不再支持 4.7 及更早的客户端。见[版本兼容性](Home-zh-CN#版本兼容性)。

## “本地端未就绪”

查看 March7thHoney 控制台窗口中的错误。常见原因是其他程序或另一个服务端实例已经占用了 21000 端口。

## 账号不存在

自动建号默认关闭。请在服务端运行时打开 <http://localhost:21000/login-platform/register.html> 注册，或在 `server\Config.json` 中把 `ServerOption.AutoCreateUser` 设为 `true` 后重启服务端。见[注册账号](Playing-with-CyreneLauncher-zh-CN#注册账号)。

## 每次登录都提示 -202“Invalid login data”

服务端缺少 `Config/Security/` 中的登录密钥。1.3.1 之前的部分服务端发布包有这个问题；请在启动器的**设置**中更新本地服务端，或安装最新发布版。

## 证书、权限或杀毒软件报错

请以管理员身份运行启动器，安装证书需要管理员权限。如果杀毒软件隔离了启动器或其文件，请恢复它们，并把启动器所在文件夹加入排除列表。

## 卡在场景或加载界面

- 向服务器联系人发送 `/scene reload`，或在玩家控制台中执行。
- 如果执行 `/scene unlockall` 后加载停在约 90%，执行 `/scene reset <楼层ID>`。
- 如果完全无法登录，可以在你离线时由管理员在管理后台执行 `/unstuck <UID>`，把你送回默认场景。

## 更新后表现异常

先查看服务端控制台和日志。问题仍然存在时，用新账号试一试以排除旧存档的影响，然后到 [Issues](https://github.com/Mar7thDev/March7thHoney/issues) 反馈，并附上客户端版本、启动器版本、服务端版本和服务端日志。社区支持在 [Discord](https://discord.gg/CyreneEchoes)。
