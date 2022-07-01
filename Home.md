# Colossus

Colossus is a Discord bot framework for the library [JDA](https://github.com/DV8FromTheWorld/JDA).
Colossus requires Java 17.

## Example Command
```java
@CommandBuilder(
        name = "deletechannel",
        description = "Deletes a channel"
)
public class DeleteChannelCommand extends UtilityCommand implements SlashCommand {

    @Override
    public ArgumentSet getArguments() {
        return new ArgumentSet().addArguments(
            new GuildChannelArgument()
                .id("channel")
                .description("The channel to delete")
        );
    }

    @Override
    public void run(SlashEvent event) throws CommandException {
        GuildChannel channel = event.getArgument("channel");
        channel.delete().queue();

        PresetBuilder message = new PresetBuilder()
            .setTitle("Channel Deleted")
            .setDescription("The channel #" + channel.getName() + " has been successfully deleted.");
        event.reply(message);
    }
}
```

## Getting Started
To get started, you should follow the [Getting Started](e) guide and look at the other guides.
For support using the framework, you can join our [Discord server](https://discord.gg/j7fmJYxPKf).