## *extends [[TextChannel]]*

Represents a Discord group channel. Essentially a private channel that may have
more than one and up to ten recipients. This class should only be relevant to
user-accounts; bots cannot normally join group channels.

## Methods

### `boolean` setName(name)
- name: string

Sets the channel's name. This must be between 1 and 100 characters in length.

### `boolean` setIcon(icon)
- icon: Base64 Resolveable

Sets the channels's icon. To remove the icon, pass `nil`.

### `boolean` addRecipient(id)
- id: User ID Resolveable

Adds a user to the channel.

### `boolean` removeRecipient(id)
- id: User ID Resolveable

Removes a user from the channel.

### `boolean` leave()
Removes the client's user from the channel. If no users remain, the channel
is destroyed.

## Properties

### `SecondaryCache` recipients
A secondary cache of users that are present in the channel.

### `string` name
The name of the channel.

### `string` ownerId
The Snowflake ID of the user that owns (created) the channel.

### `User` owner
Equivalent to `User.recipients:get(User.ownerId)`.

### `string|nil` icon
The hash for the channel's custom icon, if one is set.

### `string|nil` iconURL
The URL that can be used to view the channels's icon, if one is set.
