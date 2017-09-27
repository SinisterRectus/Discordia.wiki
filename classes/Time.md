Represents a length of time and provides utilities for converting
to and from different formats with millisecond precision.

## Static Methods

### `Time` fromWeeks(t)
- t: number

Constructs a new Time object from a value interpreted as weeks, where a week
is equal to 7 days.

### `Time` fromDays(t)
- t: number

Constructs a new Time object from a value interpreted as days, where a day is
equal to 24 hours.

### `Time` fromHours(t)
- t: number

Constructs a new Time object from a value interpreted as hours, where an hour is
equal to 60 minutes.

### `Time` fromMinutes(t)
- t: number

Constructs a new Time object from a value interpreted as minutes, where a minute
is equal to 60 seconds.

### `Time` fromSeconds(t)
- t: number

Constructs a new Time object from a value interpreted as seconds, where a second
is equal to 1000 milliseconds.

### `Time` fromMilliseconds(t)
- t: number

Constructs a new Time object from a value interpreted as milliseconds, the base
unit represented.

### `Time` fromTable(t)
- t: table

Constructs a new Time object from a table of time values where the keys are
defined in the constructors above (eg: `weeks`, `days`, `hours`).

## Methods

### `number` toWeeks()

Returns the total number of weeks that the time object represents.

### `number` toDays()

Returns the total number of days that the time object represents.

### `number` toHours()

Returns the total number of hours that the time object represents.

### `number` toMilliseconds()

Returns the total number of minutes that the time object represents.

### `number` toSeconds()

Returns the total number of seconds that the time object represents.

### `number` toMilliseconds()

Returns the total number of milliseconds that the time object represents.

### `table` toTable()

Returns a table of normalized time values that can be used to represent the
time object in a more human-readable form.
