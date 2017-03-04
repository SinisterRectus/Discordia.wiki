#### Event emitter for system clock changes.

### Methods Inherited From [[Emitter]]
| Prototype                      | Interface | Description                                                                                       |
| ------------------------------ | ----- | ------------------------------------------------------------------------------------------------- |
| emit(name[, ...])              | Local | Emits a named event with an optional variable amount of arguments.                                |
| getListenerCount(name)         | Local | Returns the number of listeners that are registered to a named event.                             |
| getListeners(name)             | Local | Returns a iterator for the listeners registered to a named event.                                 |
| on(name, listener)             | Local | Registers a listener function that is called every time a named event is emitted.                 |
| once(name, listener)           | Local | Registers a listener function that is called once and unregistered when a named event is emitted. |
| propagate(name, target)        | Local | Causes all named event emissions to propagates to another target emitter.                         |
| removeAllListeners(name)       | Local | Unregisters all listeners from a named event.                                                     |
| removeListener(name, listener) | Local | Unregisters a listener from a named event.                                                        |

### Class Methods
| Prototype    | Interface | Description                                          |
| ------------ | ----- | ---------------------------------------------------- |
| start([utc]) | Local | Starts the clock. For UTC time keeping, pass `true`. |
| stop()       | Local | Stops the clock. Event listeners are not removed.    |

