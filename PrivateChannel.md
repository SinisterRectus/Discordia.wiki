#### [description]
### Class Properties
| Name           | Type     | Mutable | Description                                                                |
| -------------- | -------- |:-------:| -------------------------------------------------------------------------- |
| client         | Client   |         | Client object to which the Discord object is known                         |
| createdAt      | number   |         | Unix time in seconds at which the object was created by Discord            |
| id             | string   |         | Snowflake ID for the object                                                |
| isPrivate      | boolean  |         | Whether the channel is prviate                                             |
| messageCount   | number   |         | How many messages are cached for the channel                               |
| messages       | function |         | Iterator for the cached messages in the channel                            |
| name           | string   |         | The username of the channel recipient                                      |
| parent         | *        |         | Parent Discord object (ex: the Guild of a Member)                          |
| pinnedMessages | function |         | Iterator for all of the pinned messages in the channel                     |
| recipient      | User     |         | The recipient of the private channel (the other half of your conversation) |
| type           | string   |         | The channel type (text or voice)                                           |

