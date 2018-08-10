#### *extends [[Cache]]*

Extends the functionality of a regular cache by making use of weak references to the objects that are cached. If all references to an object are weak, as they are here, then the object will be deleted on the next garbage collection cycle.

*Instances of this class should not be constructed by users.*

## Methods Inherited From [[Cache]]

### get(k)
>| Parameter | Type |
>|-|-|
>| k | *|
>
>Returns an individual object by key, where the key should match the result of calling `__hash` on the contained objects. Unlike Iterable:get, this method operates with O(1) complexity.
>
>Returns: *

### iter()
>
>Returns an iterator that returns all contained objects. The order of the objects is not guaranteed.
>
>Returns: function

