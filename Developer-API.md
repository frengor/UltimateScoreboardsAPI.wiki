**Welcome to the official UltimateScoreboards Developer API Wiki.**

UltimateScoreboards comes with an extensive and easy API to create and manage scoreboards.  
 
To see a complete usage guide check out the [API Usage](./API-Usage) page.

The **LATEST version** of the API is the `1.0`.

**Javadocs:** <https://us-docs.frengor.com> ([alternative link](https://frengor.github.io/UltimateScoreboardsAPI/))

## Start guide

* [Adding UltimateScoreboards to your project](./Developer-API#adding-ultimatescoreboards-to-your-project)
  * [Maven](./Developer-API#maven)
  * [Gradle](./Developer-API#gradle)
  * [Manually](./Developer-API#manually)
* [Getting an instance of the API](./Developer-API#getting-an-instance-of-the-api)
  * [Services Manager](./Developer-API#services-manager)
  * [Static Access](./Developer-API#static-access)
* [Example Usage](./Developer-API#example-usage)
  * [Create a line](./Developer-API#create-a-line)
  * [Create a scoreboard](./Developer-API#create-a-scoreboard)
***

### Adding UltimateScoreboards to your project

The API is published on [jitpack.io](https://jitpack.io/#frengor/UltimateScoreboards).

#### Maven

If you're using Maven add these lines to your POM file.

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```xml
</dependencies>
    <dependency>
        <groupId>com.github.frengor</groupId>
        <artifactId>UltimateScoreboards</artifactId>
        <version>1.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

#### Gradle

If you're using Gradle add these lines to your build script.

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```
```gradle
dependencies {
    compileOnly 'com.github.frengor:UltimateScoreboards:1.0'
}
```

#### Manually

Download the last API jar from <https://github.com/frengor/UltimateScoreboards/releases>.
Add it to the build path of your project.

***

### Getting an instance of the API

To get an instance of the API you need to use one of the next two method:

> Remember to add `depend: [UltimateScoreboards]` or `softdepend: [UltimateScoreboards]` to your **plugin.yml**.

#### Services Manager

```java
RegisteredServiceProvider<UltimateScoreboardsAPI> provider = Bukkit.getServicesManager().getRegistration(UltimateScoreboardsAPI.class);
if (provider != null) {
    UltimateScoreboardsAPI api = provider.getProvider();
}
```

#### Static Access

```java
// Returns null if the API hasn't been loaded yet
UltimateScoreboardsAPI api = UltimateScoreboardsAPI.getAPI();
```

***

### Example Usage

#### Create a line

```java
// Get the API instance
UltimateScoreboardsAPI api = UltimateScoreboardsAPI.getAPI();
// Create a text line
TextLine line = api.craftTextLine("This is a line");
```

#### Create a scoreboard

```java
// Get the API instance
UltimateScoreboardsAPI api = UltimateScoreboardsAPI.getAPI();
// Create title
Line title = api.craftTextLine("&eThis is the title");
// Create some lines
Line line1 = api.craftSlidingLine("Sliding!!!");
Line line2 = api.craftSlidingLine("Just another line", true);
// Create the scoreboard
Scoreboard scoreboard = api.craftLongScoreboard(title, Arrays.asList(line1, line2));
scoreboard.addViewer(aplayer);
```