#### Represents a Discord guild channel permission overwrite.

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
| Name               | Type           | Mutable | Description                                                        |
| ------------------ | -------------- |:-------:| ------------------------------------------------------------------ |
| allowedPermissions | Permissions    |    X    | Object representing permissions that are allowed by the overwrite. |
| channel            | GuildChannel   |         | The channel to which the overwrite belongs                         |
| deniedPermissions  | Permissions    |    X    | Object representing permissions that are denied by the overwrite.  |
| guild              | Guild          |         | The guild in which the overwrite exists                            |
| name               | string         |         | Equivalent to the role or member to which the overwrite applies    |
| object             | Role or Member |         | The guild role or member object to which the overwrite applies     |

### Class Methods
| Prototype                          | Description                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| allowAllPermissions()              | Sets all permissions to allowed.                                               |
| allowPermissions(flag[, ...])      | Sets permissions for the overwrite by flag to allowed.                         |
| clearAllPermissions()              | Clears the setting of all permissions.                                         |
| clearPermissions(flag[, ...])      | Clears permissions settings for the overwrite by flag.                         |
| delete()                           | Deletes the permission overwrite.                                              |
| denyAllPermissions()               | Sets all permissions to denied.                                                |
| denyPermissions(flag[, ...])       | Sets permissions for the overwrite by flag to denied.                          |
| permissionsAreAllowed(flag[, ...]) | Indicates whether permissions are allowed by the overwrite.                    |
| permissionsAreCleared(flag[, ...]) | Indicates whether permissions are neither allowed nor denied by the overwrite. |
| permissionsAreDenied(flag[, ...])  | Indicates whether permissions are denied by the overwrite.                     |

