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

## Caching
By default, only the most recent 100 messages per channel are cached. Messages can be accessed with cache or HTTP properties and methods. Visit the [[object caching]] page for more information.

## Sending Messsages
Messages can be sent to different destinations by two different methods. The destination can be either a [[PrivateChannel]], [[GuildTextChannel]], [[User]], or [[Member]] instance.

### Simple message formatting
```lua
channel:sendMessage("Hello!")
```
This is used when you just want to send a simple string to a channel. 

### Advanced message formatting

You can also use a table to format your outgoing message. Acceptable fields are: `content`, `tts`, `nonce`, `embed`, `file`, and `filename`. A message *must* have either `content` or `embed` or `file` to be valid.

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

- **file** is a relative or full path to a file to upload with the message. Simple URLs are also supported; Discordia will attempt to download the file to memory and re-upload it with the message.
  ```lua
  channel:sendMessage {
    file = "lolcat.jpg",
  }
  ```

- **filename** can be used to give files a custom name. It will do nothing if a file is not attached.
  ```lua
  channel:sendMessage {
    file = "123456.txt",
    filename = "document.txt"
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
```