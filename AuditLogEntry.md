## *extends [[Snowflake]]*

Represents an entry made into a guild's audit log.

## Methods

### `*` getTarget()
Gets the target object of the affected entity. The returned object can be:
 - [[Guild]]
 - [[GuildChannel]]
 - [[User]]
 - [[Member]]
 - [[Role]]
 - [[Webhook]]
 - [[Emoji]]
 - nil

### `table`, `table` getBeforeAfter()
Returns two table's of the target's properties before the change, and after the change.

### `User` getUser()
Gets the user who performed the changes.

### `Member` getMember()
Gets the member object of the user who performed the changes.

## Properties

### `table | nil` changes
A table of audit log change objects. The key represents the property of the changed target and the value contains a table of `new` and possibly `old`, representing the property's new and old value.

### `table | nil` options
A table of optional audit log information.

### `number` actionType
The action type. Use the `actionType `enumeration for a human-readable representation.

### `string | nil` targetId
The Snowflake ID of the affected entity. Will be `nil` for certain targets.

### `string | nil` reason
The reason provided by the user for the change.

### `Guild` guild
The guild in which this audit log entry was found.