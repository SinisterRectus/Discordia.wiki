## *extends [[Channel]]*

Abstract base class that defines the base methods and/or properties for all
Discord text channels.

## Methods

### `Message` getMessage(id)
- id: Message ID Resolveable

Gets a message object by ID. If the object is already cached, then the cached
object will be returned; otherwise, an HTTP request is made.

### `Message` getFirstMessage()
Returns the first message found in the channel, if any exist. This is not a
cache shortcut; an HTTP request is made each time this method is called.

### `Message` getLastMessage()
Returns the last message found in the channel, if any exist. This is not a
cache shortcut; an HTTP request is made each time this method is called.

### `SecondaryCache` getMessages([limit])
- [limit]: number

Returns a newly constructed cache of between 1 and 100 (default = 50) message
objects found in the channel. While the cache will never automatically gain or
lose objects, the objects that it contains may be updated by gateway events.

### `SecondaryCache` getMessagesAfter(id[, limit])
- id: Message ID Resolveable
- limit: number

Returns a newly constructed cache of between 1 and 100 (default = 50) message
objects found in the channel after a specific point. While the cache will never
automatically gain or lose objects, the objects that it contains may be updated
by gateway events.

### `SecondaryCache` getMessagesBefore(id[, limit])
- id: Message ID Resolveable
- limit: number

Returns a newly constructed cache of between 1 and 100 (default = 50) message
objects found in the channel before a specific point. While the cache will never
automatically gain or lose objects, the objects that it contains may be updated
by gateway events.

### `SecondaryCache` getMessagesAround(id[, limit])
- id: Message ID Resolveable
- limit: number

Returns a newly constructed cache of between 1 and 100 (default = 50) message
objects found in the channel around a specific point. While the cache will never
automatically gain or lose objects, the objects that it contains may be updated
by gateway events.

### `SecondaryCache` getPinnedMessages()
Returns a newly constructed cache of up to 50 messages that are pinned in the
channel. While the cache will never automatically gain or lose objects, the
objects that it contains may be updated by gateway events.

### `boolean` broadcastTyping()
Indicates in the channel that the client's user "is typing".

### `Message` send(content)
- content: string|table

Sends a message to the channel. If `content` is a string, then this is simply
sent as the message content. If it is a table, more advanced formatting is
allowed. See [[managing messages]] for more information.

## Properties

### `WeakCache` messages

An iterable weak cache of all messages that are visible to the client. Messages
that are not referenced elsewhere are eventually garbage collected. To access a
message that may exist but is not cached, use `TextChannel:getMessage`.
