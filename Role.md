#### [description]
### Class Properties
| Name          | Type        | Mutable | Description                                                        |
| ------------- | ----------- |:-------:| ------------------------------------------------------------------ |
| client        | Client      |         | Client object to which the Discord object is known                 |
| color         | Color       |    X    | Object representing the role color                                 |
| createdAt     | number      |         | Unix time in seconds at which the object was created by Discord    |
| guild         | Guild       |         | Discord guild in which the role exists                             |
| hoist         | boolean     |    X    | Whether members with this role are displayed seperated from others |
| id            | string      |         | Snowflake ID for the object                                        |
| managed       | boolean     |         | Whether the role is managed by an integration                      |
| mentionString | string      |         | string                                                             |
| mentionable   | boolean     |    X    | Whether guild members can mention this role                        |
| name          | string      |    X    | Role name                                                          |
| parent        | *           |         | Parent Discord object (ex: the Guild of a Member)                  |
| permissions   | Permissions |    X    | Object representing the role's permissions                         |
| position      | number      |    X    | The position setting of the guild's list of roles                  |

