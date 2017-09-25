### Emitter()

Implements an asynchronous event emitter where callbacks can be subscribed to
specific named events. When events are emitted, the callbacks are called in the
order that they were originally registered.

## Methods

### `function` on(name, fn)
- name: string
- fn: function

Subscribes a callback to be called every time the named event is emitted.
Callbacks registered with this method will automatically be wrapped as a new
coroutine when they are called. Returns the original callback for convenience.

### `function` once(name, fn)
- name: string
- fn: function

Subscribes a callback to be called only the first time this event is emitted.
Callbacks registered with this method will automatically be wrapped as a new
coroutine when they are called. Returns the original callback for convenience.

### `function` onSync(name, fn)
- name: string
- fn: function

Subscribes a callback to be called every time the named event is emitted.
Callbacks registered with this method are not automatically wrapped as a
coroutine. Returns the original callback for convenience.

### `function` onceSync(name, fn)
- name: string
- fn: function

Subscribes a callback to be called only the first time this event is emitted.
Callbacks registered with this method are not automatically wrapped as a
coroutine. Returns the original callback for convenience.

### emit(name[, ...])
- name: string
- ...: *

Emits the named event and a variable number of arguments to pass to the event
callbacks.

### `function` getListeners(name)
- name: string

Returns an iterator for all callbacks registered to the named event.

### `number` getListenerCount(name)
- name: string

Returns the number of callbacks registered to the named event.

### removeListener(name, fn)
- name: string
- fn: function

Unregisters all instances of the callback from the named event.

### removeAllListeners(name)
- name: string

Unregisters all callbacks from the named event.

### `boolean`, `...` waitFor(name[, timeout])
- name: string
- timeout: number

When called inside of a coroutine, this will yield the coroutine until the
specific named event is emitted or until a timeout (in milliseconds) expires.
If the coroutine is resumed by the event, then `true` is returned with any event
arguments. If the coroutine is resumed by the timeout's expiration, then `false`
is returned without any other arguments.
