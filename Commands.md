### UltimateScoreboards command

UltimateScoreboards comes with plenty of commands to handle the plugin behaviour.

Here's a list of every command:

| Command | Explanation |
| ------- | ------- |
| `/ultimatescoreboards help` | Prints a list of commands. |
| `/ultimatescoreboards info` | Prints some info about the plugin. |
| `/ultimatescoreboards reload [scoreboard]` | Reloads the entire configuration or a scoreboard. |
| `/ultimatescoreboards show <scoreboard> [player]` | Shows a scoreboard to either yourself or another player. |
| `/ultimatescoreboards hide [player]` | Hides the current scoreboard of either yourself or another player" |
| `/ultimatescoreboards createscoreboard <scoreboardName> [-o]` | Creates a scoreboard from template. Add the -o option to override existing files. |
| `/ultimatescoreboards regenerateexample [-o]` | Regenerates the default example scoreboard. Add the -o option to override existing files. |
| `/ultimatescoreboards performancetest [player]` | Shows a performance test (the one on the plugin SpigotMC page) to either yourself or another player. |

> For command usage syntax see the [relative wiki page](./Command-Parameters-Syntax).  
> For permissions visit the [relative wiki page](./Permissions).

### Console only commands

The `/ultimatescoreboards dump` command can be done only by the console to print in a dump file the current state of the plugin. It is used for bug reports.

### Aliases

Instead of `ultimatescoreboards` you can also use either `ul` or `ulsd`.  
**Example:** `/ul info`