### Index:

* [Why so many scorboard types?](./Scoreboard-Types#why-so-many-scorboard-types?)
* [What changes in 1.13](./Scoreboard-Types#what-changes-in-1.13)
* [Scoreboard Types](./Scoreboard-Types#scoreboard-types)
  * [Long](./Scoreboard-Types#long)
  * [Lite](./Scoreboard-Types#lite)
  * [Static](./Scoreboard-Types#static)
  * [v1_13](./Scoreboard-Types#v1_13)

***
### Why so many scorboard types?

Let's start from the beginning. Since scoreboards were introduced into the game, they always had a lot of limitations to the lenght of lines. This due to the fact that Mojang hadn't thought that the community would have used scoreboards as we do today. Thus, to get around those limitations, UltimateScoreboards has 4 different scoreboard types, everyone with a different update method. Choose the one that best fits your needs!

### What changes in 1.13

Since 1.13, Mojang removed every limitation to lenght of lines. Hence, the [v1_13 scoreboard](./Scoreboard-Types#v1_13), which allows 1.13+ servers to run lighter and limitation-free scoreboards.  

> **On 1.13+ servers is really recommended to use only [v1_13 scoreboards](./Scoreboard-Types#v1_13)!**

## Scoreboard Types

### Long

| **Max title width** | **Max line width** | **Max lines amount** |
| :-------------: | :------------: | :--------------: |
| `32 characters (included color codes)` | `60-72 characters (72 without color codes)` | `15 + 1 (title)` |

> Compatible with every other plugin.

Due to the update method, every update will show up to the players with a delay of 2 tick (1/10 of a second).  
Keep that in mind while setting the scoreboard [`update-frequency`](./Scoreboard-Config#general-settings).

### Lite

| **Max title width** | **Max line width** | **Max lines amount** |
| :-----------------: | :----------------: | :------------------: |
| `32 characters (included color codes)` | `24-32 characters (32 without color codes)` | `15 + 1 (title)` |

> Compatible with every other plugin.

Lite scoreboards are lighter than Long scoreboard, but lines cannot be as long as long scoreboards' ones.  
Updates are shown instantly to the players.

### Static

| **Max title width** | **Max line width** | **Max lines amount** |
| :-----------------: | :----------------: | :------------------: |
| `32 characters (included color codes)` | `60-72 characters (72 without color codes)` | `15 + 1 (title)` |

> Compatible with every other plugin.

Static scoreboards show a fixed scoreboard to the player. This means that static scoreboards don't supports animations!  
Perfect for busy Hub servers, where lines won't usually change.

> Still supports placeholders.

### v1_13

_**Available only on 1.13+ server!!!**_

| **Max title width** | **Max line width** | **Max lines amount** |
| :-----------------: | :----------------: | :------------------: |
| `No limit` | `No limit` | `15 + 1 (title)` |

> Compatible with every other plugin.

v1_13 scoreboards are the lightest scoreboards of the plugin, and lines haven't a fixed maximum lenght.  
Updates are shown instantly to the players.