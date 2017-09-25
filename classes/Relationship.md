## *extends [[UserPresence]]*

Represents a relationships between the current user and another Discord user.
This is generally either a friend or a blocked user. This class should only be
relevant to user-accounts; bots cannot normally have relationships.

## Properties

### `string` name

Equivalent to `Relationship.user.username`.

### `number` type

The relationship type. See the `relationshipType` enumeration for a
human-readable representation.
