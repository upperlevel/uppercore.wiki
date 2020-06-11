Uppercore's command-api has been thought in several layers that deal with what is called the "commands-tree".

# Class-based
The lowest level of the command-api you can use is what is also called the Class-based command-api.

It basically consists of two classes: the `Command` and the `NodeCommand`. A Command is a leaf of the tree while a NodeCommand is a node that permits the connection of two leaves and/or nodes.

Practically, for every command, you would need to extend the class Command. If this command is a node and should have children commands, you would need to extend the class NodeCommand. For example, if you want to create the following command:
```
/quake version
```

Let's first implement the version leaf by creating its class extending Command:
```java
public class VersionCommand extends Command {
    public VersionCommand() {
        super("version");
        
        description("Displays the version.");
        aliases("v");
    }

    @Override
    protected boolean onCall(CommandSender sender, Queue<String> args) {
        sender.sendMessage("Quakecraft 1.0");
    }
}
```

Now we create the root command also by creating its class, but extending NodeCommand:
```java
public class QuakeCommand extends NodeCommand {
    public QuakeCommand() {
        super("quake");
        
        description("Main commands of Quakecraft plugin.");
        aliases("q", "quak");

        append(new VersionCommand()); // The version command is child of quake.
    }
}
```

Now we have to register the quake command:
```java
CommandRegistry.register(new QuakeCommand());
```

Done, if you run the plugin you'll successfully see the /quake command. 

More, you'll also notice that there's a child command that has been automatically added to quake, which is the `HelpCommand`. This command is automatically added only on nodes and shows all of the sub-commands with their usage and description.

# Function-based
The other approach you can have with Uppercore's command-api, is using functions.

In this case, every class can be a container for commands but is required for the command-functions to be annotated with `@AsCommand`, like the following:
```java
public class QuakeCommands {
    @AsCommand(
        description = "Displays the version.",
        aliases = {"v"}
    )
    public void version(CommandSender sender) {
        sender.sendMessage("Quakecraft 1.0");
    }
}
```

To load the commands within a container:
```java
List<Command> commands = FunctionalCommand.load(new QuakeCommands());
```

List<Command> is just a list of the commands defined above! So you'll need to add them to a NodeCommand or register all of them as root:
```java
CommandRegistry.register(commands); // This will register only /version.

QuakeCommand cmd = new QuakeCommand();
cmd.append(commands);
CommandRegistry.register(cmd); // This will register /quake version, like above.
```

### Parameters

Command parameters are just function parameters! So if you have this command:
```
/quake create <arenaName>
```

All you have to do is create this function:
```java
@AsCommand(
    description = "Creates an arena.",
    sender = SenderType.PLAYER
)
public void create(Player player, String arenaName) {
    // Does something to create the arena...
    sender.sendMessage(ChatColor.GREEN + "Arena created!");
}
```

Note we have specified the `SenderType` because we want only players to be available to run this command.



