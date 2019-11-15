Represents a length of time and provides utilities for converting to and from different formats with millisecond precision.

## Constructor

### Time()

## Static Methods

### fromDays(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as days, where a day is equal to 24 hours.

**Returns:** [[Time]]

----

### fromHours(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as hours, where an hour is equal to 60 minutes.

**Returns:** [[Time]]

----

### fromMilliseconds(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as milliseconds, the base unit represented.

**Returns:** [[Time]]

----

### fromMinutes(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as minutes, where a minute is equal to 60 seconds.

**Returns:** [[Time]]

----

### fromSeconds(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as seconds, where a second is equal to 1000 milliseconds.

**Returns:** [[Time]]

----

### fromTable(t)

| Parameter | Type |
|-|-|
| t | table |

Constructs a new Time object from a table of time values where the keys are defined in the constructors above (eg: `weeks`, `days`, `hours`).

**Returns:** [[Time]]

----

### fromWeeks(t)

| Parameter | Type |
|-|-|
| t | number |

Constructs a new Time object from a value interpreted as weeks, where a week is equal to 7 days.

**Returns:** [[Time]]

----

## Methods

### toDays()

Returns the total number of days that the time object represents.

**Returns:** number

----

### toHours()

Returns the total number of hours that the time object represents.

**Returns:** number

----

### toMilliseconds()

Returns the total number of milliseconds that the time object represents.

**Returns:** number

----

### toMinutes()

Returns the total number of minutes that the time object represents.

**Returns:** number

----

### toSeconds()

Returns the total number of seconds that the time object represents.

**Returns:** number

----

### toString()

Returns a string from the normalized time values that can be used to represent the time object in a string form.

**Returns:** string

----

### toTable()

Returns a table of normalized time values that can be used to represent the time object in a more human-readable form.

**Returns:** number

----

### toWeeks()

Returns the total number of weeks that the time object represents.

**Returns:** number

----

