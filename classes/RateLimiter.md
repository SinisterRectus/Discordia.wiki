#### Extention of Deque that is used by the API class to throttle HTTP requests.

### Properties Inherited From [[Deque]]
| Name  | Type   | Mutable | Description                       |
| ----- | ------ |:-------:| --------------------------------- |
| count | number |         | How many objects are in the deque |

### Methods Inherited From [[Deque]]
| Prototype      | Description                                                             |
| -------------- | ----------------------------------------------------------------------- |
| iter()         | Returns an iterator for the objects in the deque, from left to right.   |
| peekLeft()     | Returns the object at the left side of the deque, but does not pop it.  |
| peekRight()    | Returns the object at the right side of the deque, but does not pop it. |
| popLeft()      | Pop an object from the left side of the deque and return it.            |
| popRight()     | Pop and object from the right side of the deque and return it.          |
| pushLeft(obj)  | Push an object to the left side of the deque.                           |
| pushRight(obj) | Push an object to the right side of the deque.                          |

### Class Methods
| Prototype        | Description                                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| start([isRetry]) | Signals that a request has initiated. If the limiter is in-use, it will enqueue the request's thread.                |
| stop(delay)      | Signals that a request has finished and that the limiter should wait x milliseconds before resuming the next thread. |

