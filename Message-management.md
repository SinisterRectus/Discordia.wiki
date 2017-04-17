Messages are a huge part of the Discord API. Being able to interact with and construct them is essential to proper bot creation. For general information regarding properties and methods, see the [[Message]] page.

## Events
Discordia has 9 events that correspond to messages:
  - `messageCreate`
  - `messageUpdate`
  - `messageDelete`
  - `messageUpdateUncached`
  - `messageDeleteUncached`
  - `reactionAdd`
  - `reactionRemove`
  - `reactionAddUncached`
  - `reactionRemoveUncached`.

Visit the [[events]] page for more information.

## Caching and Querying Messages
By default, Discordia caches up to 100 messages per channel.

- If you want to access cached messages, use the standard cache properties and methods. Visit the [[object caching]] page for more information.

- Note that bot accounts can access any channel message by ID, as long as it has permissions to do so. `TextChannel:getMessage(id)` will use an HTTP request if the message is not found in cache. `TextChannel:getMessage("id", id)` can be used to prevent the HTTP request attempt.

- If you want to populate a channel's message cache, call `TextChannel:loadMessages(limit)` where `limit` is a number 1 to 100 (default = 50). This will load the most recent messages for the channel, and is useful on startup when the caches are empty.

- If you want to iterate over messages via HTTP, use `TextChannel:getMessageHistory(limit)` and related methods.

- If you want to iterate over pinned messages via HTTP, use `TextChannel:getPinnedMessages()` or `TextChannel.pinnedMessages`.

- If you want to bulk delete messages, use `GuildTextChannel:bulkDelete(limit)` and related methods. Note that this returns an iterator for the deleted messages.

## Sending Messsages
Messages can be sent to different destinations by two different methods. The destination can be either a [[PrivateChannel]], [[GuildTextChannel]], [[User]], or [[Member]] instance.

### Simple message formatting
```lua
channel:sendMessage("Hello!")
```
This is used when you just want to send a simple string to a channel. Remember that `sendMessage` returns a `Message` object when successful, or `nil` when it is not.

### Advanced message formatting

You can also use a table to format your outgoing message. Acceptable fields are: `content`, `tts`, `nonce`, `embed`, `file`, `filename`, `files`, and `mentions`. A message *must* have either `content` or `embed` or `file` or `files` to be valid.

- **content** must be a Lua string. Due to limitations in unicode handling, characters outside of the printable range of ASCII characters may prevent a message from being sent.
  ```lua
  channel:sendMessage {
    content = "Hello!"
  }
  ```

- **tts** is a boolean indicating whether the message is interpreted as TTS. You must have appropriate permissions to send these messages and other users must have them enabled to hear them.
  ```lua
  channel:sendMessage {
    content = "Hello!",
    tts = true
  }
  ```

- **nonce** is a custom value used to identify a message. Use of this property is not recommended.
  ```lua
  channel:sendMessage {
    content = "Hello!",
    nonce = 1234
  }
  ```

- **embed** is a Lua table that produces a rich-formatted message. It must match the object outlined by the [[official Discord docs|https://discordapp.com/developers/docs/resources/channel#DOC_CHANNEL/embed-object]] (including snake_case formatting). A `content` field is not required if `embed` is sent.
  ```lua
  channel:sendMessage {
    embed = {
      title = "This is an embed!",
      fields = {
        {name = "Field 1", value = "Some information", inline = true},
        {name = "Field 2", value = "More information", inline = true},
      },
      color = discordia.Color(114, 137, 218).value,
      timestamp = os.date('!%Y-%m-%dT%H:%M:%S')
    }
  }
  ```
  Note that `color` must be an integer and `timestamp` must be a string formatted as shown.

- **file** is a relative or full path to a file to upload with the message, or, a table with the filename and raw file content as a string:
  ```lua
  channel:sendMessage {
    file = "lolcat.jpg",
  }
  ```
  ```lua
  channel:sendMessage {
    file = {"document.txt", "This is a text document."}
  }
 ```

- **files** is an array of files to upload with the message:
  ```lua
  channel:sendMessage {
    files = {
	  "lolcat.jpg",
	  "document.txt",
	  {"other.txt", "This is a multi-file upload."}
    }
  }
  ```

- **filename** can be used to give files a custom name. It will do nothing if a file is not attached.
  ```lua
  channel:sendMessage {
	file = "123456.txt",
	filename = "document.txt"
  }
  ```

- **mentions** is either a mentionable object or a table of mentionable objects that will automatically be inserted as mentions at the front of the message:
  ```lua
  channel:sendMessage {
    content = "Hello!",
    mentions = message.author,
  }
  ```
  ```lua
  channel:sendMessage {
    content = "Hello!",
    mentions = {message.author, client.owner},
  }
  ```

## Editing Messages
Discordia applications can edit the content and embeds of their own messages. This is done by either directly setting the properties of a message object or with a mutator method:
```lua
message.content = "goodbye!"
message.embed = {
  description = "edited!",
  color = discordia.Color("#FFFFFF")
}
```
```lua
message:setContent("goodbye!")
message:setEmbed {
  description = "edited"
  color = discordia.Color("#FFFFFF")
}
```

## Reactions
You can use Discordia to add and remove reactions to and from messages (assuming that your account has permissions to do so). For custom emojis, you must use an emoji object. For standard unicode emojis, you can use either a unicode character or unicode string:

```lua
local emoji = guild:getEmoji("name", "lua")
message:addReaction(emoji)
message:addReaction("👌")
message:removeReaction("\240\159\145\140")
```
