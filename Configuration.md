The UltimateScoreboard configuration is divided into two main parts:  
* [config.yml](./config.yml).
* scoreboards configs.

### config.yml

In the config.yml file you'll find all the basics options of the plugin.
For more information see the [config.yml page](./config.yml).

### Scoreboards configs

Scoreboard configs are placed in the scoreboards folder (plugins/UltimateScoreboards/scoreboards).
They consist in YAML files that will be loaded by the plugin.  
To create a new scoreboard you can either:
* Create a new YAML file (e.g. `myscoreboard.yml`) and fill it.
* Run `ul createscoreboard <scoreboardname>` (e.g. `ul createscoreboard myscoreboard.yml`).

For more information about the various sections of a scoreboard config see the [relative wiki page](./Scoreboard-Config-File).