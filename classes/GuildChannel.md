#### Abstract base class for guild text and voice channels.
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

### Class Properties
| Name                     | Type     | Mutable | Description                                                 |
| ------------------------ | -------- |:-------:| ----------------------------------------------------------- |
| guild                    | Guild    |         | The guild in which the channel exists                       |
| invites                  | function |         | Returns an iterator for the channel's invites (not cached)  |
| name                     | string   |    X    | The name of the guild channel                               |
| permissionOverwriteCount | number   |         | How many PermissionOverwrites are cached for the channel.   |
| permissionOverwrites     | function |         | Iterator for the channel's cached PermissionOverwrites.     |
| position                 | number   |    X    | The position of the channel in the guild's list of channels |

### Methods Inherited From [[Channel]]
| Prototype | Description                                                    |
| -------- | -------------------------------------------------------------- |
| delete() | Deletes the channel. This cannot be undone for guild channels! |

### Class Methods
| Prototype                                        | Description                                                                                        |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| createInvite(maxAge, maxUses, temporary, unique) | Creates and returns an invite to the channel for users to join.                                    |
| findPermissionOverwrite(predicate)               | Returns the channel's first cached PermissionOverwrite that satisfies a predicate.                 |
| findPermissionOverwrites(predicate)              | Returns an iterator for the channel's cached PermissionOverwrites that satisfy a predicate.        |
| getPermissionOverwrite([key,] value)             | Returns the channel's first cached PermissionOverwrite that matches the (key, value) pair.         |
| getPermissionOverwriteFor(object)                | Returns an overwrite for the provided Role or Member                                               |
| getPermissionOverwrites([key, value])            | Returns an iterator for the channel's cached PermissionOverwrites that match the (key, value) pair |

