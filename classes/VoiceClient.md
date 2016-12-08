#### The main client for handling voice connections and events.

### Class Properties
| Name        | Type     | Mutable | Description                                           |
| ----------- | -------- |:-------:| ----------------------------------------------------- |
| connections | function |         | An iterator for the client's active voice connections |

### Methods Inherited From [[ClientBase]]
| Prototype        | Description                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- |
| error(message)   | Emits an error event if a listener exists, otherwise, prints an error to the console and terminates the process. |
| warning(message) | Emits a warning event if a listener exists, otherwise, prints a warning to the console.                          |

### Methods Inherited From [[Emitter]]
| Prototype                      | Description                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| emit(name[, ...])              | Emits a named event with an optional variable amount of arguments.                                |
| getListenerCount(name)         | Returns the number of listeners that are registered to a named event.                             |
| getListeners(name)             | Returns a iterator for the listeners registered to a named event.                                 |
| on(name, listener)             | Registers a listener function that is called every time a named event is emitted.                 |
| once(name, listener)           | Registers a listener function that is called once and unregistered when a named event is emitted. |
| propagate(name, target)        | Causes all named event emissions to propagates to another target emitter.                         |
| removeAllListeners(name)       | Unregisters all listeners from a named event.                                                     |
| removeListener(name, listener) | Unregisters a listener from a named event.                                                        |

### Class Methods
| Prototype                                  | Description                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| joinChannel(channel[, selfMute, selfDeaf]) | Joins the specified voice channel. A new connection is made if necessary. |
| leaveChannel(channel)                      | Leaves the specified voice channel. Also ends the current connection.     |
| loadOpus(path)                             | Loads a dynamic libopus file (.dll, .so).                                 |
| loadSodium(path)                           | Loads a dynamic libsodium file (.dll, .so).                               |
| pauseStreams()                             | Pauses active audio streams for all existing connections.                 |
| resumeStreams()                            | Resumes active audio streams for all existing connections.                |
| stopStreams()                              | Stops active audio streams for all existing connections.                  |

