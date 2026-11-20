[English](In-Game-Commands) | 简体中文

March7thHoney 提供用于获取角色、物品和等级，以及处理游戏卡住问题的指令。本页列出玩家最常用的指令。

## 在哪里输入指令

- **游戏内**：打开好友列表，与服务器联系人聊天（默认名为 `HyacineLover`，签名为“Type /help for a list of commands”）。以 `/` 开头的消息会作为指令执行。
- **浏览器**：打开玩家控制台 <http://localhost:21000/player/index.html>，用游戏账号登录。其他服务器请把 `localhost:21000` 换成该服务器的地址。

输入 `/help` 查看你可用的所有指令，输入 `/help <指令>` 查看某条指令的用法。

## 常用指令

| 指令 | 作用 |
| --- | --- |
| `/help` | 列出指令 |
| `/giveall avatar r6 l80` | 获得全部角色，80 级、6 星魂 |
| `/giveall lightcone r5 l80 x1` | 获得全部光锥，80 级、5 叠影 |
| `/giveall relic l15 x1` | 获得全部遗器，15 级 |
| `/giveall material x1000` | 每种可堆叠材料各获得 1000 个 |
| `/giveall unlock` | 解锁聊天气泡、手机壁纸和头像 |
| `/giveall skin` | 解锁角色外观 |
| `/give <物品ID> x<数量>` | 获得指定物品 |
| `/avatar level -1 80` | 把所有已拥有角色设为 80 级（`-1` 表示所有已拥有角色） |
| `/avatar talent -1 10` | 把所有已拥有角色的全部行迹设为 10 级 |
| `/avatar rank -1 6` | 把所有已拥有角色设为 6 星魂 |
| `/setlevel 70` | 设置开拓等级 |
| `/lineup heal` | 治疗队伍 |
| `/lineup mp` | 增加秘技点，每次两点 |
| `/scene reload` | 重新加载当前场景并回到起始位置 |

可选参数：`r` 为星魂或叠影，`l` 为等级，`x` 为数量。

## 谨慎使用

- `/unlockall mission` 会完成全部任务并把你踢下线，重新登录后可能卡在新手教程。
- `/unlockall tutorial` 会解锁全部教程并把你踢下线。适用于界面卡住、无法操作的情况。
- `/scene unlockall` 可能导致加载停在约 90%。用 `/scene reset <楼层ID>` 恢复；`/scene cur` 可查看当前楼层。

## 权限

默认所有账号都能使用全部指令（`Config.json` 中的 `ServerOption.DefaultPermissions` 为 `["*"]`）。与其他玩家共用的服务器应当加以限制，见[部署服务端](Deploying-a-Server-zh-CN)。
