#### Represents a Discord message reaction.

### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object                              |

### Class Properties
| Name    | Type            | Mutable | Description                                     |
| ------- | --------------- |:-------:| ----------------------------------------------- |
| count   | number          |         | How many times this reaction has been used      |
| emoji   | Emoji or string |         | The emoji that this reaction represents         |
| me      | boolean         |         | Whether the current user has used this reaction |
| message | Message         |         | The message for which this reaction exists      |

