## *extends [[Snowflake]]*

Represents a single user of Discord, either a human or a bot, outside of any
specific guild's context.

## Methods

### `string` getAvatarURL([size, ext])
- size: number
- ext: string

Returns a URL that can be used to view the user's full avatar. If provided, the
size must be a power of 2 while the extension must be a valid image format. If
the user does not have a custom avatar, the default URL is returned.

### `string` getDefaultAvatarURL([size])
- size: number

Returns a URL that can be used to view the user's default avatar.

### `PrivateChannel` getPrivateChannel()
Returns a private channel that can be used to communicate with the user. If the
channel is not cached an HTTP request is made to open one.

### `Message` send(content)
- content: string|table

Equivalent to `User:getPrivateChannel():send(content)`

## Properties

### `boolean` bot
Whether this user is a bot.

### `string` name
Equivalent to `User.username`.

### `string` username
The name of the user. This should be between 2 and 32 characters in length.

### `string` discriminator
The discriminator of the user. This is a 4-digit string that is used to
discriminate the user from other users with the same username.

### `string` fullname
The user's username and discriminator concatenated by an `#`.

### `string|nil` avatar
The hash for the user's custom avatar, if one is set.

### `number` defaultAvatar
The user's default avatar. See the `defaultAvatar` enumeration for a
human-readable representation.

### `string` avatarURL
Equivalent to the result of calling `User:getAvatarURL()`.

### `string` defaultAvatarURL
Equivalent to the result of calling `User:getDefaultAvatarURL()`.

### `string` mentionString
A string that, when included in a message content, may resolve as user
notification in the official Discord client.

### `FilteredIterable` mutualGuilds
A iterable cache of all guilds where this user shares a membership with the
current user. The guild must be cached on the current client and the user's
member object must be cached in that guild in order for it to appear here.
