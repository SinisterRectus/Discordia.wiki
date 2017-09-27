## *extends [[UserPresence]]*

Represents a Discord guild member. Though one user may be a member in more than
one guild, each presence is represented by a different member object associated
with that guild.

## Methods

### `Color` getColor()
Returns a color object that represents the member's color as determined by
its highest colored role. If the member has no colored roles, then the default
color with a value of 0 is returned.

### `boolean` hasPermission([channel,] perm)
- channel: GuildChannel
- perm: Permission Resolveable

Checks whether the member has a specific permission. If `channel` is omitted,
then only guild-level permissions are checked. This is a relatively expensive
operation. If you need to check multiple permissions at once, use the
`getPermissions` method and check the resulting object.


### `Permissions` getPermissions([channel])
- channel: GuildChannel

Returns a permissions object that represents the member's total permissions for
the guild, or for a specific channel if one is provided. If you just need to
check one permission, use the `hasPermission` method.

### `boolean` addRole(id)
- id: Role ID Resolveable

Adds a role to the member. If the member already has the role, then no action is
taken. Note that the everyone role cannot be explicitly added.

### `boolean` removeRole(id)
- id: Role ID Resolveable

Removes a role from the member. If the member does not have the role, then no
action is taken. Note that the everyone role cannot be removed.

### `boolean` hasRole(id)
- id: Role ID Resolveable

Checks whether the member has a specific role. This will return true for the
guild's default role in addition to any explicitly assigned roles.

### `boolean` setNickname(nickname)
- nickname: string

Sets the member's nickname. This must be between 1 and 32 characters in length.
Pass `nil` to remove the nickname.

### `boolean` setVoiceChannel(id)
- Channel ID Resolvable

Moves the member to a new voice channel, but only if the member has an active
voice connection in the current guild. Due to complexities in voice state
handling, the member's `voiceChannel` property will update asynchronously via
WebSocket; not as a result of the HTTP request.

### `boolean` mute()
Mutes the member in its guild.

### `boolean` unmute()
Unmutes the member in its guild.

### `boolean` deafen()
Deafens the member in its guild.

### `boolean` undeafen()
Undeafens the member in its guild.

### `boolean` kick([reason])
- reason: string

Equivalent to `Member.guild:kickUser(Member.user, reason)`

### `boolean` ban([reason, days])
- reason: string
- days: number

Equivalent to `Member.guild:banUser(Member.user, reason, days)`

### `boolean` unban([reason])
- reason: string

Equivalent to `Member.guild:unbanUser(Member.user, reason)`

## Properties

### `ArrayIterable` roles

An iterable array of guild roles that the member has. This does not explicitly
include the default everyone role. Object order is not guaranteed.

### `string` name

If the member has a nickname, then this will be equivalent to that nickname.
Otherwise, this is equivalent to `Member.user.username`.

### `string|nil` nickname

The member's nickname, if one is set.

### `string|nil` joinedAt

The date and time at which the current member joined the guild, represented as
an ISO 8601 string plus microseconds when available. Member objects generated
via presence updates lack this property.

### `GuildVoiceChannel|nil` voiceChannel

The voice channel to which this member is connected in the current guild.

### `boolean` muted

Whether the member is voice muted in its guild.

### `boolean` deafened

Whether the member is voice deafened in its guild.

### `Guild` guild

The guild in which this member exists.

### `Role` highestRole

The highest positioned role that the member has. If the member has no
explicit roles, then this is equivalent to `Member.guild.defaultRole`.
