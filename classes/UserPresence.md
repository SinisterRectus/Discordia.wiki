## *extends [[Container]]*

Abstract base class that defines the base methods and/or properties for
classes that represent a user's current presence information. Note that any
method or property that exists for the User class is also available in the
UserPresence class and its subclasses.

## Properties

### `string|nil` gameName
The game that the user is currently playing.

### `number|nil` gameType
The type of user's game status. See the `gameType` enumeration for a
human-readable representation.

### `string|nil` gameURL
The URL that is set for a user's streaming game status.

### `string` status
The user's online status (online, dnd, idle, offline).

### `User` user
The user that this presence represents.
