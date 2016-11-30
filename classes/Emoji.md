#### Represents a custom Discord emoji.

### Properties Inherited From [[Container]]
| Name   | Type   | Mutable | Description                                        |
| ------ | ------ |:-------:| -------------------------------------------------- |
| client | Client |         | Client object to which the Discord object is known |
| parent | *      |         | Parent Discord object                              |

### Properties Inherited From [[Snowflake]]
| Name      | Type   | Mutable | Description                                                       |
| --------- | ------ |:-------:| ----------------------------------------------------------------- |
| createdAt | number |         | Unix time in seconds at which the object was created by Discord   |
| id        | string |         | Snowflake ID for the object                                       |
| timestamp | string |         | ISO 8601 date and time at which the object was created by Discord |

### Class Properties
| Name          | Type    | Mutable | Description                                                  |
| ------------- | ------- |:-------:| ------------------------------------------------------------ |
| guild         | Guild   |         | Discord guild in which the emoji exists                      |
| managed       | boolean |         | Whether the emoji is managed by an integration               |
| name          | string  |         | Emoji name                                                   |
| requireColons | boolean |         | Whether the emoji must be wrapped by colons                  |
| string        | string  |         | Discord client resolveable string similar to a mentionString |
| url           | string  |         | URL that points to the emoji's image file                    |

