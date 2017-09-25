## *extends [[Channel]]*

Abstract base class that defines the base methods and/or properties for all
Discord guild channels.

## Methods

### `boolean` setName(name)
- name: string

Sets the channel's name. This must be between 2 and 100 characters in length.

### `boolean` setCategory(id)
- id: Channel ID Resolvable

Sets the channel's parent category.

### `boolean` moveUp([n])
- n: number

Moves a channel up its list. The parameter `n` indicates how many spaces the
channel should be moved, clamped to the highest position, with a default of 1 if
it is omitted. This will also normalize the positions of all channels.

### `boolean` moveDown([n])
- n: number

Moves a channel down its list. The parameter `n` indicates how many spaces the
channel should be moved, clamped to the lowest position, with a default of 1 if
it is omitted. This will also normalize the positions of all channels.

### `Invite` createInvite([payload])
- payload: table

Creates an invite to the channel. Optional payload fields are:
- max_age:number time in seconds until expiration, default = 86400 (24 hours)
- max_uses:number total number of uses allowed, default = 0 (unlimited)
- temporary:boolean whether the invite grants temporary membership, default = false
- unique:boolean whether a unique code should be guaranteed, default = false

### `Cache` getInvites()

Returns a newly constructed cache of all invite objects for the channel. The
cache and its objects are not automatically updated via gateway events. You must
call this method again to get the updated objects.

### `PermissionOverwrite` getPermissionOverwriteFor(object)
- object: Role|Member

Returns a permission overwrite object corresponding to the provided member or
role object. If a cached overwrite is not found, an empty overwrite with
zero-permissions is returned instead. Therefore, this can be used to create a
new overwrite when one does not exist. Note that the member or role must exist
in the same guild as the channel does.

### `boolean` delete()
Permanently deletes the channel. This cannot be undone!

## Properties

### `Cache` permissionOverwrites
An iterable cache of all overwrites that exist in this channel. To access an
overwrite that may exist, but is not cached, use `GuildChannel:getPermissionOverwriteFor`.

### `string` name
The name of the channel. This should be between 2 and 100 characters in length.

### `number` position
The position of the channel, where 0 is the highest.

### `Guild` guild
The guild in which this channel exists.

### `GuildCategoryChannel|nil` category
The parent channel category that may contain this channel.
