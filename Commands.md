This guide will show you how to create commands.

# Table of Contents
- [Creating a command](#creating-a-command)

## Creating a command

1. Make a subclass of `BaseCommand`
2. Annotate the class with `CommandBuilder` and set its properties
```java
// PingCommand.java
@CommandBuilder(
        name = "ping",
        description = "Pong!"
)
public class PingCommand extends BaseCommand {

}
```
3. Implement a command execution interface:
    - `MessageCommand` - if this command is a message command
    - `SlashCommand` - if this command is a slash command
    - `CombinedCommand` - if this command is both a message and slash command.
Instead of implementing this, you could also implement both of the other interfaces.  

In this example we will create a combined command.
```java
// PingCommand.java
@CommandBuilder(
        name = "ping",
        description = "Pong!"
)
public class PingCommand extends BaseCommand implements CombinedCommand {

}
```
4. Next, implement the abstract methods
```java
// PingCommand.java
@CommandBuilder(
    name = "ping",
    description = "Pong!"
)
public class PingCommand extends BaseCommand implements CombinedCommand {
    @Override
    public ArgumentSet getArguments() {
        return null; // this command will have no arguments, so we will return null
    }

    @Override
    public void execute(CommandEvent event) throws CommandException {
        // code to run when the command is executed
        event.reply("Pong!");
    }
}
```
5. Congratulations! You've created your first command.

However, we're not done yet: we still have to register our command.  
This can be done in our ColossusBuilder using the `registerCategories` method. We will create a category for our command as well.
```java
// Main.java
Colossus bot = new ColossusBuilder("src/config")
    .registerCategories(
        new Category("Awesome", "All awesome commands.", "🌟",
            new PingCommand()
        )
    )
    .build();
bot.initialize(); // initialize the bot
```

That's it!