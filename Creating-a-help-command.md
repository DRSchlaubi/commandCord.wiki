To create a help command you have just to register the implementation for your wrapper with [`CommandManager#registerCommand(Command command)`](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/core/CommandManager.java#L62)

## Implementations
- [JDA](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/util/helpcommands/JDAHelpCommand.java)
- [Javacord](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/util/helpcommands/JavacordHelpCommand.java)
- [Discord4J](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/util/helpcommands/Discord4JHelpCommand.java)