It has been a long wait but finally 1.0 is here, and with it, lots of amazing and exciting changes! Read below!

I highly recommend you to read the [ChangeLog](https://github.com/SinisterRectus/Discordia/blob/master/CHANGELOG.md), there you will find all the changes.

**Important changes**

* To initialize the client, you have to use ``local client = discordia.Client() `` instead of `` discordia.Client:new() ``.
* Server object has been changed to Guild, anything using "Server" must be accessed now with "Guild" instead.
* There's a custom Cache to store Discord objects.


Event Handlers changed a bit:

* typingStart has got now a 3rd param, timestamp.
```lua
-- 1.0 code --
client:on("typingStart", function(user, channel, timestamp)
	print(user, channel, timestamp)
end)

-- pre-1.0 code --
client:on("typingStart", function(user, channel)
	print(user, channel)
end)
```


* Here we can see how Guild and Server changed.
```lua
-- 1.0 code --
client:on("guildCreate", function(guild)
	print(guild)
end)

-- pre-1.0 code --
client:on("serverCreate", function(server)
	print(server)
end)


-- 1.0 code --
client:on("guildDelete", function(guild)
	print(guild)
end)

-- pre-1.0 code --
client:on("serverDelete", function(server)
	print(server)
end)
```
* member -> user
```lua
-- 1.0 code --
client:on("userBan", function(user, guild)
	print(user, guild)
end)

-- pre-1.0 code --
client:on("memberBan", function(member, guild)
	print(member, guild)
end)
```


* Some functions have also changed, for example kick.
```lua
-- 1.0 code --
user:kick(message.guild) / guild:kickUser(self)

-- pre-1.0 code --
server:kick(user) / User:kick(server) -- both were accepted
```
_Same happens for ban and unban._

Some other changes:

* Now you can access some functions with some alias like:
   - user.mentionString instead of user:getMentionString()

* For getting roles, members, etc. you use this format:
```lua
-- 1.0 code --
for role in member.roles do
  --code here
end
```
versus:
```lua
-- pre-1.0 code --
for index, role in pairs(member.roles) do
  --code here
end
```
However, there's more getter functions, such as:
``member:getRoles()``