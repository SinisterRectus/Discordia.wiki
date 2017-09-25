## *extends [[Container]]*

Represents an invitation to a Discord guild channel. Invites can be used to join
a guild, though they are not always permanent.

## Methods

### `delete` delete()
Permanently deletes the invite. This cannot be undone!

## Properties

### `string` code
The invite's code which can be used to identify the invite.

### `string` guildId
The Snowflake ID of the guild to which this invite belongs.

### `string` guildName
The name of the guild to which this invite belongs.

### `string` channelId
The Snowflake ID of the channel to which this belongs.

### `string` channelName
The name of the channel to which this invite belongs.

### `number` channelType
The type of the channel to which this invite belongs. Use the `channelType`
enumeration for a human-readable representation.

### `string|nil` guildIcon
The hash for the guild's custom icon, if one is set.

### `string|nil` guildSplash
The hash for the guild's custom splash, if one is set.

### `string|nil` guildIconURL
The URL that can be used to view the guild's icon, if one is set.

### `string|nil` guildSplashURL
The URL that can be used to view the guild's splash, if one is set.

### `User|nil` inviter
The object of the user that created the inviter. This will not exist if the
invite is a guild widget or a vanity invite.

### `number|nil` uses
How many times this invite has been used. This will not exist if the invite is
accessed via `Client:getInvite`.

### `number|nil` maxUses
The maximum amount of times this invite can be used. This will not exist if the
invite is accessed via `Client:getInvite`.

### `number|nil` maxAge
How long, in seconds, this invite lasts before it expires. This will not exist
if the invite is accessed via `Client:getInvite`.

### `boolean|nil` temporary
Whether the invite grants temporary membership. This will not exist if the
invite is accessed via `Client:getInvite`.

### `string|nil` createdAt
The date and time at which the invite was created, represented as an ISO 8601
string plus microseconds when available. This will not exist if the invite is
accessed via `Client:getInvite`.

### `boolean|nil` revoked
Whether the invite has been revoked. This will not exist if the invite is
accessed via `Client:getInvite`.
