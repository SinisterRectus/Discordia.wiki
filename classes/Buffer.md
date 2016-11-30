#### Modified version of Luvit's low-level buffer class.

### Class Properties
| Name   | Type   | Mutable | Description                         |
| ------ | ------ |:-------:| ----------------------------------- |
| length | number |         | Pre-determined length of the buffer |

### Class Methods
| Prototype             | Description                                                    |
| --------------------- | -------------------------------------------------------------- |
| readUInt16BE(offset)  | Reads an unsigned 16-bit big-endian integer from the buffer    |
| readUInt16LE(offset)  | Reads an unsigned 16-bit little-endian integer from the buffer |
| readUInt32BE(offset)  | Reads an unsigned 32-bit big-endian integer from the buffer    |
| readUInt32LE(offset)  | Reads an unsigned 32-bit little-endian integer from the buffer |
| readUInt8(offset)     | Reads an unsigned 8-bit integer from the buffer                |
| toHex([i, j])         | Returns a slice of the buffer as a hex string                  |
| toString([i, j])      | Returns a slice of the buffer as a raw string                  |
| writeUInt16BE(offset) | Writes an unsigned 16-bit big-endian integer to the buffer     |
| writeUInt16LE(offset) | Writes an unsigned 16-bit little-endian integer to the buffer  |
| writeUInt32BE(offset) | Writes an unsigned 32-bit big-endian integer to the buffer     |
| writeUInt32LE(offset) | Writes an unsigned 32-bit little-endian integer to the buffer  |
| writeUInt8(offset)    | Writes an unsigned 8-bit integer to the buffer                 |

