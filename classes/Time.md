Represents a length of time and provides utilities for converting
to and from different formats with millisecond precision.

@static fromWeeks
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as weeks, where a week
is equal to 7 days.

@static fromDays
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as days, where a day is
equal to 24 hours.

@static fromHours
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as hours, where an hour is
equal to 60 minutes.

@static fromMinutes
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as minutes, where a minute
is equal to 60 seconds.

@static fromSeconds
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as seconds, where a second
is equal to 1000 milliseconds.

@static fromMilliseconds
- t: number
**Returns: **`Time

Constructs a new Time object from a value interpreted as milliseconds, the base
unit represented.

@static fromTable
- t: table
**Returns: **`Time

Constructs a new Time object from a table of time values where the keys are
defined in the construtors above (eg: `weeks`, `days`, `hours`).

### @method toWeeks
**Returns: **`number

Returns the total number of weeks that the time object represents.

### @method toDays
**Returns: **`number

Returns the total number of days that the time object represents.

### @method toHours
**Returns: **`number

Returns the total number of hours that the time object represents.

### @method toMilliseconds
**Returns: **`number

Returns the total number of minutes that the time object represents.

### @method toSeconds
**Returns: **`number

Returns the total number of seconds that the time object represents.

### @method toMilliseconds
**Returns: **`number

Returns the total number of milliseconds that the time object represents.

### @method toTable
**Returns: **`table

Returns a table of normalized time values that can be used to represent the
time object in a more human-readable form.
