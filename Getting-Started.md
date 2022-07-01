New to Colossus? Here is a guide to get you started.

## Creating a bot
1. Create a Discord bot application on the [Developer Portal](https://discord.com/developers/applications/).
2. Add a bot
3. Save the token
4. Add it to your server

## Installing Colossus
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
```maven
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