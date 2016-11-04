#### [description]
### Class Properties
| Name                   | Type     | Mutable | Description                                                     |
| ---------------------- | -------- |:-------:| --------------------------------------------------------------- |
| channelCount           | number   |         | How many Channels are cached for the client                     |
| channels               | function |         | Iterator for the Channels cached for the client                 |
| email                  | string   |         | The client's email address (non-bot only)                       |
| guildChannelCount      | number   |         | How many GuildChannels are cached for the client                |
| guildChannels          | function |         | Iterator for the GuildChannels cached for the client            |
| guildCount             | number   |         | How many Guilds are cached for the client                       |
| guildTextChannelCount  | number   |         | How many GuildTextChannels are cached for the client            |
| guildTextChannels      | function |         | Iterator for the GuildTextChannels cached for the client        |
| guildVoiceChannelCount | number   |         | How many GuildVoiceChannels are cached for the client           |
| guildVoiceChannels     | function |         | Iterator for the GuildVoiceChannels cached for the client       |
| guilds                 | function |         | Iterator for the Guilds cached for the client                   |
| memberCount            | number   |         | How many Members are cached for the client                      |
| members                | function |         | Iterator for the Members cached for the client                  |
| messageCount           | number   |         | How many Messages are cached for the client                     |
| messages               | function |         | Iterator for the Messages cached for the client                 |
| mfaEnabled             | boolean  |         | Whether the client has MFA enabled                              |
| mobile                 | boolean  |         | Whether the client has used a Discord mobile app (non-bot only) |
| privateChannelCount    | number   |         | How many PrivateChannels are cached for the client              |
| privateChannels        | function |         | Iterator for the PrivateChannels cached for the client          |
| roleCount              | number   |         | How many Roles are cached for the client                        |
| roles                  | function |         | Iterator for the Roles cached for the client                    |
| textChannelCount       | number   |         | How many TextChannels are cached for the client                 |
| textChannels           | function |         | Iterator for the TextChannels cached for the client             |
| user                   | User     |         | The User object for the client                                  |
| userCount              | number   |         | How many Users are cached for the client                        |
| users                  | function |         | Iterator for the Users cached for the client                    |
| verified               | boolean  |         | Whether the client account is verified by Discord               |

### Methods Inherited From [[Emitter]]
| Prototype                      | Description                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| emit(name[, ...])              | Emits a named event with an optional variable amount of arguments.                                |
| listenerCount(name)            | Returns the number of listeners that are registered to a named event.                             |
| listeners(name)                | Returns a table of listeners registered to a named event.                                         |
| on(name, listener)             | Registers a listener function that is called every time a named event is emitted.                 |
| once(name, listener)           | Registers a listener function that is called once and unregistered when a named event is emitted. |
| propagate(name, target)        | Causes all named event emissions to propagates to another target emitter.                         |
| removeAllListeners(name)       | Unregisters all listeners from a named event.                                                     |
| removeListener(name, listener) | Unregisters a listener from a named event.                                                        |

