### A (modified with concept from D)
- channel:join sends join request and returns a connection obj without waiting
- channel is joined, but connection is not fully initialized until the user calls run
- connection is an emitter with its own events
- compare to D, where the connection is initialized with a client instead of a channel
- original version of A resumed the connection without user input

```lua
local connection = channel:join()

connection:on('ready', function()
	connection:play(source)
end)

connection:run() -- name may vary: run, resume, start
```

### D
- uninitialized connection object is provided by client
- each connection is an emitter with its own events
- users have a chance to initialize all listeners before connecting
- connection is provided to (instead of by) channel:join

```lua
local connection = client:createVoiceConnection()

connection:on('ready', function()
	connection:play(source)
end)

channel:join([connection]) --[[or]] connection:run(channel) -- name may vary: run, resume, start
```

### C
- voice events are emitted on a single client handle
- simple set-and-forget setup similar to main client events
- requires filtering by connection properties (if connection.channel.id == '1234' then)
- can be implemented with other styles

```lua
client.voice:on('connect', function(connection)
	connection:play(source)
end)

channel:join()
```

### C.5
- identical to C except client events are used instead of a client.voice handle
- Note: "voiceConnect" event already exists, but is emitted for any member

```lua
client:on('voiceConnectSelf', function(connection)
	connection:play(source)
end)

channel:join()
```

### E
- fully initialized connection is returned by channel:join after waiting
- if the connection never initializes, the function may never return
- if a timeout is added, the connection may or may not still initialize after returning
- simple for the user when the connection succeeds, can cause issues when it doesn't
- difficult to implement

```lua
local connection = channel:join()

connection:play(source)
```
