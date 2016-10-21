Extends the `Base` class. `User` is an abstract class representing Users (or Members) of a Discord server. `Member` is an alias for `User`.

---

### Methods

#### `sendMessage(content)` -> `Message`
- content - string

This sends a Private message containing `content` to a specified User.

#### `ban(server)`
- server - `Server` object

Kicks a user from the server and prevents them from rejoining. Discord bans are by IP address.

Related: `server:banUser(user)`

#### `unban(server)`
- server - `Server` object

Allows a previously banned member to rejoin the server. For them to rejoin, they must receive a valid Invite.

Related: `server:unbanUser(user)`

#### `kick(server)`
- server - `Server` object

Kicks a user from the server. This user may rejoin if they have a valid Invite.

Related: `server:kickUser(user)`

#### `getAvatarUrl()`

Returns a string URL showing the user's current avatar.

#### `getMentionString()`

Returns a string containing the Users mention (@user). Can be used to mention the player in a message sent on the server.

### Properties

#### `id`

Returns the ID of the User specified.

#### `username`

Returns the Username of the User specified.

#### `bot `

Returns True or False whether the User is a bot or not.

#### `discriminator`

Returns user's discriminator. (#5342)

#### `avatar `

Returns user's avatar.

