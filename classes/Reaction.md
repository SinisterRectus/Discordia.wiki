## *extends [[Container]]*

Represents an emoji that has been used to react to a Discord text message. Both
standard and custom emojis can be used.

## Methods

### `SecondaryCache` getUsers()
Returns a newly constructed cache of all users that have used this reaction in
its parent message. The cache is not automatically updated via gateway events,
but the internally referenced user objects may be updated. You must call this
method again to guarantee that the objects are update to date.

### `boolean` delete([id])
- id: User ID Resolveable

Equivalent to `Reaction.message:removeReaction(Reaction)`

## Properties

### `string|nil` emojiId
The ID of the emoji used in this reaction if it is a custom emoji.

### `string` emojiName
The name of the emoji used in this reaction if it is a custom emoji. Otherwise,
this will be the raw string for a standard emoji.

### `string|nil` emojiURL
The URL that can be used to view a full version of the emoji used in this
reaction if it is a custom emoji.

### `boolean` me
Whether the current user has used this reaction.

### `number` count
The total number of users that have used this reaction.

### `Message` message
The message on which this reaction exists.
