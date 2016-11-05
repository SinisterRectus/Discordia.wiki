#### The main point of entry into a Discordia app.
### Class Properties
| Name                   | Type     | Mutable | Description                                                     |
| ---------------------- | -------- |:-------:| --------------------------------------------------------------- |
| channelCount           | number   |         | How many Channels are cached for the client.                    |
| channels               | function |         | Iterator for the client's cached Channels.                      |
| email                  | string   |         | The client's email address (non-bot only)                       |
| guildChannelCount      | number   |         | How many GuildChannels are cached for the client.               |
| guildChannels          | function |         | Iterator for the client's cached GuildChannels.                 |
| guildCount             | number   |         | How many Guilds are cached for the client.                      |
| guildTextChannelCount  | number   |         | How many GuildTextChannels are cached for the client.           |
| guildTextChannels      | function |         | Iterator for the client's cached GuildTextChannels.             |
| guildVoiceChannelCount | number   |         | How many GuildVoiceChannels are cached for the client.          |
| guildVoiceChannels     | function |         | Iterator for the client's cached GuildVoiceChannels.            |
| guilds                 | function |         | Iterator for the client's cached Guilds.                        |
| memberCount            | number   |         | How many Members are cached for the client.                     |
| members                | function |         | Iterator for the client's cached Members.                       |
| messageCount           | number   |         | How many Messages are cached for the client.                    |
| messages               | function |         | Iterator for the client's cached Messages.                      |
| mfaEnabled             | boolean  |         | Whether the client has MFA enabled                              |
| mobile                 | boolean  |         | Whether the client has used a Discord mobile app (non-bot only) |
| privateChannelCount    | number   |         | How many PrivateChannels are cached for the client.             |
| privateChannels        | function |         | Iterator for the client's cached PrivateChannels.               |
| roleCount              | number   |         | How many Roles are cached for the client.                       |
| roles                  | function |         | Iterator for the client's cached Roles.                         |
| textChannelCount       | number   |         | How many TextChannels are cached for the client.                |
| textChannels           | function |         | Iterator for the client's cached TextChannels.                  |
| user                   | User     |         | The User object for the client                                  |
| userCount              | number   |         | How many Users are cached for the client.                       |
| users                  | function |         | Iterator for the client's cached Users.                         |
| verified               | boolean  |         | Whether the client account is verified by Discord               |
| voiceStateCount        | number   |         | How many VoiceStates are cached for the client.                 |
| voiceStates            | function |         | Iterator for the client's cached VoiceStates.                   |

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

### Class Methods
| Prototype                           | Description                                                                                     |
| ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| acceptInviteByCode(code)            | Accepts a guild invitation with the raw invite code.                                            |
| createGuild(name, region)           | Creates a guild with the provided name and voice region.                                        |
| findChannel(predicate)              | Returns the client's first cached Channel that satisfies a predicate.                           |
| findChannels(predicate)             | Returns an iterator for the client's cached Channels that satisfy a predicate.                  |
| findGuild(predicate)                | Returns the client's first cached Guild that satisfies a predicate.                             |
| findGuildChannel(predicate)         | Returns the client's first cached GuildChannel that satisfies a predicate.                      |
| findGuildChannels(predicate)        | Returns an iterator for the client's cached GuildChannels that satisfy a predicate.             |
| findGuildTextChannel(predicate)     | Returns the client's first cached GuildTextChannel that satisfies a predicate.                  |
| findGuildTextChannels(predicate)    | Returns an iterator for the client's cached GuildTextChannels that satisfy a predicate.         |
| findGuildVoiceChannel(predicate)    | Returns the client's first cached GuildVoiceChannel that satisfies a predicate.                 |
| findGuildVoiceChannels(predicate)   | Returns an iterator for the client's cached GuildVoiceChannels that satisfy a predicate.        |
| findGuilds(predicate)               | Returns an iterator for the client's cached Guilds that satisfy a predicate.                    |
| findMember(predicate)               | Returns the client's first cached Member that satisfies a predicate.                            |
| findMembers(predicate)              | Returns an iterator for the client's cached Members that satisfy a predicate.                   |
| findMessage(predicate)              | Returns the client's first cached Message that satisfies a predicate.                           |
| findMessages(predicate)             | Returns an iterator for the client's cached Messages that satisfy a predicate.                  |
| findPrivateChannel(predicate)       | Returns the client's first cached PrivateChannel that satisfies a predicate.                    |
| findPrivateChannels(predicate)      | Returns an iterator for the client's cached PrivateChannels that satisfy a predicate.           |
| findRole(predicate)                 | Returns the client's first cached Role that satisfies a predicate.                              |
| findRoles(predicate)                | Returns an iterator for the client's cached Roles that satisfy a predicate.                     |
| findTextChannel(predicate)          | Returns the client's first cached TextChannel that satisfies a predicate.                       |
| findTextChannels(predicate)         | Returns an iterator for the client's cached TextChannels that satisfy a predicate.              |
| findUser(predicate)                 | Returns the client's first cached User that satisfies a predicate.                              |
| findUsers(predicate)                | Returns an iterator for the client's cached Users that satisfy a predicate.                     |
| findVoiceState(predicate)           | Returns the client's first cached VoiceState that satisfies a predicate.                        |
| findVoiceStates(predicate)          | Returns an iterator for the client's cached VoiceStates that satisfy a predicate.               |
| getChannel([key,] value)            | Returns the client's first cached Channel that matches the (key, value) pair.                   |
| getChannels([key, value])           | Returns an iterator for the client's cached Channels that match the (key, value) pair           |
| getGuild([key,] value)              | Returns the client's first cached Guild that matches the (key, value) pair.                     |
| getGuildChannel([key,] value)       | Returns the client's first cached GuildChannel that matches the (key, value) pair.              |
| getGuildChannels([key, value])      | Returns an iterator for the client's cached GuildChannels that match the (key, value) pair      |
| getGuildTextChannel([key,] value)   | Returns the client's first cached GuildTextChannel that matches the (key, value) pair.          |
| getGuildTextChannels([key, value])  | Returns an iterator for the client's cached GuildTextChannels that match the (key, value) pair  |
| getGuildVoiceChannel([key,] value)  | Returns the client's first cached GuildVoiceChannel that matches the (key, value) pair.         |
| getGuildVoiceChannels([key, value]) | Returns an iterator for the client's cached GuildVoiceChannels that match the (key, value) pair |
| getGuilds([key, value])             | Returns an iterator for the client's cached Guilds that match the (key, value) pair             |
| getInviteByCode(code)               | Returns an Invite object corresponding to a raw invite code, if it exists.                      |
| getMember([key,] value)             | Returns the client's first cached Member that matches the (key, value) pair.                    |
| getMembers([key, value])            | Returns an iterator for the client's cached Members that match the (key, value) pair            |
| getMessage([key,] value)            | Returns the client's first cached Message that matches the (key, value) pair.                   |
| getMessages([key, value])           | Returns an iterator for the client's cached Messages that match the (key, value) pair           |
| getPrivateChannel([key,] value)     | Returns the client's first cached PrivateChannel that matches the (key, value) pair.            |
| getPrivateChannels([key, value])    | Returns an iterator for the client's cached PrivateChannels that match the (key, value) pair    |
| getRole([key,] value)               | Returns the client's first cached Role that matches the (key, value) pair.                      |
| getRoles([key, value])              | Returns an iterator for the client's cached Roles that match the (key, value) pair              |
| getTextChannel([key,] value)        | Returns the client's first cached TextChannel that matches the (key, value) pair.               |
| getTextChannels([key, value])       | Returns an iterator for the client's cached TextChannels that match the (key, value) pair       |
| getUser([key,] value)               | Returns the client's first cached User that matches the (key, value) pair.                      |
| getUsers([key, value])              | Returns an iterator for the client's cached Users that match the (key, value) pair              |
| getVoiceState([key,] value)         | Returns the client's first cached VoiceState that matches the (key, value) pair.                |
| getVoiceStates([key, value])        | Returns an iterator for the client's cached VoiceStates that match the (key, value) pair        |
| listVoiceRegions()                  | Returns a table of voice regions.                                                               |
| run(token)                          | Connects to a Discord gateway using a valid Discord token and starts the main program loop(s).  |
| setAvatar(avatar)                   | Sets the user's avatar. Must be a base64-encoded JPEG.                                          |
| setGameName(gameName)               | Sets the user's 'now playing' game title. Warning: This can silently fail!                      |
| setNickname(guild, nickname)        | Sets the user's nickname for the indicated guild.                                               |
| setStatusIdle()                     | Sets the user status to idle. Warning: This can silently fail!                                  |
| setStatusOnline()                   | Sets the user status to idle. Warning: This can silently fail!                                  |
| setUsername(username)               | Sets the user's username.                                                                       |
| stop(shouldExit)                    | Disconnects from the Discord gateway and optionally exits the process.                          |

