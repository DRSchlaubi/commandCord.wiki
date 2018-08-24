## Adding the dependency
Before you start you need to add the library. You can found the releases [here](https://github.com/DRSchlaubi/commandCord/releases)
## Building a CommandManager
After that you need to build the CommandManager. You can find a tutorial [here](https://github.com/DRSchlaubi/commandCord/wiki/How-to-build-a-commandManager-(Builder-options))
## Create your first command
To create your first command you simply need to extend the [`Command`](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/handlers/Command.java) class in the class where the command is made.

After that you need to create a constructor and a run method this can look like this
```Java
public class TestCommand extends Command {

    public TestCommand() {
        super(new String[] {"ping"}, CommandType.GENERAL, Permissions.everyone(), "PONG!", "[]");
    }

    @Override
    public Result run(String[] strings, CommandEvent commandEvent) {
        return JDAResult(String.valueOf(jdaCommandEvent.getMessage().getJDA().getPing()));
    }

}
```
### If you are using the generic Command class you should cast the CommandEvent into an JDACommandEvent, JavacordCommandEvent or an Discord4JCommandEvent
To respond a message you need to return an [`Result`](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/result/Result.java)
if you extend the JDACommand, JavacordCommand or Discord4JCommand class, you could easily use the send() methods of the command's super class. But if you use the Command class you need to create a instance of the JDAResult, JavacordResult or Discord4JResult yourself


## The Result class and it's implementations
The Result class is basicly an object that let's commandCord save information about your message. A list of different implementations and constructors is below

| Method             | Wrapper   | Constructor                   | Command class                       |
|--------------------|-----------|-------------------------------|-------------------------------------|
| send(MessageEmbed) | JDA       | JDAResult(MessageEmbed)       | Embed                               |
| send(Message)      | JDA       | JDAResult(Message)            | Whatever the MessageBuilder defines |
| send(String)       | JDA       | JDAResult(String)             | Plain text message                  |
| send(EmbedBuilder) | JDA       | JDAResult(EmbedBuilder)       | Embed                               |
| send(String)       | Javacord  | JavacordResult(String)        | Plain text message                  |
| send(EmbedBuilder) | Javacord  | JavacordResult(EmbedBuilder)  | Embed                               |
| send(String)       | Discord4J | Discord4JResult(String)       | Plain text message                  |
| send(EmbedObject)  | Discord4J | Discord4JResult(EmbedObject)  | Embed                               |
| send(EmbedBuilder) | Discord4J | Discord4JResult(EmbedBuilder) | Embed                               |


## Subcomands
Sub commands are commands like `!ban permanent @User` so you can easily specify a different Usage, Permission, etc. that from the main command.
Sub commands can be created very similar to commands just extend the [`SubCommand`](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/handlers/SubCommand.java) class instead of command
Example sub command:
```Java
private class SubCommand extends me.schlaubi.commandcord.command.handlers.SubCommand {

        public SubCommand() {
            super(new String[] {"test"}, Permissions.everyone(), "USeLESS", "SUB COMMAND USAGE");
        }

        @Override
        public Result run(String[] strings, CommandEvent commandEvent) {
            return new JavacordResult("SUB COOMANNDDDD");
        }
    }
```
To register a sub command just add a registerSubCommand() call into the main command's constructor
```Java
public TestCommand() {
        super(new String[] {"ping"}, CommandType.GENERAL, Permissions.everyone(), "PONG!", "[]");
        registerSubCommand(new SubCommand());
    }
```
