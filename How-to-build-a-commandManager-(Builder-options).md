An example usage of the [`CommandManagerBuilder`](https://github.com/DRSchlaubi/commandCord/blob/master/src/main/java/me/schlaubi/commandcord/core/CommandManagerBuilder.java) can be found [here](https://github.com/DRSchlaubi/commandCord/blob/master/examples/src/main/java/me/schlaubi/commandcord/examples/jda/Main.java#L32)

| Method        | Description   |  Object type | Optional |
| ------------- |:-------------:| ------------:|----------:|
| setPermissionProvider()     | Defines the provider for user permissions | [PermissionProvider](https://github.com/DRSchlaubi/commandCord/wiki/Permissions)       | No 
| setPrefixProvider()     | Defines the provider for guildspecific prefixes | [PrefixProvider](https://github.com/DRSchlaubi/commandCord/wiki/Custom-prefixes,-Blacklists-and-PreChecks)       | Only when guild prefixes are disabled |
| setDefaultPrefix()     | Defines the default prefix| String      | No |
| setApi()     | Defines the Discord API wrapper | Object (Supported: JDA,IDiscordClient, DiscordAPI)     | No
| enableGuildPrefixes() | Enables guild specific prefixes     |    boolean        | Yes |
| setBeforeTasksHanlder() | Defines before command parsing executed Tasks     |    [BeforeTasks](https://github.com/DRSchlaubi/commandCord/wiki/Custom-prefixes,-Blacklists-and-PreChecks)| Yes |
| enableBlacklist() | Enables blacklist support | boolean | Yes |
| setBlackListProvider() | Defines the provider for channel blacklisting | [BlackListProvider](https://github.com/DRSchlaubi/commandCord/wiki/Custom-prefixes,-Blacklists-and-PreChecks) | Only when blacklist is disabled |
| authorIsAdmin() | Defines if botowner can execute every command und every guild | boolean | Yes|
| deleteInvokeMessages() | Defines if user message should be deleted after a command got parsed | boolean | Yes|
| deleteCommandMessages() | Defines the time after that the bot's command response should get deleted | Integer | Yes |
| enableMultiThreading() | Run every command in a new Thread | boolean | No |
| enableTyping() | Enables the ... is typing in front of every command | boolean | no


