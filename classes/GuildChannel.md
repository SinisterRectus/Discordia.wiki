#### Abstract base class for guild text and voice channels.

### Objects Accessible via [[Caches|Object caching]]
- PermissionOverwrites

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
| Name      | Type   | Mutable | Description                                                       |
| --------- | ------ |:-------:| ----------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord   |
| id        | string |         | Snowflake ID for the object                                       |
| timestamp | string |         | ISO 8601 date and time at which the object was created by Discord |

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
| Prototype | Interface | Description                                                    |
| -------- | ---- | -------------------------------------------------------------- |
| delete() | HTTP | Deletes the channel. This cannot be undone for guild channels! |

### Class Methods
| Prototype                                        | Interface | Description                                                     |
| ------------------------------------------------ | ----- | --------------------------------------------------------------- |
| createInvite(maxAge, maxUses, temporary, unique) | HTTP  | Creates and returns an invite to the channel for users to join. |
| getPermissionOverwriteFor(object)                | Local | Returns an overwrite for the provided Role or Member            |

