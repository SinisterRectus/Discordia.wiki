As of version 1.0, **Discordia** relies heavily on custom [[Container]] and [[Cache]] classes to store, retrieve, update, and delete Discord data.

## Container Hierarchy

When a WebSocket `OP 0` payload is received, its JSON string is parsed into a Lua table. The payload's data table (`payload.d`) is then passed to an event handler where it is processed accordingly: new objects are cached, existing objects are updated or deleted, and a corresponding client event is often emitted to signal that an event has been handled.

Relevant objects will be passed to event callbacks, but sometimes the object you want is not immediately available. Like other Discord libraries, Discordia provides convenient ways to access objects in a hierarchical fashion: Every object has a parent object (ex: `message.channel`), and every parent object has a cache of child objects (ex: `channel.messages`).

The following is a list of tangible Discord containers, their parents, and their primary keys as defined by Discordia:

| Container               | Parent            | Primary Key |
|-------------------------|-------------------|-------------|
| [[GuildTextChannel]]    | [[Guild]]         | id          |
| [[GuildVoiceChannel]]   | [[Guild]]         | id          |
| [[PrivateChannel]]      | [[Client]]        | id          |
| [[Guild]]               | [[Client]]        | id          |
| [[Invite]]*             | [[Client]]        | code        |
| [[Member]]              | [[Guild]]         | id          |
| [[Message]]             | [[TextChannel]]*  | id          |
| [[PermissionOverwrite]] | [[GuildChannel]]* | id          |
| [[Role]]                | [[Guild]]         | id          |
| [[User]]                | [[Client]]        | id          |
| [[VoiceState]]*         | [[Guild]]         | sessionId   |

* Invites are not cached
* TextChannel is an abstract class that can be either a PrivateChannel or GuildTextChannel
* GuildChannel is an abstract class that can be either a GuildTextChannel or GuildVoiceChannel
* The primary key is a property that is guaranteed to be unique for objects of the same type, and a key that can be used to lookup the object with O(1) time.
* VoiceStates are not publicly accessible

Notice that the parent of some objects is a client. Every Discord container object has a client property as a shortcut. For example, `role.client` or can be used instead of `role.guild.parent`. There may also be other shortcuts. For example, `message.guild` is the same as `message.channel.guild`, but be careful, as the shortcut may not always be valid. For example, `message.guild` and `message.member` do not exist if the message is in a PrivateChannel.

To summarize, the container hierarchy looks like this:

- Client
	- Invite
	- Guild
		- GuildTextChannel
			- Message
			- PermissionOverwrite
		- GuildVoiceChannel
			- PermissionOverwrite
		- Member
		- Role
		- VoiceState
	- PrivateChannel
		- Message
	- User

## Accessing Cached Containers

Going up the container hierarchy is as easy as accessing an object property (`role.client`). Going down is a little more involved. What if you have a client object and you want to access a specific role object? As mentioned above, Discordia employs data caching and ways to access the data. There are several ways that you can access a role from a client. They involve searching by a key/value pair or by a predicate.

### Key / Value Pairs

#### Direct Access

Let's say you have a role ID of `12345678`. In this case, the *key* is `id` and the *value* is `12345678`. You can access a role with:
```lua
local role = client:getRole('id', '12345678')
```
Notice that `id` is the primary key of a role. Because of this, you can omit it from the function call:
```lua
local role = client:getRole('12345678')
```
If the key is omitted, the function will assume that you are searching by primary key.

Notice that the parent object of a role is a guild. This means that, internally, when you search a client for a role, Discordia has to search through all of its guilds until it finds the role. This is not the most efficient method, but it works. If you do happen to have the guild ID, then you can make this search more efficient:

```lua
local guild = client:getGuild('87654321')
local role = guild:getRole('12345678')
```
At the expense of one extra line of code, you may greatly improve your code's performance. Because, in this case, each lookup is O(1). It is always better to search for an object directly via its parent when possible, especially when you already have the parent object handy!

You can also search objects by other keys:

```lua
local role = guild:getRole('name', 'Moderator')
```
or
```lua
local role = guild:getRole('color', discordia.Color(255, 0, 0))
```
Be careful, though, as these results are not guaranteed to be unique; there may be two roles named 'Moderator' or three roles with 100% red coloring! It is always better to use the object's primary key to guarantee uniqueness.

#### Iterators

What if you do want to get more than one result? This is where iterators come into play.

A standard Lua table iterator would look like:
```lua
for id, role in pairs(guild.roles) do
	print(id, role.name)
end
```
Discordia iterators are a little different:
```lua
for role in guild.roles do
	print(role.id, role.name)
end
```
This will iterate through all of the guild's roles and print their ID and name.

If you want to iterate through all red-colored roles, you can use:
```lua
local red = discordia.Color(255, 0, 0)
for role in guild:getRoles('color', red) do
	print(role.id, role.name, role.color)
end
```
Note that `guild:getRoles()` is equivalent to `guild.roles`.

### Predicates

Key/value pairs are great for quick access, but what if need to do some more advanced searching? Let's say you want to search for members that have more than 1 role. You can use the cache "find" methods with a *predicate*, which is a function that processes arguments and returns true or false depending on whether the arguments pass a test.

For example:
```lua
local predicate = function(member)
	return member.roleCount > 1
end
```
This predicate will take a member and check how many roles it has. If it has more than 1 role, it will return true, which will cause the member to return back to your find method.
```lua
local member = guild:findMember(predicate)
print(member.id, member.roleCount)
```
or if you wanted all of the members:
```lua
for member in guild:findMembers(predicate) do
	print(member.id, member.roleCount)
end
```

#### Available Methods

For a list of objects that can be accessed with these cache "get" and "find" methods, consult the individual class references found on the [[home]] page.

## Object Existence

Discordia does its best to guarantee that an object is cached, but there may be situations when one is not cached.

### Guild Unavailibility

When there is a Discord server outage, some guilds (and their child objects) may become unavailable. When this happens, Discordia guild objects may not be cached at all, may be mostly empty, or may be an old copy. In the latter two cases, `guild.unavailible` would be `true`.

### Offline Member

If you do not enable the `fetchMembers` option on client initialization, offline guild members and their corresponding user objects may not be cached. Discordia compensates for this by caching user and member data as it is received. You can check the ratio of cached to uncached members by comparing `guild.memberCount` and `guild.totalMemberCount`.

For developers, Discordia has `Client:getUserById` and `Guild:getMemberById`, which will use an HTTP fallback if the cached object is not found. These are also used internally in cases where objects may not carry user or member data in their payloads: `User:getMembership`, `message.member`, or `permissionOverwrite.object`.

### Private Channels

PrivateChannels may not be cached, but they can still be accessed or created. If you need to send a DM to someone and you aren't sure that the channel exists, use `User:sendMessage` instead. This function has a fallback that will open or create the channel if it doesn't exist. If you do have the channel object, sending the message to the channel is more performant.

### Messages

Caching every message is possible, but not recommended. By default, Discordia will only cache the most recent 100 messages per channel. You can change this `messageLimit` on client initialization. If you need to guaranteed access to a message, use `TextChannel:getMessageById`. This has a fallback that requests the message via HTTP if it is not cached (bot accounts only). You can also use `TextChannel:loadMessages` to download 1 to 100 of the most recent messages into the channel cache, or one of the various `TextChannel:getMessageHistory` iterators.

### Permission Overwrites

PermissionOverwrites are only cached if they were edited. Caching an empty overwrite for every guild role and member would be ridiculous. If you want to get a PermissionOverwrite for a specific role or member, use `GuildChannel:getPermissionOverwriteFor`. This has a fallback that will create a new object if one does not exist.

### Invites

Invites are never cached, and are often fleeting. You can access invites with:
```lua
for invite in guild.invites do
	print(invite)
end
```
or
```lua
local invite = client:getInviteByCode(code)
```
Just remember that these query Discord via HTTP and that the invites may eventually expire.

----

Thank you for reading my long guide on Discordia caching. I hope it was helpful!
