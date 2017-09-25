## **extends [[Snowflake]]*]]*

Represents a custom emoji object usable in message content and reactions.
Standard unicode emojis do not have a class; they are just strings.

## Properties

### `string` name
The name of the emoji.

### `Guild` guild
The guild in which the emoji exists.

### `string` mentionString
A string that, when included in a message content, may resolve as an emoji image
in the official Discord client.

### `string` url
The URL that can be used to view a full version of the emoji.

### `boolean` managed
Whether this emoji is managed by an integration such as Twitch or YouTube.

### `boolean` requireColons
Whether this emoji requires colons to be used in the official Discord client.

### `ArrayIterable` roles
An iterable array of roles that may be required to use this emoji, generally
related to integration-managed emojis. Object order is not guaranteed.
