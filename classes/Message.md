## *extends [[Snowflake]]*

Represents a text message sent in a Discord text channel. Messages can contain
simple content strings, rich embeds, attachments, or reactions.

## Methods

### `boolean` setContent(content)
- content: string

Sets the message's content. The message must be authored by the current user
(ie: you cannot change the content of messages sent by other users). The content
must be from 1 to 2000 characters in length.

### `boolean` setEmbed(embed)
- embed: table
Sets the message's embed. The message must be authored by the current user.
(ie: you cannot change the embed of messages sent by other users).

### `boolean` pin()
Pins the message in the channel.

### `boolean` unpin()
Unpins the message in the channel.

### `boolean` addReaction(emoji)
- emoji: Emoji Resolveable

Adds a reaction to the message. Note that this does not return the new reaction
object; wait for the `reactionAdd` event instead.

### `boolean` removeReaction(emoji[, id])
- emoji Emoji Resolveable
- id: User ID Resolveable

Removes a reaction from the message. Note that this does not return the old
reaction object; wait for the `reactionAdd` event instead. If no user is
indicated, then this will remove the current user's reaction.

### `boolean` clearReactions()
Removes all reactions from the message.

### `boolean` delete()
Permanently deletes the message. This cannot be undone!

### `Message` reply(content)
- content: string|table

Equivalent to `Message.channel:send(content)`.

## Properties

### `Cache` reactions
An iterable cache of all reactions that exist for this message.

### `ArrayIterable` mentionedUsers
An iterable array of all users that are mentioned in this message.  Object order
is not guaranteed.

### `ArrayIterable` mentionedRoles
An iterable array of known roles that are mentioned in this message, excluding
the default everyone role. The message must be in a guild text channel and the
roles must be cached in that channel's guild for them to appear here. Object
order is not guaranteed.

### `ArrayIterable` mentionedChannels
An iterable array of all known channels that are mentioned in this message. If
the client does not have the channel cached, then it will not appear here.
Object order is not guaranteed.

### `string` cleanContent
The message content with all recognized mentions replaced by names and with
@everyone and @here mentions escaped by a zero-width space (ZWSP).

### `boolean` mentionsEveryone
Whether this message mentions @everyone or @here.

### `boolean` pinned
Whether this message belongs to its channel's pinned messages.

### `boolean` tts
Whether this message is a text-to-speech message.

### `string|number|boolean|nil` nonce
Used by the official Discord client to detect the success of a sent message.

### `string|nil` editedTimestamp
The date and time at which the message was most recently edited, represented as
an ISO 8601 string plus microseconds when available.

### `table|nil` oldContent
Yields a table containing keys as timestamps and value as content of the message at that time.

### `string` content
The raw message content. This should be between 0 and 2000 characters in length.

### `User` author
The object of the user that created the message.

### `TextChannel` channel
The channel in which this message was sent.

### `number` type
The message type. Use the `messageType` enumeration for a human-readable
representation.

### `table|nil` embed
A raw data table that represents the first rich embed that exists in this
message. See the Discord documentation for more information.

### `table|nil` attachment
A raw data table that represents the first file attachment that exists in this
message. See the Discord documentation for more information.

### `table|nil` embeds
A raw data table that contains all embeds that exist for this message. If
there are none, this table will not be present.

### `table|nil` attachments
A raw data table that contains all attachments that exist for this message. If
there are none, this table will not be present.

### `Guild|nil` guild
The guild in which this message was sent. This will not exist if the message
was not sent in a guild text channel. Equivalent to `Message.channel.guild`.

### `Member|nil` member
The member object of the message's author. This will not exist if the message
is not sent in a guild text channel or if the member object is not cached.
Equivalent to `Message.guild.members:get(Message.author.id)`.
