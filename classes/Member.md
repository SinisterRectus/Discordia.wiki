#### [description]
### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object                              |

### Properties Inherited From [[Snowflake]]
| Name      | Type   | Mutable | Description                                                     |
| --------- | ------ |:-------:| --------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord |
| id        | string |         | Shortcut for member.user.id                                     |

### Class Properties
| Name          | Type     | Mutable | Description                                                                    |
| ------------- | -------- |:-------:| ------------------------------------------------------------------------------ |
| avatar        | string   |         | Shortcut for member.user.avatar                                                |
| avatarUrl     | string   |         | Shortcut for member.user.avatarUrl                                             |
| bot           | string   |         | Shortcut for member.user.bot                                                   |
| deaf          | boolean  |    X    | Whether the member is deafened                                                 |
| discriminator | string   |         | Shortcut for member.user.discriminator                                         |
| gameName      | string   |         | Name of the game set in the member's status (can be nil if not set)            |
| guild         | Guild    |         | The guild in which this member exists                                          |
| joinedAt      | string   |         | Date and time when the member joined the guild                                 |
| mentionString | string   |         | Shortcut for member.user.mentionString                                         |
| mute          | boolean  |    X    | Whether the member is muted                                                    |
| name          | string   |         | The member's nickname if one is set. Otherwise, its username.                  |
| nickname      | string   |    X    | The member's nickname for the guild in which it exists (can be nil if not set) |
| roleCount     | number   |         | How many roles the member has (excluding @everyone)                            |
| roles         | function |         | Returns an iterator for the member's roles (excluding @everyone)               |
| status        | string   |         | Whether the member is online, offline, or idle                                 |
| user          | User     |         | The base user associated with this member                                      |
| username      | string   |         | Shortcut for member.user.username                                              |

### Class Methods
| Prototype                                    | Description                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| addRole(role)                                | Adds a role to the member.                                                        |
| addRoles(roles)                              | Adds a table, cache, or deque of roles to the member.                             |
| ban([Guild])                                 | Shortcut for `member.user:ban`. The member's guild is used if none is provided.   |
| findRole(predicate)                          | Returns the member's first role that satisfies a predicate.                       |
| findRoles(predicate)                         | Returns all of the member's roles that satisfy a predicate.                       |
| getMembership([Guild])                       | Shortcut for `member.user:getMembership`                                          |
| getRole([key,] value)                        | Returns the member's first role that matches the (key, value) pair.               |
| getRoles(key, value)                         | Returns an iterator for the member's roles that match the (key, value) pair       |
| kick([Guild])                                | Shortcut for `member.user:kick`. The member's guild is used if none is provided.  |
| removeRole(role)                             | Removes a role from the member.                                                   |
| removeRoles(roles)                           | Removes a table, cache, or deque of roles from the member.                        |
| sendMessage(content[, mentions, tts, nonce]) | Shortcut for `member.user:sendMessage`                                            |
| unban([Guild])                               | Shortcut for `member.user:unban`. The member's guild is used if none is provided. |

