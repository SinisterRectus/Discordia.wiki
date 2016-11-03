#### [description]
### Class Properties
| Name      | Type    | Mutable | Description                                                     |
| --------- | ------- |:-------:| --------------------------------------------------------------- |
| client    | Client  |         | Client object to which the Discord object is known              |
| createdAt | number  |         | Unix time in seconds at which the object was created by Discord |
| id        | string  |         | Snowflake ID for the object                                     |
| isPrivate | boolean |         | Whether the channel is prviate                                  |
| parent    | *       |         | Parent Discord object (ex: the Guild of a Member)               |
| type      | string  |         | The channel type (text or voice)                                |

