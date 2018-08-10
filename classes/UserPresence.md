#### *extends [[Container]]*

Abstract base class that defines the base methods and/or properties for classes that represent a user's current presence information. Note that any method or property that exists for the User class is also available in the UserPresence class and its subclasses.

*Instances of this class should not be constructed by users.*

## Properties Inherited From [[Container]]

| Name | Type | Description |
|-|-|-|
| client | [[Client]] | A shortcut to the client object to which this container is visible. |
| parent | [[Container]]/[[Client]] | The parent object of to which this container is a child. For example, the parent of a role is the guild in which the role exists. |
## Properties

| Name | Type | Description |
|-|-|-|
| activity | [[Activity]] | The Activity that this presence represents. |
| status | string | The user's online status (online, dnd, idle, offline). |
| user | [[User]] | The user that this presence represents. |
## Methods Inherited From [[Container]]

### __eq()
>
>Defines the behavior of the `==` operator. Allows containers to be directly compared according to their type and `__hash` return values.
>
>Returns: boolean

### __tostring()
>
>Defines the behavior of the `tostring` function. All containers follow the format `ClassName: hash`.
>
>Returns: string

## Methods

### __hash()
>
>Returns `UserPresence.user.id`
>
>Returns: string

