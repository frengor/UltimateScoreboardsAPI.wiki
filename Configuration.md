The UltimateScoreboard configuration is divided into two main parts:  
* The [config.yml](./config.yml).
* The scoreboards folder.

### config.yml

In the config.yml file you'll find all the basics options of the plugin.
For more information see the [config.yml page](./config.yml).

### Scoreboards folder

The scoreboard folder (plugins/UltimateScoreboards/scoreboards) contains a list of YAML files, which are the various scoreboards that will be loaded by the plugin.  
To create a new scoreboard you can:
* Create a new YAML file (e.g. `myscoreboard.yml`) and fill it.
* Run `ul createscoreboard <scoreboardname>` (e.g. `ul createscoreboard myscoreboard.yml`).

For more information about the various sections of a scoreboard config file see the [relative wiki page](./Scoreboard-Config-File).