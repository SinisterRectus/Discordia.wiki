#### The client's handler of voice connections.

### Class Properties
| Name        | Type     | Mutable | Description                                           |
| ----------- | -------- |:-------:| ----------------------------------------------------- |
| connections | function |         | An iterator for the client's active voice connections |

### Class Methods
| Prototype        | Interface | Description                                                |
| ---------------- | ----- | ---------------------------------------------------------- |
| loadOpus(path)   | Local | Loads a dynamic libopus file (.dll, .so).                  |
| loadSodium(path) | Local | Loads a dynamic libsodium file (.dll, .so).                |
| pauseStreams()   | WS    | Pauses active audio streams for all existing connections.  |
| resumeStreams()  | WS    | Resumes active audio streams for all existing connections. |
| stopStreams()    | WS    | Stops active audio streams for all existing connections.   |

