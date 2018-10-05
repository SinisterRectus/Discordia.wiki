## *extends [[Snowflake]]*

Represents an entry made into a guild's audit log.

## Properties
| Name | Type | Description |
|-|-|-|
| changes | table/nil | A table of audit log change objects. The key represents the property of the changed target and the value contains a table of `new` and possibly `old`, representing the property's new and old value. |
| options | table/nil | A table of optional audit log information. |
| actionType | number | The action type the audit log entry represents. Use the `actionType` enumeration for a human-readable representation. |
| targetId | string/nil | The [[Snowflake]] ID of the affected object. |
| reason | string/nil | The reason provided by the user for the change. |
| guild | [[Guild]] | The guild to which this audit log entry belongs to. |
## Methods

### getTarget()
>
>Gets the target object of the affected entity. The target can be one of the following: [[Guild]], [[GuildChannel]], [[User]], [[Member]], [[Role]], [[Webhook]], [[Emoji]], nil 
>
>Returns: *

### getBeforeAfter()
>
>Returns two tables that contain the target's properties before and after the change respectively.
>
>Returns: table, table

### getUser()
>
>Gets the user who performed the changes.
>
>Returns: [[User]]

### getMember()
>
>Returns the member object of the user who performed the changes. Functionally equivalent to `AuditLogEntry.guild.members:get(AuditLogEntry:getUser().id)`
>
Returns: [[Member]]

