#### [description]
### Class Properties
| Name                     | Type     | Mutable | Description                                                     |
| ------------------------ | -------- |:-------:| --------------------------------------------------------------- |
| client                   | Client   |         | Client object to which the Discord object is known              |
| createdAt                | number   |         | Unix time in seconds at which the object was created by Discord |
| guild                    | Guild    |         | The guild in which the channel exists                           |
| id                       | string   |         | Snowflake ID for the object                                     |
| invites                  | function |         | Iterator for the channel's invites (not cached)                 |
| isPrivate                | boolean  |         | Whether the channel is prviate                                  |
| name                     | string   |    X    | The name of the guild chanel                                    |
| parent                   | *        |         | Parent Discord object (ex: the Guild of a Member)               |
| permissionOverwriteCount | number   |         | How many permission overwrites are cached for this channel      |
| permissionOverwrites     | function |         | Iterator for cached permission overwrites                       |
| position                 | number   |    X    | The position of the channel in the guild's list of channels     |
| type                     | string   |         | The channel type (text or voice)                                |

