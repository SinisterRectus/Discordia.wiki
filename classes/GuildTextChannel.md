## *extends [[GuildChannel]] and [[TextChannel]]*

Represents a text channel in a Discord guild, where guild members and webhooks
can send and receive messages.

## Methods

### `Webhook` createWebhook(name)
- name: string

Creates a webhook for this channel. The name must be between 2 and 32 characters
in length.

### `Cache` getWebhooks()
Returns a newly constructed cache of all webhook objects for the channel. The
cache and its objects are not automatically updated via gateway events. You must
call this method again to get the updated objects.

### `boolean` bulkDelete(messages)
- messages: Message ID Resolveables

Bulk deletes multiple messages, from 2 to 100, from the channel.

### `boolean` setTopic(topic)
- topic: string

Sets the channel's topic. This must be between 1 and 1024 characters. Pass `nil`
to remove the topic.

### `boolean` enableNSFW()
Enables the NSFW setting for the channel. NSFW channels are hidden from users
until the user explicitly requests to view them.

### `boolean` disableNSFW()
Disables the NSFW setting for the channel. NSFW channels are hidden from users
until the user explicitly requests to view them.

## Properties

### `string|nil` topic
The channel's topic. This should be between 1 and 1024 characters.

### `boolean` nsfw
Whether this channel is marked as NSFW (not safe for work).

### `FilteredIterable` members
A filtered iterable of guild members that have permission to read this channel.
If you want to check whether a specific member has permission to read this
channel, it would be better to get the member object elsewhere and use
`Member:hasPermission` rather than check whether the member exists here.
