#### Represents a Discord channel Webhook handle.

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
| Name      | Type    | Mutable | Description                                             |
| --------- | ------- |:-------:| ------------------------------------------------------- |
| avatar    | string? |    X    | Hash representing the webhook's custom avatar           |
| avatarUrl | string  |         | URL that points to the webhook's avatar                 |
| channelId | string  |         | Snowflake ID of the channel in which the webhook exists |
| guildId   | string  |         | Snowflake ID of the guild in which the webhook exists   |
| name      | string  |    X    | The name of the webhook                                 |
| token     | string  |         | The token used to make certain webhook requests         |
| user      | User?   |         | The user that created the webhook, if known             |

### Class Methods
| Prototype | Interface | Description                      |
| -------- | ---- | -------------------------------- |
| delete() | HTTP | Permanently deletes the Webhook. |

