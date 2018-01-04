### A
- channel:join sends join request and returns a connection obj without waiting
- each connection is an emitter with its own events
- ready event it emitted after full initialization of voice connection
- events can be missed if listeners are not registered in time

```lua
local connection = channel:join()

connection:on('ready', function()
	connection:play(source)
end)
```

### B
- callback is called after full initialization of voice connection
- channel:join sends join request and returns without waiting
- events can be missed if listeners are not registered in time

```lua
channel:join(function(readyConnection)
	readyConnection:play(source)
	readyConnection:on('disconnect', function()
		print('disconnected')
	end)
end)
```

### A + B
- partially initialized connection obj is returned without waiting
- same object is passed to callback when fully initialized
- difficult to decide how "ready" event should be handled

```lua
local connection = channel:join(function(readyConnection)
	readyConnection:play(source)
end)

connection:on('disconnect', function()
	print('disconnected')
end)
```

### C
- voice events are emitted on a single client handle
- simple set-and-forget setup similar to main client events
- requires filtering by connection properties (if connection.channel.id == '1234' then)
- channel:join sends join request and returns without waiting
- partially redundant with existing client voice events
- can be implemented with connection-as-an-emitter styles

```lua
client.voice:on('connect', function(connection)
	connection:play(source)
end)

channel:join()
```

### D
- connection object is provided, but not fully initialized
- each connection is an emitter with its own events
- users have a chance to initialize all listeners before connecting
- connection is provided to (instead of by) channel:join

```lua
local connection = client:createVoiceConnection()

connection:on('ready', function()
	connection:play(source)
end)

channel:join(connection)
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
