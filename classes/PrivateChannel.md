#### Represents a Discord private text channel between two users.
### Properties Inherited From [[Channel]]
| Name      | Type    | Mutable | Description                      |
| --------- | ------- |:-------:| -------------------------------- |
| isPrivate | boolean |         | Whether the channel is private   |
| type      | string  |         | The channel type (text or voice) |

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

### Properties Inherited From [[TextChannel]]
| Name           | Type     | Mutable | Description                                            |
| -------------- | -------- |:-------:| ------------------------------------------------------ |
| nilCount       | number   |         | How many Messages are cached for the channel.          |
| nils           | function |         | Iterator for the channel's cached Messages.            |
| pinnedMessages | function |         | Iterator for all of the pinned messages in the channel |

### Class Properties
| Name      | Type   | Mutable | Description                                                                |
| --------- | ------ |:-------:| -------------------------------------------------------------------------- |
| name      | string |         | The username of the channel recipient                                      |
| recipient | User   |         | The recipient of the private channel (the other half of your conversation) |

### Methods Inherited From [[Channel]]
| Prototype | Description                                                    |
| -------- | -------------------------------------------------------------- |
| delete() | Deletes the channel. This cannot be undone for guild channels! |

### Methods Inherited From [[TextChannel]]
| Prototype                                    | Description                                                                                    |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| broadcastTyping()                            | Causes the 'User is typing...' indicator to show in the channel.                               |
| bulkDelete(messages)                         | Permanently deletes a table, cache, or deque of messages from the channel.                     |
| findMessage(predicate)                       | Returns the channel's first cached Message that satisfies a predicate.                         |
| findMessages(predicate)                      | Returns an iterator for the channel's cached Messages that satisfy a predicate.                |
| getMessage([key,] value)                     | Returns the channel's first cached Message that matches the (key, value) pair.                 |
| getMessageHistory([limit])                   | Returns an iterator for the most recent messages in the channel.                               |
| getMessageHistoryAfter(message[, limit])     | Returns an iterator for the messages after a specific message.                                 |
| getMessageHistoryAround(message[, limit])    | Returns an iterator for the messages around a specific message.                                |
| getMessageHistoryBefore(message[, limit])    | Returns an iterator for the messages before a specific message.                                |
| getMessages([key, value])                    | Returns an iterator for the channel's cached Messages that match the (key, value) pair         |
| loadMessages([limit])                        | Downloads 1 to 100 (default: 50) of the channel's most recent messages into the channel cache. |
| sendMessage(content[, mentions, tts, nonce]) | Sends a message to the channel.                                                                |

