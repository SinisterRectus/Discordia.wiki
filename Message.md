A `message` is a container for text- and/or image-based communication across channels.

---

### Methods

#### nil `setContent(content)`
- content - string

Attempts to replace the message with `content`.

#### nil `delete()`
Deletes the `message` if the bot has the appropriate permissions.

#### boolean `mentionsMember(member)`
- member - [Member](https://github.com/SinisterRectus/Discordia/wiki/Member)

	Returns `true` if the message mentions the specified `Member`, otherwise returns `false`.

#### boolean `mentionsRole(role)`
- role - [Role](https://github.com/SinisterRectus/Discordia/wiki/Role)

	Returns `true` if the message mentions the specified `Role`, otherwise returns `false`.

#### boolean `mentionsChannel(channel)`
- channel - [Channel](https://github.com/SinisterRectus/Discordia/wiki/Channel)

	Returns `true` if the message mentions the specified `Channel`, otherwise returns `false`.

#### nil `acknowledge()`

A message starts out unread, and this method marks it read.

---

### Properties

#### [Channel](https://github.com/SinisterRectus/Discordia/wiki/Channel) `channel` - 
The channel the message was sent in.

#### [Server](https://github.com/SinisterRectus/Discordia/wiki/Server) `server`
The server the message was sent in. This can also be accessed by `channel.server`.

#### string `nonce`

#### table `embeds`
The list of embeds that were sent with the message, such as images.

#### string `content`
The raw content of the message.

#### string `timestamp`
When the message was sent.

#### table `attachments`
The list of attachments that were sent with the message, such as text documents or similar.

#### [Member](https://github.com/SinisterRectus/Discordia/wiki/Member) `author`
The sender of the message.

#### table `mentions`

#### table `members` of table `mentions`
The list of [members](https://github.com/SinisterRectus/Discordia/wiki/Member) that were mentioned.

#### table `channels` of table `mentions`
The list of [channels](https://github.com/SinisterRectus/Discordia/wiki/Channel) that were mentioned.
 
#### table `roles` of table `mentions`
The list of [roles](https://github.com/SinisterRectus/Discordia/wiki/Role) that were mentioned.