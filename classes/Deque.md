#### Implementation of a double-ended queue.

### Class Properties
| Name  | Type   | Mutable | Description                       |
| ----- | ------ |:-------:| --------------------------------- |
| count | number |         | How many objects are in the deque |

### Class Methods
| Prototype      | Description                                                             |
| -------------- | ----------------------------------------------------------------------- |
| iter()         | Returns an iterator for the objects in the deque, from left to right.   |
| peekLeft()     | Returns the object at the left side of the deque, but does not pop it.  |
| peekRight()    | Returns the object at the right side of the deque, but does not pop it. |
| popLeft()      | Pop an object from the left side of the deque and return it.            |
| popRight()     | Pop and object from the right side of the deque and return it.          |
| pushLeft(obj)  | Push an object to the left side of the deque.                           |
| pushRight(obj) | Push an object to the right side of the deque.                          |

