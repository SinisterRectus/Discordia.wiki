As mentioned in the [[introduction]] and [[object caching]], Discordia uses an event emitter class to broadcast various named events, most of which originate from Discord WebSocket payloads. This is a list of all client events and their arguments. Most events have one argument.

## Discord Events

### ready
Emitted after all shards and guilds are fully loaded.
- *no arguments*

### shardReady
Emitted after a shard successfully connects to a Discord gateway and loads all corresponding guilds.
- `shardId` - ID of the shard

### resumed
Emitted after the client successfully reconnects and resumes receiving payloads.
- `shardId` - ID of the shard

### channelCreate
Emitted when a guild channel is created or when a private channel is created or opened.
- `channel` - the created channel

### channelUpdate
Emitted when a guild text or voice channel property is updated, such as its name, topic, bitrate, etc. Private channels never update.
- `channel` - the updated channel

### channelDelete
Emitted when a guild channel is deleted or when a private channel is closed. Private channels are never permanently deleted.
- `channel` - the deleted channel

### guildAvailable
Emitted when an already known guild becomes available. This can occur after a server outage or as guild data is streamed in after login.
- `guild` - the created guild

### guildCreateUnavailable
Emitted when an unknown guild is created, but is unavailable. Unavailable guilds may lack significant data.
- `guild` - the created guild

### guildCreate
Emitted when a guild is created normally after the client user joins a new one.
- `guild` - the created guild

### guildUpdate
Emitted when a guild property is updated such as its name, region, icon, etc.
- `guild` - the updated guild

### guildUnavailable
Emitted when a guild becomes unavailable, potentially due to a server outage.  Unavailable guilds may lack significant data.
- `guild` - the unavailable guild

### guildDelete
Emitted when a guild is deleted, usually after the client leaves one.
- `guild` - the deleted guild

### userBan
Emitted when a user is banned from a guild.
- `user` - the user that was banned
- `guild` - the guild from which the user was banned

### userUnban
Emitted when a user is unbanned from a guild.
- `user` - the user that was unbanned
- `guild` - the guild from which the user was unbanned

### emojisUpdate
Emitted when a guild's custom emoji is updated
- `guild` - the guild in which the emoji exists

### memberJoin
Emitted when a new user joins a guild and becomes a member
- `member` - the member that joined the guild

### memberLeave
Emitted when a user leaves a guild and loses their membership
- `member` - the member that left the guild

### memberUpdate
Emitted when a guild member property is updated, such as its roles or nickname. See [presenceUpdate](#presenceUpdate) for status changes.
- `member` - the member that was updated

### roleCreate
Emitted when a guild role is created. Roles are initially empty when they are created; wait for [roleUpdate](#roleUpdate) to obtain permissions and other data.
- `role` - the role that was created

### roleUpdate
Emitted when a guild role is updated, such as its name, color, permissions, etc.
- `role` - the role that was updated

### roleDelete
Emitted when a guild role is deleted.
- `role` - the role that was deletes

### messageCreate
Emitted when a text channel message is created.
- `message` - the message that was created

### messageUpdate
Emitted when the content of a text channel message is edited.
- `message` - the message that was updated

### messageUpdateUncached
Emitted when the content of a text channel message is edited, but the message is not cached by the client.
- `channel` - the channel in which the message was created
- `messageId` - the Snowflake ID of the message

### messageDelete
Emitted when a text channel message is deleted. Bulk deletions will fire this for every message that is deleted.
- `message` - the message that was deleted

### messageDeleteUncached
Emitted when a text channel message is deleted, but the message is not cached by the client.
- `channel` - the channel in which the message was created
- `messageId` - the Snowflake ID of the message

### reactionAdd
Emitted when an emoji reaction is added to message.
- `reaction` - the reaction object that was added
- `user` - the user that added the reaction

### reactionAddUncached
Emitted when an emoji reaction is added to message, but the message is not cached by the client.
- `data` - raw data table from the event payload

### reactionRemove
Emitted when an emoji reaction is removed from a message.
- `reaction` - the reaction object that was removed
- `user` - the user that removed the reaction

### reactionRemoveUncached
Emitted when an emoji reaction is removed from a message, but the message is not cached by the client.
- `data` - raw data table from the event payload

### presenceUpdate
Emitted when a member's online status or playing status changes. See [memberUpdate](#memberUpdate) for role and nickname changes.
- `member` - the member whose presence has changed

### typingStart
Emitted when a user starts typing in a text channel.
- `user` - the user that started typing
- `channel` - the channel in which the user started typing
- `timestamp` - Unix timestamp in seconds at which the user started typing

### typingStartUncached
Emitted when a user starts typing in a text channel, but the channel or user is not cached by the client.
- `data` - raw data table from the event payload

### userUpdate
Emitted when the client user updates itself.
- `user` - the user that was updated (equivalent to `client.user`)

### voiceConnect
Emitted when a guild member connects to voice chat.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceDisconnect
Emitted when a guild member disconnects from voice chat.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceUpdate
Emitted when a guild member's mute/deaf status changes.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceChannelJoin
Emitted when a guild member joins a voice channel.
- `member` - the member that joined
- `channel` - the channel that was joined

### voiceChannelLeave
Emitted when a guild member leaves a voice channel.
- `member` - the member that left
- `channel` - the channel that was left

## Other Events

### heartbeat
Emitted when Discord responds with a heartbeat acknowledgement.
- `sequence` - the current gateway sequence number
- `latency` - round-trip latency of the heartbeat in milliseconds
- `shardId` - the ID of the shard that received the acknowledgement

### raw
Emitted for every Discord gateway event.
- `payload` - Raw Lua table of the gateway payload
- `string` - Raw JSON string of the gateway payload

### warning
Emitted when something went wrong, but you can probably continue normally. If you do not register a callback to this event, an internal listener will print a timestamp and the warning message to your console.
- `message` - The unformatted warning message

### error
Emitted when something went critically wrong. If you do not register a callback to this event, an internal listener will print a timestamp and the error message to your console and terminate the process.
- `message` - The unformatted error message
