#### Wrapper for a color's decimal value. Constructor accepts a decimal number, hex number, hex string, or RGB values.

### Class Properties
| Name  | Type   | Mutable | Description                                |
| ----- | ------ |:-------:| ------------------------------------------ |
| b     | number |    X    | Blue level (0-255)                         |
| g     | number |    X    | Green level (0-255)                        |
| r     | number |    X    | Red level (0-255)                          |
| value | number |         | Decimal value representing the total color |

### Class Methods
| Prototype | Interface | Description                                                  |
| ------- | ----- | ------------------------------------------------------------ |
| copy()  | Local | Returns a new Color instance that is a copy of the original. |
| toHex() | Local | Returns a hex string for the color's value.                  |

