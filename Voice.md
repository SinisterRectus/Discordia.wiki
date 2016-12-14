### Note: Discordia's voice support is a work-in-progress and is only available via GitHub. This guide does not describe the current release of Discordia.

Discordia clients all have voice manager handles at `Client.voice` (or `Client:getVoice()`). It is through this that you will manage voice objects. Check the [[VoiceManager]] page for more information.

Discord voice uses Opus-encoded, Sodium-encrypted audio data. If you plan to use voice in your Discordia application, you will need to include **libopus** and **libsodium** dynamic libraries. Additionally, you will probably want **FFmpeg** if you plan to stream a variety of audio formats.

- [Opus](https://opus-codec.org/) is an open source audio codec by Xiph.Org. It is useful for a wide range of bitrates (6 to 510 kb/s) and sample rates (8 to 48 kHz).
- [Sodium](https://download.libsodium.org/doc/) is a library used for encryption and other security applications.
- [FFmpeg](https://www.ffmpeg.org/) is a software suite that contains a variety of tools for multimedia format conversions and streaming.

## Acquiring Audio Libraries

### libopus and libsodium

**Windows** users will need `.dll` (dynamic-link library) binaries. For convenience, Windows binaries are provided [here](https://github.com/SinisterRectus/Discordia/tree/master/bin) in the Discordia GitHub repository. Alternatively, you can try to find pre-built binaries for Opus [here](https://opus-codec.org/downloads/) or Sodium [here](https://download.libsodium.org/libsodium/releases/), or you can build your own from source.


**Linux** users will need `.so` (shared object) binaries. If you are capable, you can build your own from source, or use a package manager to install the dev versions. For example, Ubuntu has both [libopus-dev](http://packages.ubuntu.com/libopus-dev) and [libsodium-dev](http://packages.ubuntu.com/libsodium-dev).

Be sure to match your system architecture. If you are not sure of which to use, check `jit.arch` in Luvit. This will generally be `x86` or `x64`.

### FFmpeg

Discordia uses an FFmpeg executable to stream audio files. To obtain FFmpeg, download a static build for your operating system and architecture [here](https://www.ffmpeg.org/download.html). The **Windows** version will be `ffmpeg.exe`, while the **Linux** version will be simply `ffmpeg`.

## Loading Audio Libraries

Before you run your application, you will need to load the libopus and libsodium libraries that you obtained above. For example:

```lua
local client = discordia.Client()
client.voice:loadOpus('libopus-x64')
client.voice:loadSodium('libsodium-x64')
```

The libraries are loaded according to LuaJIT's [`ffi.load`](http://luajit.org/ext_ffi_api.html) function. If the audio library files are in the same directory as the Lua file that you ran with luvit, then you can simply use the file names, with or without file extensions. If the files are not in the same directory, you will likely need to use the full path to the file.

The FFmpeg executable does not need to be "loaded", but it must be in either the same directory as the file that you ran with luvit, or it must be in a valid PATH directory.

## Connecting to Voice Channels

After you run your bot, you can attempt to connect to voice channels. This is done by calling `join` on a [[GuildVoiceChannel]] object:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
end)
```
If a voice channel connection is successfully made, a [[VoiceConnection]] object is returned. If the account does not have permission to join, or if there is another issue, the request will timeout and no object will be returned. You should, therefore, check that the connection is not `nil` before using it.

Note that a bot can connect to one voice channel per guild. If a bot is connected to a channel and joins a different channel in the *same guild*, the bot will move to the other channel and reuse the previous connection. If the second channel is in a *different guild*, an independent connection is created.

Disconnections are handled in manner similar to that of connections, by calling the `leave` method on the channel object.

## Streaming Audio
If it is valid, then you can begin to stream audio over the connection. There are currently four ways to stream audio:

### Audio Files

If you have FFmpeg set up, you can stream any audio or video file that FFmpeg supports. For example:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	connection:playFile('music.mp3')
end)
```
File loading behavior is the same as above, where the filename can be used if it is in the current working directory; otherwise, the full path must be used. If you'd only like to play the file for a certain time, you can include a duration in milliseconds:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	connection:playFile('music.mp3', 3000)
end)
```
**Note:** Audio streaming method are locally blocking, and follow the same behavior that any other locally blocking Discordia function has. If you'd like to do other things while the audio is streaming, you can wrap the method call in a new coroutine:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	coroutine.wrap(function()
		connection:playFile('music.mp3')
		print('done streaming!')
	end)()
	channel.guild.defaultChannel:sendMessage('Audio is streaming!')
end)
```
### Raw Bytes
Using the `playBytes` method, you can stream raw bytes. The `bytes` argument must be a Lua string. When streaming, the string is treated as a zero-indexed, little-endian, byte array interpreted as 48 kHz, interleaved 2-channel, 16-bit PCM. Thus, if you have a file that is already in this format, you can do the following:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	local file = io.open('music.wav', 'rb')
	file:seek('set', 44) -- skip the header
	connection:playBytes(file:read('*all'))
end)
```
### Raw PCM
Using the `playPCM` method, you can stream raw PCM data. The `pcm` argument must be a Lua table of numbers. When streaming, the table is treated as a one-indexed array of 48 kHz, interleaved 2-channel, 16-bit PCM.

For example, white noise could be streamed:
```lua
client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	local pcm = {}
	for i = 1, 1000000, 2 do
		local s = math.random(-32768, 32767)
		pcm[i] = s -- left channel
		pcm[i + 1] = s -- right channel
	end
	connection:playBytes(pcm)
end)
```
### Raw Waveform
Using the `playWaveform` method, you can play dynamically generated PCM data. For example, a sine wave could be streamed:
```lua
local rate = 48000
local maxint16 = 32767

local function sine(freq, amp)
	local h = freq * 2 * math.pi / rate
	local a = amp * maxint16
	local t = 0
	return function()
		local s = math.sin(t) * a
		t = t + h
		return s, s -- left, right
	end
end

client:on('ready', function()
	local channel = client:getVoiceChannel('123456')
	local connection = channel:join()
	local generator = sine(440, 1) -- freq in Hz, amplitude 0 to 1
	connection:playWaveform(generator, 3000) -- duration in ms
end)
```
Note that a generator in this context is any function that, when called, returns left and right channel PCM data.

### Managing Streams

Streams can be arbitrarily paused, resumed, and stopped. A convenient way to access an existing connection is via the `connection` property of a [[Guild]] or [[GuildVoiceChannel]] object.
```lua
client:on('messageCreate', function(message)
	if message.content == '!pause' then
		message.guild.connection:pauseStream()
	end
end)
```
See the [[VoiceManager]] and [[VoiceConnection]] pages for more information.

### Adjusting Bitrates

The default bitrate of all Discordia audio streams is 64000 bits per second. To change the default, set the `bitrate` [[client option|Client options]].

After a voice connection is made, you can get or set the bitrate of that specific connection using the `getBitrate` and `setBitrate` VoiceConnection methods:

```lua
connection:setBitrate(96000)
print(connection:getBitrate())
```

Note that the bitrate of any connection always clamped between 8000 and 128000 bits per second. Also note that the connection bitrate does not automatically adjust to the voice channel's bitrate setting; you will need to manually manage this if you want it to match.
