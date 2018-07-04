## Registering listeners
You can register listeners with the [EventManager#registerListener()](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/event/EventManager.java#L15) method
```Java
commandManager.getEventManager().registerListener(new EventListener());
```
## Event list
* [CommandExecutedEvent](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/event/events/CommandExecutedEvent.java) - Will be called whenever a command got executed successfully
* [CommandFailedEvent](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/event/events/CommandFailedEvent.java) - Will be called whenever a command throws an exception
* [NoPermissionEvent](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/event/events/NoPermissionEvent.java) - Will be called whenever an user has no permission to execute a command

## [Example Listener](https://github.com/DRSchlaubi/commandCord/blob/master/commandcord.examples/src/main/java/me/schlaubi/commandcord/examples/jda/EventListener.java)
```Java
package me.schlaubi.commandcord.examples.jda;

import me.schlaubi.commandcord.command.handlers.JDACommandHandler;
import me.schlaubi.commandcord.event.EventAdapter;
import me.schlaubi.commandcord.event.events.CommandExecutedEvent;
import me.schlaubi.commandcord.event.events.CommandFailedEvent;
import me.schlaubi.commandcord.event.events.NoPermissionEvent;
import net.dv8tion.jda.core.EmbedBuilder;

import java.awt.*;

/**
 * @author Schlaubi / Michael Rittmeister
 */

public class EventListener extends EventAdapter {

    /* Command logging */
    @Override
    public void onCommandExecution(CommandExecutedEvent event) {
        JDACommandHandler.CommandInvocation invocation = (JDACommandHandler.CommandInvocation) event.getInvocation();
        System.out.println("Command " + event.getHandler().getAliases()[0] + " got executed by " + invocation.getMember().getAsMention());
    }

    /* Exception handling */
    @Override
    public void onCommandFail(CommandFailedEvent event) {
        JDACommandHandler.CommandInvocation invocation = (JDACommandHandler.CommandInvocation) event.getInvocation();
        EmbedBuilder builder = new EmbedBuilder()
                .setColor(Color.red)
                .setTitle("An unknown error occurred while parsing command!")
                .setDescription("" +
                        "`" + event.getException().getClass().getCanonicalName() + ": " + event.getException().getMessage() + "`");

        invocation.getChannel().sendMessage(builder.build()).queue();
        event.getException().printStackTrace();
    }

    /* Permission handling */
    @Override
    public void onPermissionViolation(NoPermissionEvent event) {
        JDACommandHandler.CommandInvocation invocation = (JDACommandHandler.CommandInvocation) event.getInvocation();
        EmbedBuilder builder = new EmbedBuilder()
                .setColor(Color.red)
                .setTitle("No permission!")
                .setDescription("" +
                        "You don't have enough permissions to run this command");

        invocation.getChannel().sendMessage(builder.build()).queue();
    }





}
```