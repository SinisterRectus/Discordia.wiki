*extends [[GuildChannel]]*

Represents a voice channel in a Discord guild, where guild members can connect
and communicate via voice chat.

## Methods

### `boolean` setBitrate(bitrate)
- bitrate: number

Sets the channel's audio bitrate in bits per second (bps). This must be between
8000 and 96000 (or 128000 for partnered servers). If `nil` is passed, the
default is set, which is 64000.

### `boolean` setUserLimit(userLimit)
- userLimit: number

Sets the channel's user limit. This must be between 0 and 99 (where 0 is
unlimited). If `nil` is passed, the default is set, which is 0.

## Properties

### `number` bitrate

The channel's bitrate in bits per second (bps). This should be between 8000 and
96000 (or 128000 for partnered servers).

### `number` userLimit

The channel's user limit. This should between 0 and 99 (where 0 is unlimited).
