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
| Prototype            | Description                                                                        |
| -------------------- | ---------------------------------------------------------------------------------- |
| add(obj)             | Adds an object to the cache. Must match the defined type.                          |
| find(predicate)      | Returns the first object found that satisfies a predicate.                         |
| findAll(predicate)   | Returns an iterator for all objects that satisfy a predicate.                      |
| get([key,] value)    | Returns the first object that matches provided (key, value) pair.                  |
| getAll([key, value]) | Returns an iterator for all objects that match the (key, value) pair.              |
| has(obj)             | Returns a boolean indicating whether the cache contains the specified object.      |
| iter([reverse])      | Equivalent to `iterFirstToLast` (or `iterLastToFirst` if reverse is `true`).       |
| keys()               | Returns an array-like Lua table of all of the cached objects' keys, sorted by key. |
| merge(array)         | Adds many new Discord object from an array of JSON data tables.                    |
| new(data)            | Adds a new Discord object from a JSON data table and returns the object.           |
| remove(obj)          | Remove an object from the cache. Must match the defined type.                      |
| values()             | Returns an array-like Lua table of all of the cached objects, sorted by key.       |

### Class Methods
| Prototype         | Description                                                                      |
| ----------------- | -------------------------------------------------------------------------------- |
| iterFirstToLast() | Returns an iterator for the objects in order of first (oldest) to last (newest). |
| iterLastToFirst() | Returns an iterator for the objects in order of last (newest) to first (oldest). |

