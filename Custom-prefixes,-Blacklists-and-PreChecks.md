# Custom prefixes, Blacklists and PreChecks
Custom prefixes, Blacklists and PreChecks doe operate all in the same way
First of all you have to create the interface
### When PreChecks are executed
PreChecks are executed before an command gets parsed
```Java
public class Providers implements BeforeTasks, PrefixProvider, BlackListProvider {

    @Override
    public boolean run(String message, String guildId, String textChannelId, String messageId) {
        if(isPermitted)
            return true;
        else
            return false;
    }

    @Override
    public String getPrefix(String guildId){
        return "prefix from guilid";
    }
    
    @Override
    public boolean isBlackisted(String textChannelId){
        return blacklistedChannels.contains(textChannelId);
    }
}
```