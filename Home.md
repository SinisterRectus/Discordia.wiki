**Discordia** is a Discord API library written in Lua for the Luvit runtime. Here, you can find tutorials and API references for the library. You can find more general information about Discordia in the repository's [readme](https://github.com/SinisterRectus/Discordia/blob/master/README.md) and more general information about Luvit at https://luvit.io/.

If you need help with something, don't hesitate to ask in our [Discord channel](https://discord.gg/0SBTUU1wZTWVpm07), but please read the documentation first!

## Tutorials
- [[Setting up a Discord application]]
- [[Installing Discordia]]
- [[Lua Programming]]
- Writing your first bot
- Accessing cached Discord objects
- Permissions
- Using timers to delay your code

## Documentation

### General

Discordia is *object-oriented*, *event-driven*, and *asynchronous*.

#### Object-Oriented

Discordia uses a custom class system where instances inherit from classes via metatables in the typical Lua fashion. Multiple inheritance and documentation are also supported.

##### Properties

Public properties (or attributes) are formatted in `camelCase` and can be accessed directly or via an accessor method. For example, here are two equivalent ways to accessing a guild's default channel:
```lua
local channel = guild.defaultChannel
local channel = guild:getDefaultChannel()
```
Similarly, mutable public properties can be mutated directly or via a mutator method:
```lua
guild.name = "foo"
guild:setName("foo")
```
Internally used properties are prefixed with an underscore (ex: `_channel`). Users should not modify these values, and ideally, should never need to access them. They are also formatted with `snake_case` for compatibility with Discord naming.

##### Methods

Public methods (or member functions) are formatted in `camelCase`. Internally used methods are the same, but are prefixed with an underscore. Users should not use these methods.

As mentioned above, there are `get` and `set` methods that are directly associated with each individual property. There are also many additional methods. Consult the [class documentation](#classes) below for more details.

Remember that Lua methods are often invoked using the `:` character, which is syntactical sugar for passing a self reference:
```lua
-- this:
object:method(arg)
-- is equivalent to this:
object.method(object, arg)
-- or, if inheritance is configured, this:
Class.method(object, arg)
```

#### Event-Driven

Discordia uses an event emitter to emit events. Listener callbacks can be registered to these events, and the callback(s) will be called every time the event is emitted. For example:
```lua
client:on("messageCreate", function(message)
	print(message.author.username, message.content)
end)
```
In this example, the event name is `messageCreate`, and is fired every time a Discord message is created. The defined listener will print the message author's name and the message content for every message that is created.

For a list of events and more detail on each one, please see the [[Events]] page.

#### Asynchronous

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
The following code will send 3 messages and create a channel at the same time in no specific order:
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
It is worth noting that **each event callback is already wrapped with a coroutine**. Generally, users will not need to construct their own coroutines unless they want more asynchronicity or if they are calling API methods from outside of an event callback.

If you get an error "attempt to yield across C-call boundry", then it is probably because you are trying to call an API method from outside of a coroutine. Also, a word of advice: never resume a coroutine that you didn't yield yourself!

For more information on coroutines, consult Lua documentation.


### Classes

The following is a list of Discordia classes and their properties and methods. This information can also be viewed by calling the `help` method on any Discordia object or class. Since these files are auto-generated, editing them here will not propagate fixes to their source unless I notice the change. Please raise an issue if critical mistakes found.

- [[API]]
- [[Cache]]
- [[Channel]]
- [[Client]]
- [[Color]]
- [[Container]]
- [[Deque]]
- [[Emitter]]
- [[Guild]]
- [[GuildChannel]]
- [[GuildTextChannel]]
- [[GuildVoiceChannel]]
- [[Invite]]
- [[Member]]
- [[Message]]
- [[OrderedCache]]
- [[PermissionOverwrite]]
- [[Permissions]]
- [[PrivateChannel]]
- [[RateLimiter]]
- [[Role]]
- [[Snowflake]]
- [[Socket]]
- [[Stopwatch]]
- [[TextChannel]]
- [[User]]
- [[VoiceState]]
