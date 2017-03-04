#### Represents a Discord text channel message.

### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object                              |

### Properties Inherited From [[Snowflake]]
| Name      | Type   | Mutable | Description                                                     |
| --------- | ------ |:-------:| --------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord |
| id        | string |         | Snowflake ID for the object                                     |
| timestamp | string |         | Date and time that the message was created                      |

### Class Properties
| Name              | Type        | Mutable | Description                                                                  |
| ----------------- | ----------- |:-------:| ---------------------------------------------------------------------------- |
| attachment        | table?      |         | A shortcut to the first known attachment that this message has               |
| attachments       | table       |         | Known attachments that this message has                                      |
| author            | User        |         | The user object representing the message's author                            |
| channel           | TextChannel |         | The channel in which the message exists (GuildTextChannel or PrivateChannel) |
| cleanContent      | string      |         | The message text with sanitized mentions                                     |
| content           | string      |    X    | The raw message text                                                         |
| editedTimestamp   | string?     |         | Date and time that the message was edited                                    |
| embed             | table?      |    X    | A shortcut to the first known embed that this message has                    |
| embeds            | table       |         | Known embeds that this message has                                           |
| guild             | Guild?      |         | The guild in which the message exists (does not exist for private channels)  |
| member            | Member?     |         | The member object for the author (does not exist for private channels)       |
| mentionedChannels | function    |         | An iterator for known GuildTextChannels that are mentioned in the message    |
| mentionedRoles    | function    |         | An iterator for known Roles that are mentioned in the message                |
| mentionedUsers    | function    |         | An iterator for known Users that are mentioned in the message                |
| nonce             | *           |         | User-defined message identifier                                              |
| oldContent        | string?     |         | The raw message text before the most recent edit                             |
| pinned            | boolean     |         | Whether the message is pinned                                                |
| reactions         | function    |         | An iterator for known Reactions that this message has                        |
| tts               | boolean     |         | Whether the message is a TTS one                                             |

### Class Methods
| Prototype                         | Interface | Description                                                                            |
| --------------------------------- | ----- | -------------------------------------------------------------------------------------- |
| addReaction(emoji)                | HTTP  | Adds an emoji (object or string) reaction to the message.                              |
| clearReactions()                  | HTTP  | Removes all emoji reactions from the message.                                          |
| delete()                          | HTTP  | Permanently deletes the message from the channel.                                      |
| getReactionUsers(Emoji or string) | HTTP  | Returns an iterator for the Users that have reacted with a specific emoji.             |
| mentionsObject(obj)               | Local | Returns a boolean indicating whether the provided object was mentioned in the message. |
| pin()                             | HTTP  | Adds the message to the channel's pinned messages.                                     |
| removeReaction(emoji[, member])   | HTTP  | Removes an emoji (object or string) reaction from the message.                         |
| reply(content)                    | HTTP  | Shortcut for `message.channel:sendMessage`.                                            |
| unpin()                           | HTTP  | Removes the message from the channel's pinned messages.                                |

