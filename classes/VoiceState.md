#### Represents a guild member's connection to a voice channel

### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object                              |

### Class Properties
| Name      | Type    | Mutable | Description                                 |
| --------- | ------- |:-------:| ------------------------------------------- |
| channel   | string  |         | The channel in which the voice state exists |
| deaf      | boolean |         | Whether the user is deafened by the guild   |
| guild     | Guild   |         | The guild in which the voice state exists   |
| mute      | boolean |         | Whether the user is muted by the guild      |
| selfDeaf  | boolean |         | Whether the user is locally deafened        |
| selfMute  | boolean |         | Whether the user is locally muted           |
| sessionId | string  |         | The session ID for the voice state          |
| suppress  | boolean |         | Whether the user is muted by the client     |
| user      | string  |         | The user for which the voice state exists   |

