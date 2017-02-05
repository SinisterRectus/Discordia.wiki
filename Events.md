As mentioned in the [[introduction]] and [[object caching]], Discordia uses an event emitter class to broadcast various named events, most of which originate from Discord WebSocket payloads. This is a list of all client events and their arguments. Most events have one argument.

## Discord Events

### ready
Fired after all shards and guilds are fully loaded.
- *no arguments*

### shardReady
Fired after a shard successfully connects to a Discord gateway and loads all corresponding guilds.

### resumed
Fired after the client successfully reconnects and resumes receiving payloads.
- `shardId` - ID of the shard whose connection resumed

### channelCreate
Fired when a guild channel is created or when a private channel is created or opened.
- `channel` - the created channel

### channelUpdate
Fired when a guild text or voice channel property is updated, such as its name, topic, bitrate, etc. Private channels never update.
- `channel` - the updated channel

### channelDelete
Fired when a guild channel is deleted or when a private channel is closed. Private channels are never permanently deleted.
- `channel` - the deleted channel

### guildAvailable
Fired when an already known guild becomes available. This can occur after a server outage or as guild data is streamed in after login.
- `guild` - the created guild

### guildCreateUnavailable
Fired when an unknown guild is created, but is unavailable. Unavailable guilds may lack significant data.
- `guild` - the created guild

### guildCreate
Fired when a guild is created normally after the client user joins a new one.
- `guild` - the created guild

### guildUpdate
Fired when a guild property is updated such as its name, region, icon, etc.
- `guild` - the updated guild

### guildUnavailable
Fired when a guild becomes unavailable, potentially due to a server outage.  Unavailable guilds may lack significant data.
- `guild` - the unavailable guild

### guildDelete
Fired when a guild is deleted, usually after the client leaves one.
- `guild` - the deleted guild

### userBan
Fired when a user is banned from a guild.
- `user` - the user that was banned
- `guild` - the guild from which the user was banned

### userUnban
Fired when a user is unbanned from a guild.
- `user` - the user that was unbanned
- `guild` - the guild from which the user was unbanned

### emojisUpdate
Fired when a guild's custom emoji is updated
- `guild` - the guild in which the emoji exists

### memberJoin
Fired when a new user joins a guild and becomes a member
- `member` - the member that joined the guild

### memberLeave
Fired when a user leaves a guild and loses their membership
- `member` - the member that left the guild

### memberUpdate
Fired when a guild member property is updated, such as its roles or nickname. See [presenceUpdate](#presenceUpdate) for status changes.
- `member` - the member that was updated

### roleCreate
Fired when a guild role is created. Roles are initially empty when they are created; wait for [roleUpdate](#roleUpdate) to obtain permissions and other data.
- `role` - the role that was created

### roleUpdate
Fired when a guild role is updated, such as its name, color, permissions, etc.
- `role` - the role that was updated

### roleDelete
Fired when a guild role is deleted.
- `role` - the role that was deletes

### messageCreate
Fired when a text channel message is created.
- `message` - the message that was created

### messageUpdate
Fired when the content of a text channel message is edited.
- `message` - the message that was updated

### messageUpdateUncached
Fired when the content of a text channel message is edited, but the message is not cached by the client.
- `channel` - the channel in which the message was created
- `messageId` - the Snowflake ID of the message

### messageDelete
Fired when a text channel message is deleted. Bulk deletions will fire this for every message that is deleted.
- `message` - the message that was deleted

### messageDeleteUncached
Fired when a text channel message is deleted, but the message is not cached by the client.
- `channel` - the channel in which the message was created
- `messageId` - the Snowflake ID of the message

### reactionAdd
Fired when an emoji reaction is added to message.
- `reaction` - the reaction object that was added
- `user` - the user that added the reaction

### reactionAddUncached
Fired when an emoji reaction is added to message, but the message is not cached by the client.
- `data` - raw data table from the event payload

### reactionRemove
Fired when an emoji reaction is removed from a message.
- `reaction` - the reaction object that was removed
- `user` - the user that removed the reaction

### reactionRemoveUncached
Fired when an emoji reaction is removed from a message, but the message is not cached by the client.
- `data` - raw data table from the event payload

### presenceUpdate
Fired when a member's online status or playing status changes. See [memberUpdate](#memberUpdate) for role and nickname changes.
- `member` - the member whose presence has changed

### typingStart
Fired when a user starts typing in a text channel.
- `user` - the user that started typing
- `channel` - the channel in which the user started typing
- `timestamp` - Unix timestamp in seconds at which the user started typing

### userUpdate
Fired when the client user updates itself.
- `user` - the user that was updated (equivalent to `client.user`)

### voiceConnect
Fired when a guild member connects to voice chat.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceDisconnect
Fired when a guild member disconnects from voice chat.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceUpdate
Fired when a guild member's mute/deaf status changes.
- `member` - the member that connected
- `mute` - whether the member is muted
- `deaf` - whether the member is deafened

### voiceChannelJoin
Fired when a guild member joins a voice channel.
- `member` - the member that joined
- `channel` - the channel that was joined

### voiceChannelLeave
Fired when a guild member leaves a voice channel.
- `member` - the member that left
- `channel` - the channel that was left

## Other Events

### heartbeat
Fired when Discord responds with a heartbeat acknowledgement.
- `sequence` - the current gateway sequence number
- `latency` - round-trip latency of the heartbeat in milliseconds
- `shardID` - the ID of the shard that received the acknowledgement

### raw
Fired for every Discord gateway event.
- `payload` - Raw Lua table of the gateway payload
- `string` - Raw JSON string of the gateway payload

### warning
Fired when something went wrong, but you can probably continue normally. If you do not register a callback to this event, an internal listener will print a timestamp and the warning message to your console.
- `message` - The unformatted warning message

### error
Fired when something went critically wrong. If you do not register a callback to this event, an internal listener will print a timestamp and the error message to your console and terminate the process.
- `message` - The unformatted error message
