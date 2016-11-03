#### [description]
### Class Properties
| Name              | Type        | Mutable | Description                                                                  |
| ----------------- | ----------- |:-------:| ---------------------------------------------------------------------------- |
| author            | User        |         | The user object representing the message's author                            |
| channel           | TextChannel |         | The channel in which the message exists (GuildTextChannel or PrivateChannel) |
| client            | Client      |         | Client object to which the Discord object is known                           |
| content           | string      |    X    | The raw message text                                                         |
| createdAt         | number      |         | Unix time in seconds at which the object was created by Discord              |
| editedTimestamp   | string      |         | Date and time that the message was edited                                    |
| guild             | Guild       |         | The guild in which the message exists (does not exist for private channels)  |
| id                | string      |         | Snowflake ID for the object                                                  |
| member            | Member      |         | The member object for the author (does not exist for private channels)       |
| mentionedChannels | function    |         | An iterator for GuildChannels that are mentions in the message               |
| mentionedRoles    | function    |         | An iterator for Roles that are mentions in the message                       |
| mentionedUsers    | function    |         | An iterator for Users that are mentions in the message                       |
| parent            | *           |         | Parent Discord object (ex: the Guild of a Member)                            |
| pinned            | boolean     |         | Whether the message is pinned                                                |
| timestamp         | string      |         | Date and time that the message was created                                   |
| tts               | boolean     |         | Whether the message is a TTS one                                             |

