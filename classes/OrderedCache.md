#### Extention of Cache that maintains object order using a linked list. If the ordered cache is full, adding a new object will discard the oldest object.

### Properties Inherited From [[Cache]]
| Name  | Type   | Mutable | Description                 |
| ----- | ------ |:-------:| --------------------------- |
| count | number |         | How many objects are cached |

### Class Properties
| Name  | Type   | Mutable | Description                                                                       |
| ----- | ------ |:-------:| --------------------------------------------------------------------------------- |
| first | *      |         | The first, or oldest, object in the cache                                         |
| last  | *      |         | The last, or newest, object in the cache                                          |
| limit | number |         | The maximum amount of objects that can be cached before the cache starts to empty |

### Methods Inherited From [[Cache]]
| Prototype              | Interface | Description                                                                   |
| ---------------------- | ----- | ----------------------------------------------------------------------------- |
| add(obj)               | Local | Adds an object to the cache. Must match the defined type.                     |
| columns([keys[, ...]]) | Local | Returns a table of object keys in column-format, sorted by first key.         |
| find(predicate)        | Local | Returns the first object found that satisfies a predicate.                    |
| findAll(predicate)     | Local | Returns an iterator for all objects that satisfy a predicate.                 |
| get([key,] value)      | Local | Returns the first object that matches provided (key, value) pair.             |
| getAll([key, value])   | Local | Returns an iterator for all objects that match the (key, value) pair.         |
| has(obj)               | Local | Returns a boolean indicating whether the cache contains the specified object. |
| iter([reverse])        | Local | Equivalent to `iterFirstToLast` (or `iterLastToFirst` if reverse is `true`).  |
| merge(array)           | Local | Adds many new Discord object from an array of data tables.                    |
| new(data)              | Local | Adds a new Discord object from a data table and returns the object.           |
| remove(obj)            | Local | Remove an object from the cache. Must match the defined type.                 |
| rows([keys[, ...]])    | Local | Returns a table of object keys in row-format, sorted by first key.            |

### Class Methods
| Prototype         | Interface | Description                                                                      |
| ----------------- | ----- | -------------------------------------------------------------------------------- |
| iterFirstToLast() | Local | Returns an iterator for the objects in order of first (oldest) to last (newest). |
| iterLastToFirst() | Local | Returns an iterator for the objects in order of last (newest) to first (oldest). |

