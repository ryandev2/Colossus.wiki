New to Colossus? Here is a guide to get you started.

## Creating a bot
1. Create a Discord bot application on the [Developer Portal](https://discord.com/developers/applications/).
2. Add a bot
3. Save the token
4. Add it to your server

## Prerequisites
* Java 17
* Project with Gradle/Maven
* An IDE (IntelliJ IDEA recommended)

## Installation
You can install Colossus inside of your project using a dependency manager, as seen below:

### Gradle
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.RyanLandDev:Colossus:VERSION'
}
```

### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.RyanLandDev</groupId>
    <artifactId>Colossus</artifactId>
    <version>VERSION</version>
</dependency>
```

## Starting your bot

Create a `ColossusBuilder` to set up your bot.  

Next, we should create two empty directories in our project: one for our configuration files and our database.  

The `ColossusBuilder` class contains methods to define all kinds of properties for your bot.
For now, we will only set a JSON database driver. You can change this later.
```java
Colossus bot = new ColossusBuilder("src/config") // the config directory
    .setDatabaseDriver(new JsonDatabaseDriver("src/database")) // the database directory
    .build();
bot.initialize(); // initialize the bot
```