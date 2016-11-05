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
| id        | string |         | Snowflake ID for the object                                     |

### Class Properties
| Name               | Type                     | Mutable | Description                                                     |
| ------------------ | ------------------------ |:-------:| --------------------------------------------------------------- |
| allowedPermissions | Permissions              |    X    | The permissions that are allowed by the overwrite.              |
| channel            | Guild[Text|Voice]Channel |         | The channel to which the overwrite belongs                      |
| deniedPermissions  | Permissions              |    X    | The permissions that are denied by the overwrite.               |
| guild              | Guild                    |         | The guild in which the overwrite exists                         |
| name               | string                   |         | Equivalent to the role or member to which the overwrite applies |
| object             | Role or Member           |         | The guild role or member object to which the overwrite applies  |

### Class Methods
| Prototype                        | Description                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------- |
| allowAllPermissions()            | Sets all permissions to allowed.                                                 |
| allowPermission(flag[, ...])     | Sets a permission or permissions to allowed.                                     |
| clearAllPermissions()            | Clears the setting of all permissions.                                           |
| clearPermission(flag[, ...])     | Clears the setting of a permission.                                              |
| delete()                         | Permanently deletes the permission overwrite.                                    |
| denyAllPermissions()             | Sets all permissions to denied.                                                  |
| denyPermission(flag[, ...])      | Sets a permission or permissions to denied.                                      |
| permissionIsAllowed(flag[, ...]) | Returns a boolean indicating whether a permission or permissions is/are allowed. |
| permissionIsDenied(flag[, ...])  | Returns a boolean indicating whether a permission or permissions is/are denied.  |

