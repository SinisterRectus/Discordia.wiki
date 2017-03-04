#### Modified version of Luvit's low-level buffer class.

### Class Methods
| Prototype                                           | Interface | Description                                                    |
| --------------------------------------------------- | ----- | -------------------------------------------------------------- |
| copy(target[, targetStart, sourceStart, sourceEnd]) | Local | Copies a slice of the buffer into another buffer               |
| readInt16BE(offset)                                 | Local | Reads a signed 16-bit big-endian integer from the buffer       |
| readInt16LE(offset)                                 | Local | Reads a signed 16-bit little-endian integer from the buffer    |
| readInt32BE(offset)                                 | Local | Reads a signed 32-bit big-endian integer from the buffer       |
| readInt32LE(offset)                                 | Local | Reads a signed 32-bit little-endian integer from the buffer    |
| readInt8(offset)                                    | Local | Reads a signed 8-bit integer from the buffer                   |
| readString([offset, len])                           | Local | Reads a Lua string from the buffer                             |
| readUInt16BE(offset)                                | Local | Reads an unsigned 16-bit big-endian integer from the buffer    |
| readUInt16LE(offset)                                | Local | Reads an unsigned 16-bit little-endian integer from the buffer |
| readUInt32BE(offset)                                | Local | Reads an unsigned 32-bit big-endian integer from the buffer    |
| readUInt32LE(offset)                                | Local | Reads an unsigned 32-bit little-endian integer from the buffer |
| readUInt8(offset)                                   | Local | Reads an unsigned 8-bit integer from the buffer                |
| toHex([i, j])                                       | Local | Returns a slice of the buffer as a hex string                  |
| toString([i, j])                                    | Local | Returns a slice of the buffer as a raw string                  |
| writeInt16BE(offset)                                | Local | Writes a signed 16-bit big-endian integer to the buffer        |
| writeInt16LE(offset)                                | Local | Writes a signed 16-bit little-endian integer to the buffer     |
| writeInt32BE(offset)                                | Local | Writes a signed 32-bit big-endian integer to the buffer        |
| writeInt32LE(offset)                                | Local | Writes a signed 32-bit little-endian integer to the buffer     |
| writeInt8(offset)                                   | Local | Writes an unsigned 8-bit integer to the buffer                 |
| writeString(offset, string[, len])                  | Local | Writes a Lua string to the buffer                              |
| writeUInt16BE(offset)                               | Local | Writes an unsigned 16-bit big-endian integer to the buffer     |
| writeUInt16LE(offset)                               | Local | Writes an unsigned 16-bit little-endian integer to the buffer  |
| writeUInt32BE(offset)                               | Local | Writes an unsigned 32-bit big-endian integer to the buffer     |
| writeUInt32LE(offset)                               | Local | Writes an unsigned 32-bit little-endian integer to the buffer  |
| writeUInt8(offset)                                  | Local | Writes an unsigned 8-bit integer to the buffer                 |

