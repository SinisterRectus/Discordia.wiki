#### [description]
### Class Properties
| Name                     | Type     | Mutable | Description                                                         |
| ------------------------ | -------- |:-------:| ------------------------------------------------------------------- |
| client                   | Client   |         | Client object to which the Discord object is known                  |
| createdAt                | number   |         | Unix time in seconds at which the object was created by Discord     |
| guild                    | Guild    |         | The guild in which the channel exists                               |
| id                       | string   |         | Snowflake ID for the object                                         |
| invites                  | function |         | Iterator for the channel's invites (not cached)                     |
| isPrivate                | boolean  |         | Whether the channel is prviate                                      |
| mentionString            | string   |         | Raw string that is parsed by Discord into a user mention            |
| messageCount             | number   |         | How many messages are cached for the channel                        |
| messages                 | function |         | Iterator for the cached messages in the channel                     |
| name                     | string   |    X    | The name of the guild chanel                                        |
| parent                   | *        |         | Parent Discord object (ex: the Guild of a Member)                   |
| permissionOverwriteCount | number   |         | How many permission overwrites are cached for this channel          |
| permissionOverwrites     | function |         | Iterator for cached permission overwrites                           |
| pinnedMessages           | function |         | Iterator for all of the pinned messages in the channel              |
| position                 | number   |    X    | The position of the channel in the guild's list of channels         |
| topic                    | string   |    X    | The channel topic (at the top of the channel in the Discord client) |
| type                     | string   |         | The channel type (text or voice)                                    |

