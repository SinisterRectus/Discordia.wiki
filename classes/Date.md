### Date([seconds, microseconds])
- seconds: number
- microseconds: number

Represents a single moment in time and provides utilities for converting
to and from different date and time formats. Although microsecond precision is
available, most formats are implemented with only second precision.

## Static Methods

### `number`, `number` parseISO(str)
- str: string

Converts an ISO 8601 string into a Unix time in seconds. For compatibility
with Discord's timestamp format, microseconds are also provided as a second
return value.

### `number` parseHeader(str)
- str: string

Converts an RFC 2822 string (an HTTP Date header) into a Unix time in seconds.

### `number` parseSnowflake(id)
- id: string

Converts a Discord/Twitter Snowflake ID into a Unix time in seconds. Additional
decimal points may be present, though only the first 3 (milliseconds) should be
considered accurate.

### `number` parseTable(tbl)
- tbl: table

Interprets a Lua date table as a local time and converts it to a Unix time in
seconds. Equivalent to `os.time(tbl)`.

### `number` parseTableUTC(tbl)
- tbl: table

Interprets a Lua date table as a UTC time and converts it to a Unix time in
seconds. Equivalent to `os.time(tbl)` with a correction for UTC.

### `Date` fromISO(str)
- str: string

Constructs a new Date object from an ISO 8601 string. Equivalent to
`Date(Date.parseISO(str))`.

### `Date` fromHeader(str)
- str: string

Constructs a new Date object from an RFC 2822 string. Equivalent to
`Date(Date.parseHeader(str))`.

### `Date` fromSnowflake(str)
- id: string

Constructs a new Date object from a Discord/Twitter Snowflake ID. Equivalent to
`Date(Date.parseSnowflake(id))`.

### `Date` fromTable(tbl)
- tbl: table

Constructs a new Date object from a Lua date table interpreted as a local time.
Equivalent to `Date(Date.parseTable(tbl))`.

### `Date` fromTableUTC(tbl)
- tbl: table

Constructs a new Date object from a Lua date table interpreted as a UTC time.
Equivalent to `Date(Date.parseTableUTC(tbl))`.

### `Date` fromSeconds(t)
- t: number

Constructs a new Date object from a Unix time in seconds.

### `Date` fromMilliseconds(t)
- t: number

Constructs a new Date object from a Unix time in milliseconds.

### `Date` fromMicroseconds(t)
- t: number

Constructs a new Date object from a Unix time in microseconds.

## Methods

### `string` toISO([sep, tz])
- [sep]: string
- [tz]: string

Returns an ISO 8601 string that represents the stored date and time. If `sep`
and `tz` are both provided, then they are used as a custom separator and
timezone; otherwise, `T` is used for the separator and `+00:00` is used for the
timezone, plus microseconds if available.

### `string` toHeader()

Returns an RFC 2822 string that represents the stored date and time.

### `string` toSnowflake()

Returns a synthetic Discord Snowflake ID based on the stored date and time.
Note that `Date.fromSnowflake(id):toSnowflake()` will most likely not return the
original Snowflake.

### `table` toTable()

Returns a Lua date table that represents the stored date and time as a local
time. Equivalent to `os.date('*t', s)` where `s` is the Unix time in seconds.

### `table` toTableUTC()

Returns a Lua date table that represents the stored date and time as a UTC
time. Equivalent to `os.date('!*t', s)` where `s` is the Unix time in seconds.

### `number` toSeconds()

Returns a Unix time in seconds that represents the stored date and time.

### `number` toMilliseconds()

Returns a Unix time in milliseconds that represents the stored date and time.

### `number` toMicroseconds()

Returns a Unix time in microseconds that represents the stored date and time.

### `number`, `number` toParts()

Returns the seconds and microseconds that are stored in the date object.
