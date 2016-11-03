#### [description]
### Properties Inherited From [[Channel]]
| Name      | Type    | Mutable | Description                      |
| --------- | ------- |:-------:| -------------------------------- |
| isPrivate | boolean |         | Whether the channel is prviate   |
| type      | string  |         | The channel type (text or voice) |

### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object (ex: the Guild of a Member)  |

### Properties Inherited From [[GuildChannel]]
| Name                     | Type     | Mutable | Description                                                 |
| ------------------------ | -------- |:-------:| ----------------------------------------------------------- |
| guild                    | Guild    |         | The guild in which the channel exists                       |
| invites                  | function |         | Iterator for the channel's invites (not cached)             |
| name                     | string   |    X    | The name of the guild chanel                                |
| permissionOverwriteCount | number   |         | How many permission overwrites are cached for this channel  |
| permissionOverwrites     | function |         | Iterator for cached permission overwrites                   |
| position                 | number   |    X    | The position of the channel in the guild's list of channels |

### Properties Inherited From [[Snowflake]]
| Name      | Type   | Mutable | Description                                                     |
| --------- | ------ |:-------:| --------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord |
| id        | string |         | Snowflake ID for the object                                     |

### Properties Inherited From [[TextChannel]]
| Name           | Type     | Mutable | Description                                            |
| -------------- | -------- |:-------:| ------------------------------------------------------ |
| messageCount   | number   |         | How many messages are cached for the channel           |
| messages       | function |         | Iterator for the cached messages in the channel        |
| pinnedMessages | function |         | Iterator for all of the pinned messages in the channel |

### Class Properties
| Name          | Type   | Mutable | Description                                                         |
| ------------- | ------ |:-------:| ------------------------------------------------------------------- |
| mentionString | string |         | Raw string that is parsed by Discord into a user mention            |
| topic         | string |    X    | The channel topic (at the top of the channel in the Discord client) |

