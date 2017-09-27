## *extends [[Snowflake]]*

Represents an object that is used to allow or deny specific permissions for a
role or member in a Discord guild channel.

## Methods

### `boolean` delete()
Deletes the permission overwrite. This can be undone by created a new version of
the same overwrite.

### `Role|Member` getObject()
Returns the object associated with this overwrite, either a role or member.
This may make an HTTP request if the object is not cached.

### `Permissions` getAllowedPermissions()
Returns a permissions object that represents the permissions that this overwrite
explicitly allows.

### `Permissions` getDeniedPermissions()
Returns a permissions object that represents the permissions that this overwrite
explicitly denies.

### `boolean` setAllowedPermissions(allowed)
- allowed: Permissions Resolveable

Sets the permissions that this overwrite explicitly allows.

### `boolean` setDeniedPermissions(denied)
- denied: Permissions Resolveable

Sets the permissions that this overwrite explicitly denies.

### `boolean` allowPermissions(...)
- ...: Permissions Resolveable(s)

Allows individual permissions in this overwrite.

### `boolean` denyPermissions(...)
- ...: Permissions Resolveable(s)

Denies individual permissions in this overwrite.

### `boolean` clearPermissions(...)
- ...: Permissions Resolveable(s)

Clears individual permissions in this overwrite.

### `boolean` allowAllPermissions()
Allows all permissions in this overwrite.

### `boolean` denyAllPermissions()
Denies all permissions in this overwrite.

### `boolean` clearAllPermissions()
Clears all permissions in this overwrite.

## Properties

### `string` type

The overwrite type; either "role" or "member".

### `GuildChannel` channel

The channel in which this overwrite exists.

### `Guild` guild

The guild in which this overwrite exists. Equivalent to `PermissionOverwrite.channel.guild`.

### `number` allowedPermissions

The number representing the total permissions allowed by this overwrite.

### `number` deniedPermissions

The number representing the total permissions denied by this overwrite.
