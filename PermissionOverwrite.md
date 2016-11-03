#### [description]
### Class Properties
| Name               | Type                     | Mutable | Description                                                     |
| ------------------ | ------------------------ |:-------:| --------------------------------------------------------------- |
| allowedPermissions | Permissions              |    X    | The permissions that are allowed by the ovewrite.               |
| channel            | Guild[Text|Voice]Channel |         | The channel to which the overwrite belongs                      |
| client             | Client                   |         | Client object to which the Discord object is known              |
| createdAt          | number                   |         | Unix time in seconds at which the object was created by Discord |
| deniedPermissions  | Permissions              |    X    | The permissions that are denied by the ovewrite.                |
| guild              | Guild                    |         | The guild in which the overwrite exists                         |
| id                 | string                   |         | Snowflake ID for the object                                     |
| name               | string                   |         | Equivalent to the role or member to which the overwrite applies |
| object             | Role or Member           |         | The guild role or member object to which the overwrite applies  |
| parent             | *                        |         | Parent Discord object (ex: the Guild of a Member)               |

