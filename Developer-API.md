**Welcome to the official UltimateScoreboards Developer API Wiki.**

UltimateScoreboards comes with an extensive and easy API to create and manage scoreboards.  
 
To see a complete usage guide check out the [Usage](./Usage) page.

The LATEST version of the API is the `1.0`.  
Javadocs: <https://us-docs.frengor.com> ([alternative link](https://frengor.github.io/UltimateScoreboardsAPI/))

## Start guide

* [Adding UltimateScoreboards to your project](./Developer-API#adding-ultimatescoreboards-to-your-project)
  * [Maven](./Developer-API#maven)
  * [Gradle](./Developer-API#gradle)
  * [Manual](./Developer-API#manual)
* [Getting an instance of the API](./Developer-API#getting-an-instance-of-the-api)

***

### Adding UltimateScoreboards to your project

The API is published on [jitpack.io](./https://jitpack.io/#frengor/UltimateScoreboards)

#### Maven

If you're using Maven add these lines to your POM.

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

#### Manual

Download the API jar at <https://github.com/frengor/UltimateScoreboards/releases>.
Add it to the build path of your project.

### Getting an instance of the API

Docs: [https://frengor.github.io/UltimateScoreboardsAPI/](https://frengor.github.io/UltimateScoreboardsAPI/)  
Docs new link: [https://us-docs.frengor.com](https://us-docs.frengor.com)