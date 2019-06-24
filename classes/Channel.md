#### *extends [[Snowflake]]*

Abstract base class that defines the base methods and properties for all Discord channel types.

*Instances of this class should not be constructed by users.*

## Properties Inherited From [[Snowflake]]

| Name | Type | Description |
|-|-|-|
| createdAt | number | The Unix time in seconds at which this object was created by Discord. Additional decimal points may be present, though only the first 3 (milliseconds) should be considered accurate.  Equivalent to `Date.parseSnowflake(Snowflake.id)`. |
| id | string | The Snowflake ID that can be used to identify the object. This is guaranteed to be unique except in cases where an object shares the ID of its parent. |
| timestamp | string | The date and time at which this object was created by Discord, represented as an ISO 8601 string plus microseconds when available.  Equivalent to `Date.fromSnowflake(Snowflake.id):toISO()`. |
## Properties

| Name | Type | Description |
|-|-|-|
| mentionString | string | A string that, when included in a message content, may resolve as a link to a channel in the official Discord client. |
| type | number | The channel type. See the `channelType` enumeration for a human-readable representation. |
## Methods Inherited From [[Snowflake]]

### __hash()
>
>Returns `Snowflake.id`
>
>Returns: string

### getDate()
>
>Returns a unique Date object that represents when the object was created by Discord.  Equivalent to `Date.fromSnowflake(Snowflake.id)`
>
>Returns: [[Date]]

