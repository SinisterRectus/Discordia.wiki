## *extends [[Snowflake]]*

Represents a handle used to send webhook messages to a guild text channel in a
one-way fashion. This class defines methods and properties for managing the
webhook, not for sending messages.

## Methods

### `string` getAvatarURL([size, ext])
- size: number
- ext: string

Returns a URL that can be used to view the webhooks's full avatar. If provided,
the size must be a power of 2 while the extension must be a valid image format.
If the webhook does not have a custom avatar, the default URL is returned.

### `string` getDefaultAvatarURL([size])
- size: number

Returns a URL that can be used to view the webhooks's default avatar.

### `boolean` setName(name)
- name: string

Sets the webhook's name. This must be between 2 and 32 characters in length.

### `boolean` setAvatar(avatar)
- avatar: Base64 Resolveable

Sets the webhook's avatar. If `nil` is passed, the avatar is removed.

### `boolean` delete()
Permanently deletes the webhook. This cannot be undone!

## Properties

### `string` guildId

The ID of the guild in which this webhook exists.

### `string` channelId

The ID of the channel in which this webhook exists.

### `User|nil` user

The user that created this webhook.

### `string` token

The token that can be used to access this webhook.

### `string` name

The name of the webhook. This should be between 2 and 32 characters in length.

### `string|nil` avatar

The hash for the webhook's custom avatar, if one is set.

### `string|nil` avatarURL

Equivalent to the result of calling `Webhook:getAvatarURL()`.

### `number` defaultAvatar

The default avatar for the webhook. See the `defaultAvatar` enumeration for
a human-readable representation. This should always be `defaultAvatar.blurple`.

### `string` defaultAvatarURL

Equivalent to the result of calling `Webhook:getDefaultAvatarURL()`.
