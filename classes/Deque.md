### Deque()

An implementation of a double-ended queue.

## Methods

### `number` getCount()
Returns the total number of values stored.

### `*` pushLeft(obj)
- obj: *
Adds a value of any type to the left side of the deque.

### `*` pushRight(obj)
- obj: *
Adds a value of any type to the right side of the deque.

### `*` popLeft()
Removes and returns a value from the left side of the deque.

### `*` popRight()
Removes and returns a value from the right side of the deque.

### `*` peekLeft()
Returns the value at the left side of the deque without removing it.

### `*` peekRight()
Returns the value at the right side of the deque without removing it.

### `function` iter()
Iterates over the deque from left to right.
