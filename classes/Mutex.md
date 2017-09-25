Mutual exclusion class used to control Lua coroutine execution order.

### @method lock
- prepend: boolean

If the mutex is not active (if a coroutine is not queued), this will activate
the mutex; otherwise, this will yield and queue the current coroutine.

### @method unlock

If the mutex is active (if a coroutine is queued), this will dequeue and resume
the next available coroutine; otherwise, this will deactive the mutex.

### @method unlockAfter
- delay: number
**Returns: **`userdata

Asynchronously unlocks the mutex after a specified time in milliseconds. The
relevant `uv_timer` object is returned.
