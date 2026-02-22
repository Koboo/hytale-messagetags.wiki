# Chat formatting with LuckPerms

This example listener uses MessageTags and LuckPerms to change the chat formatting.

```java
public class ChatFormatListener implements PlayerChatEvent.Formatter {

    // The chat format we want to use.
    private static final String CHAT_FORMAT = "<prefix><username><suffix>: <message>";

    // LuckPerms PlayerAdapter to resolve player data "prefix" and "suffix"
    private final PlayerAdapter<PlayerRef> playerAdapter;

   // Get the adapter and register the listener
    public ChatFormatListener(JavaPlugin plugin) {
        playerAdapter = LuckPermsProvider.get().getPlayerAdapter(PlayerRef.class);
        plugin.getEventRegistry()
            .registerGlobal(PlayerChatEvent.class, e -> e.setFormatter(this));
    }

    // Method to get the data of the player from luckperms
    private CachedMetaData getChatData(PlayerRef playerRef) {
        try {
            return playerAdapter.getMetaData(playerRef);
        } catch (IllegalStateException e) {
            // not loaded
            return null;
        }
    }

    @Nonnull
    @Override
    public Message format(@Nonnull PlayerRef playerRef, @Nonnull String chatMessage) {
        // Check if we can get any data from luckperms about the player
        CachedMetaData chatData = getChatData(playerRef);
        if (chatData == null) {
            return Message.raw(playerRef.getUsername() + chatMessage);
        }
        String username = playerRef.getUsername();
        String prefix = chatData.getPrefix();
        String suffix = chatData.getSuffix();

        // Return the parsed message
        return MessageTags.parse(CHAT_FORMAT,
            // "prefix" could contain tags, so it's "parseable"
            TagPlaceholder.parse("prefix", prefix),
            // "suffix" could contain tags, so it's "parseable"
            TagPlaceholder.parse("suffix", suffix),
            // "username" can't contain any tags, so it's raw text
            TagPlaceholder.raw("username", username),
            // "chatMessage" could contain tags, but we don't want users to be able to use tags in their messages.
            TagPlaceholder.raw("message", chatMessage)
        );
    }
}
```