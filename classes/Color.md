### Color(value)
- value: number

Wrapper for 24-bit colors packed as a decimal value. See the static constructors
for more information.

## Static Methods

### `Color` fromHex(hex)
- hex: string

Constructs a new Color object from a hexadecimal string. The string may or may
not be prefixed by `#`; all other characters are interpreted as a hex string.

### `Color` fromRGB(r, g, b)
- r: number
- g: number
- b: number

Constructs a new Color object from RGB color values. Values are allowed to
overflow, though one component will not overflow to the next component.

### `Color` fromHSV(h, s, v)
- h: number
- s: number
- v: number

Constructs a new Color object from HSV color values. Hue is allowed to overflow
while saturation and value are clamped to [0, 1].

### `Color` fromHSL(h,, s, l)
- h: number
- s: number
- l: number

Constructs a new Color object from HSV color values. Hue is allowed to overflow
while saturation and lightness are clamped to [0, 1].

## Methods

### `string` toHex
Returns the hexadecimal string that represents the color value.

### `number`, `number`, `number` toRGB
Returns the red, green, and blue values that are packed into the color value.

### `number`, `number`, `number` toHSV
Returns the hue, saturation, and value that represents the color value.

### `number`, `number`, `number` toHSL
Returns the hue, saturation, and lightness that represents the color value.

### `r` setRed(r)
- r: number

Sets the color's red-level.

### `g` setGreen(g)
- g: number

Sets the color's green-level.

### `b` setBlue(b)
- b: number

Sets the color's blue level.

### `Color` copy()
Returns a new copy of the original color object.

## Properties

### `number` value
The raw decimal value that represents the color value.

### `number` r
The value that represents the color's red-level.

### `number` g
The value that represents the color's green-level.

### `number` b
The value that represents the color's blue-level.
