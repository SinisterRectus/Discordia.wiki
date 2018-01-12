### C
- voice events are emitted on a single client handle
- simple set-and-forget setup similar to main client events
- requires filtering by connection properties (if connection.channel.id == '1234' then)
- can be implemented with B or D

```lua
client.voice:on('connect', function(connection)
	connection:play(source)
end)

client.voice:on('disconnect', function(connection)
	print('disconnected')
end)

channel:join()
```

### D
- uninitialized connection object is created by voice client
- each connection is an emitter with its own events
- users have a chance to initialize all listeners before connecting
- can be implemented with C but not with B

```lua
local connection = client.voice:createConnection()

connection:on('ready', function()
	connection:play(source)
end)

connection:on('disconnect', function()
	print('disconnected')
end)

channel:join(connection) --[[or]] connection:run(channel) -- channel object or id
```
