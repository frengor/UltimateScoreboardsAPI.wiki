### UltimateScoreboards command

UltimateScoreboards comes with plenty of commands to handle the plugin behaviour.

Here's a list of every command:

| Command | Explanation | Usage |
| ------- | ------- | ------- |
| `/ultimatescoreboards help` | Prints a list of commands. | `/ultimatescoreboards help` |
| `/ultimatescoreboards info` | Prints some info about the plugin. | `/ultimatescoreboards info` |
| `/ultimatescoreboards reload` | Reloads the entire configuration or a scoreboard. | `/ultimatescoreboards reload [scoreboard]` |
| `/ultimatescoreboards show` | Shows a scoreboard to either yourself or another player. | `/ultimatescoreboards show <scoreboard> [player]` |
| `/ultimatescoreboards hide` | Hides the current scoreboard of a player" | `/ultimatescoreboards hide [player]` |
| `/ultimatescoreboards createscoreboard` | Creates a scoreboard from template. Add the -o option to override existing files. | `/ultimatescoreboards createscoreboard <scoreboardName> [-o]` |
| `/ultimatescoreboards regenerateexample` | Regenerates the default example scoreboard. Add the -o option to override existing files. | `/ultimatescoreboards regenerateexample [-o]` |
| `/ultimatescoreboards performancetest` | Shows a performance test (the one on the plugin SpigotMC page) to either yourself or another player. | `/ultimatescoreboards performancetest [player]` |

> For command usage syntax see the [relative wiki page](./Command-Parameters-Syntax).
> For permissions visit the [relative wiki page](./Permissions).

### Console only commands

The `/ultimatescoreboards dump` command can be done only by the console to print in a dump file the current state of the plugin. It is used for bug reports.