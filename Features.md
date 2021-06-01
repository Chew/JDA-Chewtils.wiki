A list of features exclusive to the fork:

## Menu.Builder().getItems() method 

Returns a list of items in a menu builder. Useful for figuring out if the list is empty or not.

## Missing perm message customizability in Command

The "missing perm" message can be customized, mostly. 

## Proper wording in the default error message

A lot of phrases are unnecessarily capitalized or misworded. Here are the changes:
```
Voice Channel -> voice channel
Guild -> server
Channel -> channel
Direct messages -> direct messages
```

## Fixes [JDA-Applications/JDA-Utilities#114](https://github.com/JDA-Applications/JDA-Utilities/issues/114)

Quite a tiny change, but a fix nonetheless.

## Implements [JDA-Applications/JDA-Utilities#104](https://github.com/JDA-Applications/JDA-Utilities/pull/104)

Adds EmbedPaginator to Menu. Check the PR for more details.

## Check User perms before Bot perms in Command

When you specify this.userPermissions and this.botPermissions in a Command, originally the bot perm would be checked first before the user permission.
Personally, it should let the user know that first, they need the perm before even attempting the command, so this logic was moved first.

## Multi-Prefix Support

Adds method `setPrefixes` to `CommandClientBuilder` which accepts a `String[]` of prefixes, in case you need more than 2. You should really never be needing more than 2, but in some cases, you might.

This also adds `getPrefix()` method to `Command`. This returns whatever prefix was used to execute the command.

## PrefixFunction Method in CommandClientBuilder

Adds `setPrefixFunction` to `CommandClientBuilder` which accepts a Function (aka lambda) as a valid prefix.

This is notably useful for per-server or per-channel prefixes, anything that depends on a specific variable.

For example, to implement a per-server prefix, you could do something like:
```java
client.setPrefixFunction(event -> {
    if (event.isFromGuild()) {
        // Get server prefix, as long as it's cached.
        return ServerSettings.getServerIfCached(event.getGuild().getId()).getPrefix();
    }
    return null;
});
```
(from [Chewbotcca](https://github.com/Chewbotcca/Discord/blob/7a9a47a6991d0778dcd83a7970723f88f8320c49/src/main/java/pw/chew/chewbotcca/Main.java#L76-L82))

`event` is the MessageReceivedEvent, so you may use any functions from there as needed.

## Ignore Cooldown if Owner

Owners should bypass cool down. No reason they should be subjected to their own torture!

If you for whatever reason want you, the owner, to respect your own cooldowns, just do it manually or something. If you're just testing, use an alt, or unset your owner status.

## setCommandPreProcessFunction Method in CommandClientBuilder

Adds `setCommandPreProcessFunction` to `CommandClientBuilder` which accepts a Function (aka lambda) to cancel command execution if needed.

This is useful for something like swear filters, where if you don't want the command to execute, you can put your swear handler code in the function, and prevent any commands from executing.

For example, to implement a per-server prefix, you could do something like:
```java
client.setCommandPreProcessFunction(event -> {
    if (SwearHandler.filteredMessages.contains(event.getMessage().getIdLong())) {
        return false;
    }
    return true;
});
```
(from [GeyserDiscordBot](https://github.com/GeyserMC/GeyserDiscordBot))

`event` is the MessageReceivedEvent, so you may use any functions from there as needed.
