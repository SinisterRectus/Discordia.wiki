## *extends [[Emitter]]*

### Clock()

Used to periodically execute code according to the ticking of the system clock
rather than an arbitrary interval.

## Methods

### start(utc)
- [utc]: boolean

Starts the main loop for the clock. If a truthy argument is passed, then UTC
time is used; otherwise, local time is used. As the clock ticks, an event is
emitted for every `os.date` value change. The event name is the key of the value
that changed and the event argument is the corresponding date table.

### stop()
Stops the main loop for the clock.
