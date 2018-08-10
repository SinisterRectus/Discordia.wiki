#### *extends [[UserPresence]]*

Represents a relationship between the current user and another Discord user. This is generally either a friend or a blocked user. This class should only be relevant to user-accounts; bots cannot normally have relationships.

*Instances of this class should not be constructed by users.*

## Properties Inherited From [[UserPresence]]

| Name | Type | Description |
|-|-|-|
| activity | [[Activity]] | The Activity that this presence represents. |
| status | string | The user's online status (online, dnd, idle, offline). |
| user | [[User]] | The user that this presence represents. |
## Properties

| Name | Type | Description |
|-|-|-|
| name | string | Equivalent to `Relationship.user.username`. |
| type | number | The relationship type. See the `relationshipType` enumeration for a human-readable representation. |
## Methods Inherited From [[UserPresence]]

### __hash()
>
>Returns `UserPresence.user.id`
>
>Returns: string

