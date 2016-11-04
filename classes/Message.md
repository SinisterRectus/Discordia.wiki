#### [description]
### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object (ex: the Guild of a Member)  |

### Properties Inherited From [[Snowflake]]
| Name      | Type   | Mutable | Description                                                     |
| --------- | ------ |:-------:| --------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord |
| id        | string |         | Snowflake ID for the object                                     |

### Class Properties
| Name              | Type        | Mutable | Description                                                                  |
| ----------------- | ----------- |:-------:| ---------------------------------------------------------------------------- |
| author            | User        |         | The user object representing the message's author                            |
| channel           | TextChannel |         | The channel in which the message exists (GuildTextChannel or PrivateChannel) |
| content           | string      |    X    | The raw message text                                                         |
| editedTimestamp   | string      |         | Date and time that the message was edited                                    |
| guild             | Guild       |         | The guild in which the message exists (does not exist for private channels)  |
| member            | Member      |         | The member object for the author (does not exist for private channels)       |
| mentionedChannels | function    |         | An iterator for GuildChannels that are mentions in the message               |
| mentionedRoles    | function    |         | An iterator for Roles that are mentions in the message                       |
| mentionedUsers    | function    |         | An iterator for Users that are mentions in the message                       |
| pinned            | boolean     |         | Whether the message is pinned                                                |
| timestamp         | string      |         | Date and time that the message was created                                   |
| tts               | boolean     |         | Whether the message is a TTS one                                             |

