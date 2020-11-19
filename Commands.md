### UltimateScoreboards command

UltimateScoreboards has only one command, which is `ultimatescoreboards`.

**Command syntax:** `/ultimatescoreboards <subcommand> ...`

List of every subcommand:

| Subcommand | Explanation | Usage |
| ------- | ------- | ------- |
| `help` | Prints a list of commands. | `/ultimatescoreboards help` |
| `info` | Prints some info about the plugin. | `/ultimatescoreboards info` |
| `reload` | Reloads the entire configuration or a scoreboard. | `/ultimatescoreboards reload [scoreboard]` |
| `show` | Shows a scoreboard to either yourself or another player. | `/ultimatescoreboards show <scoreboard> [player]` |
| `hide` | Hides the current scoreboard of a player" | `/ultimatescoreboards hide [player]` |
| `createscoreboard` | Creates a scoreboard from template. Add the -o option to override existing files. | `/ultimatescoreboards createscoreboard <scoreboardName> [-o]` |
| `regenerateexample` | Regenerates the default example scoreboard. Add the -o option to override existing files. | `/ultimatescoreboards regenerateexample [-o]` |
| `performancetest` | Shows a performance test (the one on the plugin SpigotMC page) to either yourself or another player. | `/ultimatescoreboards performancetest [player]` |

> For command syntax see the [relative wiki page](./Command-Parameters-Syntax).

### Console only commands

The `/ultimatescoreboards dump` command can be done only by the console to print in a dump file the current state of the plugin. It is used for bug reports.