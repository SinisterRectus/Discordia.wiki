#### [description]
### Class Properties
| Name          | Type    | Mutable | Description                                                     |
| ------------- | ------- |:-------:| --------------------------------------------------------------- |
| avatar        | string  |         | Hash representing the user's avatar                             |
| avatarUrl     | string  |         | URL that points to the user's avatar                            |
| bot           | boolean |         | Whether the user is a bot account                               |
| client        | Client  |         | Client object to which the Discord object is known              |
| createdAt     | number  |         | Unix time in seconds at which the object was created by Discord |
| discriminator | string  |         | The user's 4-digit discriminator                                |
| id            | string  |         | Snowflake ID for the object                                     |
| mentionString | string  |         | Raw string that is parsed by Discord into a user mention        |
| name          | string  |         | The user's name (alias of username)                             |
| parent        | *       |         | Parent Discord object (ex: the Guild of a Member)               |
| username      | string  |         | The user's name (alias of name)                                 |

