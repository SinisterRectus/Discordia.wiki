#### The client's handler of voice connections.

### Class Properties
| Name        | Type     | Mutable | Description                                           |
| ----------- | -------- |:-------:| ----------------------------------------------------- |
| connections | function |         | An iterator for the client's active voice connections |

### Class Methods
| Prototype        | Description                                                |
| ---------------- | ---------------------------------------------------------- |
| loadOpus(path)   | Loads a dynamic libopus file (.dll, .so).                  |
| loadSodium(path) | Loads a dynamic libsodium file (.dll, .so).                |
| pauseStreams()   | Pauses active audio streams for all existing connections.  |
| resumeStreams()  | Resumes active audio streams for all existing connections. |
| stopStreams()    | Stops active audio streams for all existing connections.   |

