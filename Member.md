#### [description]
### Class Properties
| Name          | Type     | Mutable | Description                                                                    |
| ------------- | -------- |:-------:| ------------------------------------------------------------------------------ |
| avatar        | string   |         | Shortcut for member.user.avatar                                                |
| avatarUrl     | string   |         | Shortcut for member.user.avatarUrl                                             |
| bot           | string   |         | Shortcut for member.user.bot                                                   |
| client        | Client   |         | Client object to which the Discord object is known                             |
| createdAt     | number   |         | Unix time in seconds at which the object was created by Discord                |
| deaf          | boolean  |    X    | Whether the member is deafened                                                 |
| discriminator | string   |         | Shortcut for member.user.discriminator                                         |
| gameName      | string   |         | Name of the game set in the member's status (can be nil if not set)            |
| guild         | Guild    |         | The guild in which this member exists                                          |
| id            | string   |         | Shortcut for member.user.id                                                    |
| joinedAt      | string   |         | Date and time when the member joined the guild                                 |
| mentionString | string   |         | Shortcut for member.user.mentionString                                         |
| mute          | boolean  |    X    | Whether the member is muted                                                    |
| name          | string   |         | The member's nickname if one is set. Otherwise, its username.                  |
| nickname      | string   |    X    | The member's nickname for the guild in which it exists (can be nil if not set) |
| parent        | *        |         | Parent Discord object (ex: the Guild of a Member)                              |
| roleCount     | number   |         | How many roles the member has (excluding @everyone)                            |
| roles         | function |         | Returns an iterator for the member's roles (excluding @everyone)               |
| status        | string   |         | Whether the member is online, offline, or idle                                 |
| user          | User     |         | The base user associated with this member                                      |
| username      | string   |         | Shortcut for member.user.username                                              |

