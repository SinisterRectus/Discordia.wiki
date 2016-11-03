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
| Name                 | Type              | Mutable | Description                                                                    |
| -------------------- | ----------------- |:-------:| ------------------------------------------------------------------------------ |
| afkChannel           | GuildVoiceChannel |    X    | Voice channel to where members are moved when they are AFK                     |
| afkTimeout           | number            |    X    | AFK timeout in seconds                                                         |
| bannedUsers          | function          |         | Iterator for the banned users in the guild                                     |
| channelCount         | number            |         | How many GuildChannels are cached for the guild                                |
| channels             | function          |         | Iterator for the GuildChannels cached for the guild                            |
| defaultChannel       | GuildTextChannel  |         | The guild's default text channel                                               |
| defaultRole          | Role              |         | The guild's '@everyone' role                                                   |
| icon                 | string            |    X    | Hash representing the guild's icon                                             |
| invites              | function          |         | Iterator for the guild's invites (not cached)                                  |
| joinedAt             | string            |         | Date and time at which the client joined the guild                             |
| large                | boolean           |         | Whether the guild has a lot of members                                         |
| me                   | Member            |         | The client's member object for this guild                                      |
| memberCount          | number            |         | How many Members are cached for the guild                                      |
| members              | function          |         | Iterator for the Members cached for the guild                                  |
| messageCount         | number            |         | How many Messages are cached for the guild                                     |
| messages             | function          |         | Iterator for the Messages cached for the guild                                 |
| mfaLevel             | number            |         | Guild required MFA level                                                       |
| name                 | string            |    X    | Name of the guild                                                              |
| notificationsSetting | number            |         | Default message notifications setting for members                              |
| owner                | Member            |    X    | The member that owns the server                                                |
| region               | string            |    X    | String representing the guild's voice region                                   |
| roleCount            | number            |         | How many Roles are cached for the guild                                        |
| roles                | function          |         | Iterator for the Roles cached for the guild                                    |
| splash               | string            |         | Hash representing the guild's custom splash                                    |
| textChannelCount     | number            |         | How many TextChannels are cached for the guild                                 |
| textChannels         | function          |         | Iterator for the TextChannels cached for the guild                             |
| totalMemberCount     | number            |         | How many members exist in the guild (can be different from cached memberCount) |
| unavailable          | boolean           |         | Whether the guild data is unavailable                                          |
| verificationLevel    | number            |         | Guild verification level                                                       |
| vip                  | boolean           |         | Whether the guild is featured by Discord                                       |
| voiceChannelCount    | number            |         | How many VoiceChannels are cached for the guild                                |
| voiceChannels        | function          |         | Iterator for the VoiceChannels cached for the guild                            |
| voiceStateCount      | number            |         | How many VoiceStates are cached for the guild                                  |
| voiceStates          | function          |         | Iterator for the VoiceStates cached for the guild                              |

