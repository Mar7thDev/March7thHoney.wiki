English | [简体中文](In-Game-Commands-zh-CN)

March7thHoney has commands for getting characters, items and levels, and for fixing a stuck game. This page lists the ones players use most.

## Where to enter commands

- **In game**: open your friend list and chat with the server contact (named `HyacineLover` by default, signature "Type /help for a list of commands"). A message that starts with `/` runs as a command.
- **In a browser**: open the player console at <http://localhost:21000/player/index.html> and sign in with your game account. On another server, replace `localhost:21000` with that server's address.

Type `/help` for every command available to you, and `/help <command>` for the usage of one command.

## Common commands

| Command | What it does |
| --- | --- |
| `/help` | Lists the commands |
| `/giveall avatar r6 l80` | Gives every character at level 80 with Eidolon 6 |
| `/giveall lightcone r5 l80 x1` | Gives every Light Cone at level 80 with Superimposition 5 |
| `/giveall relic l15 x1` | Gives every relic at level 15 |
| `/giveall material x1000` | Gives 1000 of every stackable material |
| `/giveall unlock` | Unlocks chat bubbles, phone wallpapers and avatars |
| `/giveall skin` | Unlocks character outfits |
| `/give <ItemID> x<count>` | Gives one item |
| `/avatar level -1 80` | Sets every owned character to level 80 (`-1` means all owned characters) |
| `/avatar talent -1 10` | Sets every trace of every owned character to level 10 |
| `/avatar rank -1 6` | Sets every owned character to Eidolon 6 |
| `/setlevel 70` | Sets your Trailblaze Level |
| `/lineup heal` | Heals your team |
| `/lineup mp` | Adds Technique Points, two at a time |
| `/scene reload` | Reloads the current scene and returns you to its starting position |

Optional values in brackets: `r` is the Eidolon or Superimposition, `l` the level and `x` the count.

## Use with care

- `/unlockall mission` completes every mission and kicks you; you may get stuck in the tutorial when you log in again.
- `/unlockall tutorial` unlocks every tutorial and kicks you. Use it when the interface is stuck and you cannot act.
- `/scene unlockall` can make loading stop at about 90%. Use `/scene reset <floorId>` to recover; `/scene cur` shows the current floor.

## Permissions

By default every account may use every command (`ServerOption.DefaultPermissions` in `Config.json` is `["*"]`). A server shared with other players should restrict it; see [Deploying a server](Deploying-a-Server).
