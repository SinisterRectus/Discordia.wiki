# GuildTextChannel
#### [description]
### Properties Inherited From GuildChannel
| Name                     | Type     | Mutable |
| ------------------------ | -------- |:-------:|
| client                   | Client   |         |
| createdAt                | number   |         |
| guild                    | Guild    |         |
| id                       | string   |         |
| invites                  | function |         |
| isPrivate                | boolean  |         |
| name                     | string   |    X    |
| permissionOverwriteCount | number   |         |
| permissionOverwrites     | function |         |
| position                 | number   |    X    |
| type                     | string   |         |

### Properties Inherited From TextChannel
| Name           | Type     | Mutable |
| -------------- | -------- |:-------:|
| lastMessageId  | string   |         |
| messageCount   | number   |         |
| messages       | function |         |
| pinnedMessages | function |         |

### Properties
| Name          | Type   | Mutable |
| ------------- | ------ |:-------:|
| mentionString | string |         |
| topic         |        |    X    |

