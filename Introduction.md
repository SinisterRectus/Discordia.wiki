This is an overview of Discordia that should help you become familiar with how to use the library.

## Class Properties and Methods

Public properties and methods are formatted in `camelCase`. Properties can be accessed directly or via an accessor method. For example, here are two equivalent ways to access a guild's default channel:
```lua
local channel = guild.defaultChannel
local channel = guild:getDefaultChannel()
```
Similarly, mutable public properties can be mutated directly or via a mutator method:
```lua
guild.name = "foo"
guild:setName("foo")
```

Many other methods exist. For example:
```lua
local message = channel:sendMessage('Hello!')
if message then -- can check to make sure the message was sent
	print(message.content) -- 'Hello!'
end
```

Remember that Lua methods are invoked using the `:` character, which is syntactical sugar for passing a self reference:
```lua
-- this:
tbl:method(arg)
-- is equivalent to this:
tbl.method(tbl, arg)
```

And in a class-like context:
```lua
-- this:
object:method(arg)
-- is equivalent to this:
Class.method(object, arg)
```

Lists of properties and methods can be found in the [class](Home/#Classes) documentation. In addition to the documented methods, a `get` methods exists for every property, a `set` method exists for every mutable property, and `get` and `find` methods exist for the documented cached objects.

## Events

Discordia uses an event emitter class to broadcast various named events. Listener callbacks can be registered to these events, and the callback(s) will be called every time the event is emitted. For example:
```lua
client:on("messageCreate", function(message)
	print(message.author.username, message.content)
end)
```
In this example, the event name is `messageCreate`, and is fired every time a Discord message is created. The defined listener will print the message author's name and the message content for every message that is created.

For a list of events and more detail on each one, see the [[events]] page.

## Caches and Iterators

Discordia uses [[Cache]] and [[Container]] objects to store and access Discord data. Some are direct properties, some are iterable properties, and some are methods that return an object or an iterator.

```lua
print(guild.channelCount) -- direct property

for role in guild.roles do -- iterator property
	print(role.color)
end

local member = guild:getMember('12345678') -- direct accessor
print(member.name)

for channel in client:getGuildChannels('name', 'general') do -- iterator method
	print(channel.id)
end
```

For more information about this, see [[object caching]].

## REST API Calls

Most Discordia methods that are not cache accessors make REST API requests via HTTPS. As such, any of these methods can fail to produce desired results depending upon network conditions and client permissions. REST method calls that are expected to return an object will return the object if the call is successful, or will return `nil` if it was not. REST method calls that are not expected to return any object will return a success boolean, indicating whether the call was successful. Additionally, if an HTTP request fails, a `warning` event will be emitted.

Safe code would look like this:
```lua
local function recycleTrashbin(guild)
	if guild then -- we should have a valid guild object here
		local channel = guild:getTextChannel('name', 'trashbin')
		-- while this is not a REST call, it's still a good idea to check the object
		-- under rare circumstances (or due to bad code), the cached object will not be found
		if channel then
			if channel:delete() then -- this is a REST call and returns true if it was successful
				if guild:createTextChannel('trashbin') then -- check to make sure the new channel was created
					local owner = guild:getOwner() -- or guild.owner
					if owner then -- if owner is nil, then you probably have bigger problems
						return owner:sendMessage('Trashbin was recycled!') -- a final REST call
					end
				end
			end
		end
	end
end
```
In a more compact format:
```lua
local function recycleTrashbin(guild)
	if not guild then return end
	local channel = guild:getTextChannel('name', 'trashbin')
	if not channel then return end
 	if not channel:delete() then return end
	if not guild:createTextChannel('trashbin') then return end
	local owner = guild:getOwner()
	if not owner then return end
	return owner:sendMessage('Trashbin was recycled!')
end
```
Of course, all of this can be done without the safety nets:
```lua
local function recycleTrashbin(guild)
	guild:getTextChannel('name', 'trashbin'):delete()
	guild:createTextChannel('trashbin')
	return guild.owner:sendMessage('Trashbin was recycled!')
end
```
But this is risky. If the first channel is not found, your bot will attempt to access a nil value when trying to delete it. For the other two calls, your bot may not have permission to create channels or send a message. How you want to write your code is your own choice.

## Coroutines

Discordia uses coroutines for asynchronous behavior. Essentially, a blocking function will only block other functions that are called from within the same coroutine. For example:

The following code will send 3 messages and then create a channel:
```lua
coroutine.wrap(function()
	for i = 1, 3 do
		channel:sendMessage('Hello!')
	end
	channel.guild:createTextChannel('new-channel')
end)()
```
The following code will send 3 messages and create a channel simultaneously, with no guaranteed order:
```lua
coroutine.wrap(function()
	for i = 1, 3 do
		channel:sendMessage('Hello!')
	end
end)()

coroutine.wrap(function()
	channel.guild:createTextChannel('new-channel')
end)()
```
The HTTP requests made in these examples will not block the main Discordia event handler because that is running within its own coroutine. If any of these requests take a particularly long amount of time, the event handler will still run in the background.

It is worth noting that **each event callback is already wrapped with a coroutine**. Generally, users will not need to construct their own coroutines unless they want more asynchronicity or if they are calling certain API methods from outside of an event callback. If you receive an "attempt to yield across C-call boundary" error, then it is probably because you are trying to call an API method from outside of a coroutine.

For more information on coroutines, consult Lua documentation.
