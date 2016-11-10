#### Enhanced Lua table that is used to store Discord objects of the same type.

### Class Properties
| Name  | Type   | Mutable | Description                 |
| ----- | ------ |:-------:| --------------------------- |
| count | number |         | How many objects are cached |

### Class Methods
| Prototype              | Description                                                                   |
| ---------------------- | ----------------------------------------------------------------------------- |
| add(obj)               | Adds an object to the cache. Must match the defined type.                     |
| columns([keys[, ...]]) | Returns a table of object keys in column-format, sorted by first key.         |
| find(predicate)        | Returns the first object found that satisfies a predicate.                    |
| findAll(predicate)     | Returns an iterator for all objects that satisfy a predicate.                 |
| get([key,] value)      | Returns the first object that matches provided (key, value) pair.             |
| getAll([key, value])   | Returns an iterator for all objects that match the (key, value) pair.         |
| has(obj)               | Returns a boolean indicating whether the cache contains the specified object. |
| iter()                 | Returns an iterator for the objects in the queue. Order is not guaranteed.    |
| merge(array)           | Adds many new Discord object from an array of data tables.                    |
| new(data)              | Adds a new Discord object from a data table and returns the object.           |
| remove(obj)            | Remove an object from the cache. Must match the defined type.                 |
| rows([keys[, ...]])    | Returns a table of object keys in row-format, sorted by first key.            |

