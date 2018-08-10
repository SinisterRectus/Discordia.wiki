#### *extends [[TextChannel]]*

Represents a private Discord text channel used to track correspondences between the current user and one other recipient.

*Instances of this class should not be constructed by users.*

## Properties Inherited From [[TextChannel]]

| Name | Type | Description |
|-|-|-|
| messages | [[WeakCache]] | An iterable weak cache of all messages that are visible to the client. Messages that are not referenced elsewhere are eventually garbage collected. To access a message that may exist but is not cached, use `TextChannel:getMessage`. |
## Properties

| Name | Type | Description |
|-|-|-|
| name | string | Equivalent to `PrivateChannel.recipient.username`. |
| recipient | [[User]] | The recipient of this channel's messages, other than the current user. |
## Methods Inherited From [[TextChannel]]

### broadcastTyping()
>
>Indicates in the channel that the client's user "is typing".
>
>Returns: boolean

### getFirstMessage()
>
>Returns the first message found in the channel, if any exist. This is not a cache shortcut; an HTTP request is made each time this method is called.
>
>Returns: [[Message]]

### getLastMessage()
>
>Returns the last message found in the channel, if any exist. This is not a cache shortcut; an HTTP request is made each time this method is called.
>
>Returns: [[Message]]

### getMessage(id)
>| Parameter | Type |
>|-|-|
>| id | Message-ID-Resolvable|
>
>Gets a message object by ID. If the object is already cached, then the cached object will be returned; otherwise, an HTTP request is made.
>
>Returns: [[Message]]

### getMessages(limit)
>| Parameter | Type | Optional |
>|-|-|:-:|
>| limit | number | ✔ |
>
>Returns a newly constructed cache of between 1 and 100 (default = 50) message objects found in the channel. While the cache will never automatically gain or lose objects, the objects that it contains may be updated by gateway events.
>
>Returns: [[SecondaryCache]]

### getMessagesAfter(id, limit)
>| Parameter | Type | Optional |
>|-|-|:-:|
>| id | Message-ID-Resolvable |  |
>| limit | number | ✔ |
>
>Returns a newly constructed cache of between 1 and 100 (default = 50) message objects found in the channel after a specific point. While the cache will never automatically gain or lose objects, the objects that it contains may be updated by gateway events.
>
>Returns: [[SecondaryCache]]

### getMessagesAround(id, limit)
>| Parameter | Type | Optional |
>|-|-|:-:|
>| id | Message-ID-Resolvable |  |
>| limit | number | ✔ |
>
>Returns a newly constructed cache of between 1 and 100 (default = 50) message objects found in the channel around a specific point. While the cache will never automatically gain or lose objects, the objects that it contains may be updated by gateway events.
>
>Returns: [[SecondaryCache]]

### getMessagesBefore(id, limit)
>| Parameter | Type | Optional |
>|-|-|:-:|
>| id | Message-ID-Resolvable |  |
>| limit | number | ✔ |
>
>Returns a newly constructed cache of between 1 and 100 (default = 50) message objects found in the channel before a specific point. While the cache will never automatically gain or lose objects, the objects that it contains may be updated by gateway events.
>
>Returns: [[SecondaryCache]]

### getPinnedMessages()
>
>Returns a newly constructed cache of up to 50 messages that are pinned in the channel. While the cache will never automatically gain or lose objects, the objects that it contains may be updated by gateway events.
>
>Returns: [[SecondaryCache]]

### send(content)
>| Parameter | Type |
>|-|-|
>| content | string/table|
>
>Sends a message to the channel. If `content` is a string, then this is simply sent as the message content. If it is a table, more advanced formatting is allowed. See [[managing messages]] for more information.
>
>Returns: [[Message]]

### sendf(content, ...)
>| Parameter | Type |
>|-|-|
>| content | string|
>| ... | *|
>
>Sends a message to the channel with content formatted with `...` via `string.format`
>
>Returns: [[Message]]

## Methods

### close()
>
>Closes the channel. This does not delete the channel. To re-open the channel, use `User:getPrivateChannel`.
>
>Returns: boolean

