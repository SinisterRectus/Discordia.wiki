#### Represents a Discord guild channel permission overwrite.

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
| Name               | Type           | Mutable | Description                                                        |
| ------------------ | -------------- |:-------:| ------------------------------------------------------------------ |
| allowedPermissions | Permissions    |    X    | Object representing permissions that are allowed by the overwrite. |
| channel            | GuildChannel   |         | The channel to which the overwrite belongs                         |
| deniedPermissions  | Permissions    |    X    | Object representing permissions that are denied by the overwrite.  |
| guild              | Guild          |         | The guild in which the overwrite exists                            |
| name               | string         |         | Equivalent to the role or member to which the overwrite applies    |
| object             | Role or Member |         | The guild role or member object to which the overwrite applies     |

### Class Methods
| Prototype                     | Interface | Description                                            |
| ----------------------------- | ---- | ------------------------------------------------------ |
| allowAllPermissions()         | HTTP | Sets all permissions to allowed.                       |
| allowPermissions(flag[, ...]) | HTTP | Sets permissions for the overwrite by flag to allowed. |
| clearAllPermissions()         | HTTP | Clears the setting of all permissions.                 |
| clearPermissions(flag[, ...]) | HTTP | Clears permissions settings for the overwrite by flag. |
| delete()                      | HTTP | Deletes the permission overwrite.                      |
| denyAllPermissions()          | HTTP | Sets all permissions to denied.                        |
| denyPermissions(flag[, ...])  | HTTP | Sets permissions for the overwrite by flag to denied.  |

