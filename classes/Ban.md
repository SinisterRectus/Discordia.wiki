## *extends [[Container]]*

Represents a Discord guild ban. Essentially a combination of the banned user and
a reason explaining the ban, if one was provided.

## Methods

### `boolean` delete()

Deletes the ban object, essentially unbanning the corresponding user.
Equivalent to `Ban.guild:unbanUser(Ban.user)`.

## Properties

### `string|nil` reason

The reason for the ban, if one was set. This should be from 1 to 512 characters
in length.

### `Guild` guild

The guild in which this ban object exists.

### `User` user

The user that this ban object represents.
