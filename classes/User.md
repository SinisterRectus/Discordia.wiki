#### Represents a Discord user.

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
| Name             | Type           | Mutable | Description                                                                 |
| ---------------- | -------------- |:-------:| --------------------------------------------------------------------------- |
| avatar           | string?        |         | Hash representing the user's avatar                                         |
| avatarUrl        | string         |         | URL that points to the user's avatar                                        |
| bot              | boolean        |         | Whether the user is a bot account                                           |
| defaultAvatar    | string         |         | Hash representing the user's default avatar                                 |
| defaultAvatarUrl | string         |         | URL that points to the user's default avatar                                |
| discriminator    | string         |         | The user's 4-digit discriminator                                            |
| mentionString    | string         |         | Raw string that is parsed by Discord into a user mention                    |
| mutualGuilds     | function       |         | Iterator for guilds in which both the user and client user share membership |
| name             | string         |         | The user's name (alias of username)                                         |
| privateChannel   | PrivateChannel |         | A private channel between the client user and the target user               |
| username         | string         |         | The user's name (alias of name)                                             |

### Class Methods
| Prototype            | Interface     | Description                                                                     |
| -------------------- | ------------- | ------------------------------------------------------------------------------- |
| ban(guild[, days])   | HTTP          | Bans the user from a guild and optionally deletes their messages from 1-7 days. |
| getMembership(guild) | Local or HTTP | Returns the user's Member object for the provided guild.                        |
| kick(guild)          | HTTP          | Kicks the user from the provided guild.                                         |
| sendMessage(content) | HTTP          | Sends a private message to the user.                                            |
| unban(guild)         | HTTP          | Unbans the user from the provided guild.                                        |

