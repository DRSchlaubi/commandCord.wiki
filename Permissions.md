# Permissions

There are 5 different types of [Permissions](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java)

## Permission type list
* [Permissions#everyone()](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java#L41) - All users can execute the command
* [Permissions#authorOnly()](https://github.com/DRSchlaubi/commandCord/blob/dc63e03494ca47b0263c51b5d35aa87a49bb1485/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java#L45) - Only bot authors can execute the command
* [Permissions#guildOwnerOnly()](https://github.com/DRSchlaubi/commandCord/blob/dc63e03494ca47b0263c51b5d35aa87a49bb1485/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java#L49) - Only the guild owner can execute the command
* [Permissions#node(String node)](https://github.com/DRSchlaubi/commandCord/blob/dc63e03494ca47b0263c51b5d35aa87a49bb1485/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java#L53) - Only users who has the specified node can execute the command
* [Permissions#level(int level)](https://github.com/DRSchlaubi/commandCord/blob/dc63e03494ca47b0263c51b5d35aa87a49bb1485/src/main/java/me/schlaubi/commandcord/command/permission/Permissions.java#L57) - Only users who has at least the specified perm level can execute the command

## Create an [PermissionsProvider](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/command/permission/PermissionProvider.java)

To use the permission feature you have to create a PermissionProvider

### The Member object

The Member objects is used to get the guildId and the userId of the user

```Java
member.getGuildId();
member.getUserId();
```

### Example permission provider
You should define a message for each Permission type you use which get's the permissions from you permission storage(e.g an MySQL DB)
```Java
package me.schlaubi.commandcord.examples.providers;

import me.schlaubi.commandcord.command.permission.Member;
import me.schlaubi.commandcord.examples.jda.Main;

import java.util.Arrays;

/**
 * @author Schlaubi / Michael Rittmeister
 */

public class PermissionProvider implements me.schlaubi.commandcord.command.permission.PermissionProvider {

    /* This class file provides the permission of users */

    @Override
    public boolean isGuildOwner(Member member) {
        return false;
    }

    @Override
    public boolean isBotAuthor(Member member) {
        return Arrays.asList(Main.AUHTORS).contains(member.getUserId());
    }

    @Override
    public boolean hasPermissionNode(Member member, String permissionNode) {
        return true;
    }

    @Override
    public boolean hasPermissionLevel(Member member, int i) {
        return false;
    }
}

