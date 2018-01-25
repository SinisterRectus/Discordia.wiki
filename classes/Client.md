## *extends [[Emitter]]*

### Client([options])
- options: table

See [[client options]].

The main point of entry into a Discordia application. All data relevant to
Discord are accessible through a client instance or its child objects after a
connection to Discord is established with the `run` method. In other words,
client data should not be expected and most client methods should not be called
until after the `ready` event is received. Base emitter methods may be called
at any time.

## Methods

### `void` run(token[, presence])
- token: string
- presence: table

Authenticates the current user via HTTPS and launches as many WSS gateway
shards as are required or requested. By using coroutines that are automatically
managed by Luvit libraries and a libuv event loop, multiple clients per process
and multiple shards per client can operate concurrently. This should be the last
method called after all other code and event handlers have been initialized.

### `void` stop()
Disconnects all shards and effectively stop their loops. This does not
empty any data that the client may have cached.

### `boolean` setUsername(username)
- username: string

Sets the client's username. This must be between 2 and 32 characters in length.
This does not change the application name.

### `boolean` setAvatar(avatar)
- avatar: Base64 Resolveable

Sets the client's avatar. To remove the avatar, pass `nil`. This does not change
the application image.

### `boolean` createGuild(name)
- name: string

Creates a new guild. The name must be between 2 and 100 characters in length.
This method may not work if the current user is in too many guilds. Note that
this does not return the created guild object; listen for the corresponding
 `guildCreate` event if you need the object.

### `GroupChannel` createGroupChannel()
Creates a new group channel. This method is only available for user accounts.

### `Webhook` getWebhook(id)
- id: string

Gets a webhook object by ID. This always makes an HTTP request to obtain the
object, which is a static copy of the server object; it is not automatically
updated via gateway events.

### `Invite` getInvite(code)
- code: string

Gets an invite object by code. This always makes an HTTP request to obtain the
object, which is a static copy of the server object; it is not automatically
updated via gateway events.

### `User` getUser(id)
- id: User ID Resolveable

Gets a user object by ID. If the object is already cached, then the cached
object will be returned; otherwise, an HTTP request is made. Under circumstances
which should be rare, the user object may be an old version, not updated by
gateway events.

### `Guild` getGuild(id)
- id: Guild ID Resolveable

Gets a guild object by ID. The current user must be in the guild and the client
must be running the appropriate shard that serves this guild. This method never
makes an HTTP request to obtain a guild.

### `Channel` getChannel(id)
- id: Channel ID Resolveable

Gets a channel object by ID. For guild channels, the current user must be in the
channel's guild and the client must be running the appropriate shard that serves
the channel's guild.

For private channels, the channel must have been previously opened and cached.
If the channel is not cached, `User:getPrivateChannel` should be used instead.

### `table` listVoiceRegions()

Returns a raw data table that contains a list of voice regions as provided by
Discord, with no additional parsing.

### `table` getConnections()

Returns a raw data table that contains a list of connections as provided by
Discord, with no additional parsing.

### `void` setStatus(status)
- status: string

Sets the current users's status on all shards that are managed by this client.
Valid statuses are `online`, `idle`, `dnd`, and `invisible`.

### `void` setGame(game)
- game: string|table

Sets the current users's game on all shards that are managed by this client. If
a string is passed, it is treated as the game name. If a table is passed, it
must have a `name` field and may optionally have a `url` field. Pass `nil` to
remove the game status.

### `void` setAFK(afk)
- afk: boolean

Set the current user's AFK status on all shards that are managed by this client.
This generally applies to user accounts and their push notifications.

## Properties

### `number|nil` shardCount

The number of shards that this client is managing.

### `number|nil` totalShardCount

The total number of shards that this user is on.

### `User|nil` user

User object representing the current user.

### `User|nil` owner

User object representing the current user's owner.

### `boolean|nil` verified

Whether the current user's owner's account is verified.

### `boolean|nil` mfaEnabled

Whether the current user's owner's account has multi-factor (or two-factor)
authentication enabled.

### `string|nil` email

The current user's owner's account's email address (user-accounts only).

### `Cache` guilds

An iterable cache of all guilds that are visible to the client. Note that the
guilds present here correspond to which shards the client is managing. If all
shards are managed by one client, then all guilds will be present.

### `Cache` users

An iterable cache of all users that are visible to the client. Users that
are not referenced elsewhere are eventually garbage collected. To access a user
that may exist but is not cached, use `Client:getUser`.

### `Cache` privateChannels

An iterable cache of all private channels that are visible to the client. The
channel must exist and must be open for it to be cached here. To access a
private channel that may exist but is not cached, `User:getPrivateChannel`.

### `Cache` groupChannels

An iterable cache of all group channels that are visible to the client. Only
user-accounts should have these.

### `Cache` relationships

An iterable cache of all relationships that are visible to the client. Only
user-accounts should have these.
