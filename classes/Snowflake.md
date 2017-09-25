## *extends [[Container]]*

Abstract base class that defines the base methods and/or properties for all
Discord objects that have a Snowflake ID.

## Properties

### `string` id

The Snowflake ID that can be used to identify the object. This is guaranteed to
be unique except in cases where an object shares the ID of its parent.

### `number` createdAt

The Unix time in seconds at which this object was created by Discord. Additional
decimal points may be present, though only the first 3 (milliseconds) should be
considered accurate.

Equivalent to `Date.parseSnowflake(Snowflake.id)`.

### `string` timestamp

The date and time at which this object was created by Discord, represented as
an ISO 8601 string plus microseconds when available.

Eqvuivalent to `Date.fromSnowflake(Snowflake.id):toISO()`.
