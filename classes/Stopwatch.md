#### Utility that measures elapsed time with nanosecond precision.

### Class Properties
| Name         | Type   | Mutable | Description                  |
| ------------ | ------ |:-------:| ---------------------------- |
| hours        | number |         | Elapsed time in hours        |
| microseconds | number |         | Elapsed time in microseconds |
| milliseconds | number |         | Elapsed time in milliseconds |
| minutes      | number |         | Elapsed time in minutes      |
| nanoseconds  | number |         | Elapsed time in nanoseconds  |
| seconds      | number |         | Elapsed time in seconds      |

### Class Methods
| Prototype | Interface | Description                                           |
| --------- | ----- | ----------------------------------------------------- |
| pause()   | Local | Effectively pauses the stopwatch until it is resumed. |
| restart() | Local | Sets the stopwatch's time to zero.                    |
| resume()  | Local | Effectively resumes the stopwatch if it is paused.    |

