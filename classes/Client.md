#### The main point of entry into a Discordia application.

### Objects Accessible via [[Caches|Object caching]]
- Channels
- Guilds
- GuildChannels
- GuildTextChannels
- GuildVoiceChannels
- Members
- Messages
- PrivateChannels
- Roles
- TextChannels
- Users
- VoiceChannels

### Class Properties
| Name                   | Type         | Mutable | Description                                                     |
| ---------------------- | ------------ |:-------:| --------------------------------------------------------------- |
| channelCount           | number       |         | How many Channels are cached for the client.                    |
| channels               | function     |         | Iterator for the client's cached Channels.                      |
| email                  | string?      |         | The client's email address (non-bot only)                       |
| guildChannelCount      | number       |         | How many GuildChannels are cached for the client.               |
| guildChannels          | function     |         | Iterator for the client's cached GuildChannels.                 |
| guildCount             | number       |         | How many Guilds are cached for the client.                      |
| guildTextChannelCount  | number       |         | How many GuildTextChannels are cached for the client.           |
| guildTextChannels      | function     |         | Iterator for the client's cached GuildTextChannels.             |
| guildVoiceChannelCount | number       |         | How many GuildVoiceChannels are cached for the client.          |
| guildVoiceChannels     | function     |         | Iterator for the client's cached GuildVoiceChannels.            |
| guilds                 | function     |         | Iterator for the client's cached Guilds.                        |
| memberCount            | number       |         | How many Members are cached for the client.                     |
| members                | function     |         | Iterator for the client's cached Members.                       |
| messageCount           | number       |         | How many Messages are cached for the client.                    |
| messages               | function     |         | Iterator for the client's cached Messages.                      |
| mfaEnabled             | boolean      |         | Whether the client has MFA enabled                              |
| mobile                 | boolean?     |         | Whether the client has used a Discord mobile app (non-bot only) |
| owner                  | User         |         | The User object for the account's owner                         |
| privateChannelCount    | number       |         | How many PrivateChannels are cached for the client.             |
| privateChannels        | function     |         | Iterator for the client's cached PrivateChannels.               |
| roleCount              | number       |         | How many Roles are cached for the client.                       |
| roles                  | function     |         | Iterator for the client's cached Roles.                         |
| shardCount             | number       |         | The number of gateway shards on which the client is operating   |
| textChannelCount       | number       |         | How many TextChannels are cached for the client.                |
| textChannels           | function     |         | Iterator for the client's cached TextChannels.                  |
| user                   | User         |         | The User object for the client                                  |
| userCount              | number       |         | How many Users are cached for the client.                       |
| users                  | function     |         | Iterator for the client's cached Users.                         |
| verified               | boolean      |         | Whether the client account is verified by Discord               |
| voice                  | VoiceManager |         | The VoiceManager handle for the main client                     |
| voiceChannelCount      | number       |         | How many VoiceChannels are cached for the client.               |
| voiceChannels          | function     |         | Iterator for the client's cached VoiceChannels.                 |

### Methods Inherited From [[Emitter]]
| Prototype                      | Interface | Description                                                                                       |
| ------------------------------ | ----- | ------------------------------------------------------------------------------------------------- |
| emit(name[, ...])              | Local | Emits a named event with an optional variable amount of arguments.                                |
| getListenerCount(name)         | Local | Returns the number of listeners that are registered to a named event.                             |
| getListeners(name)             | Local | Returns a iterator for the listeners registered to a named event.                                 |
| on(name, listener)             | Local | Registers a listener function that is called every time a named event is emitted.                 |
| once(name, listener)           | Local | Registers a listener function that is called once and unregistered when a named event is emitted. |
| propagate(name, target)        | Local | Causes all named event emissions to propagates to another target emitter.                         |
| removeAllListeners(name)       | Local | Unregisters all listeners from a named event.                                                     |
| removeListener(name, listener) | Local | Unregisters a listener from a named event.                                                        |

### Class Methods
| Prototype                    | Interface   | Description                                                                                    |
| ---------------------------- | ----------- | ---------------------------------------------------------------------------------------------- |
| acceptInvite(code)           | HTTP        | Accepts a guild invitation with the raw invite code.                                           |
| createGuild(name, region)    | HTTP        | Creates a guild with the provided name and voice region.                                       |
| getInvite(code)              | HTTP        | Returns an Invite object corresponding to a raw invite code, if it exists.                     |
| getWebhook(id)               | HTTP        | Returns a Webhook object corresponding to a raw webhook ID, if it exists.                      |
| listVoiceRegions()           | HTTP        | Returns a table of voice regions.                                                              |
| run(token)                   | HTTP and WS | Connects to a Discord gateway using a valid Discord token and starts the main program loop(s). |
| setAvatar(avatar)            | HTTP        | Sets the user's avatar. Must be a base64-encoded JPEG.                                         |
| setGameName(gameName)        | WS          | Sets the user's 'now playing' game title. Warning: This can silently fail!                     |
| setNickname(guild, nickname) | HTTP        | Sets the user's nickname for the indicated guild.                                              |
| setStatusIdle()              | WS          | Sets the user status to idle. Warning: This can silently fail!                                 |
| setStatusOnline()            | WS          | Sets the user status to online. Warning: This can silently fail!                               |
| setUsername(username)        | HTTP        | Sets the user's username.                                                                      |
| stop(shouldExit)             | WS          | Disconnects from the Discord gateway and optionally exits the process.                         |

