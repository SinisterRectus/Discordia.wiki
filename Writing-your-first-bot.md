This tutorial will help you to start up writing your own bot

---------------

### Requirements:
• A Lua writer (Dont use notepad or things like that)
• A Bot set up in a server with sufficient role perms (See [[Getting started]])

### Needs in your script:
`Getting the Discordia Library`

Starting off your script, you must make sure that the Discordia library has been called, your script wont function without it.
At the VERY start of your script, add `local discordia = require('discordia')`, this will let your script run anything required in the discordia library.

`Calling your client`

You also need a client (your bot) in your script aswell.
After calling the discordia library, add `local client = discordia.Client:new()` which will make your client `client`.
**NOTE: YOU MUST HAVE THIS AFTER GETTING THE DISCORDIA LIBRARY, OR IT WONT WORK**

`client:run`

In your script, you MUST always have the `client:run` function, which will run your bot.
At the start of you writing your script, just leave `client:run(<Your Token>)` at the end.

----------------
### Writing your bot

#### Starting off

At the start of your script, you may want to add something which will tell you if your bot is successfully online or not.
Running this:
`client:on('ready', function()
	p(string.format('Logged in as %s', client.user.username))
end)`
will print 'Logged in as <Bot Name>' in the Cmd Console.
`client:on('ready' ...` basically runs when your bot has successfully logged on and is running. You can add extra things like `client:setGameName(<Name>)` which will run when the bot has logged on.

#### Calling When someone says something

When someone writes something in your server channels, you can call something.

To start this off, you add:
`client:on('messageCreate', function(message)`
and finish it off with `end)`

**NOTE: To ensure that it doesn't repeat anything that your bot says, put this at the beggining of the 'messageCreate' function:**
`if message.author == client.user then return end`

##### In the middle of that you can add something like:

`message.channel:sendMessage(string.format('%s %s', message.author.username, ' said something!')`

Which will send a message saying something like 'JohnnyMorganz said Something!' in the channel where it was said.
To do this, you need a couple of things:
`message.channel` --> Returns the Channel where the message was sent
`:sendMessage(<message>)` --> Sends a message in the channel specified before the `:`, e.g `message.channel:sendMessage(<message>)
`string.format` --> This converts the scripting language into readable text, otherwise you would end up with a bunch of random numbers and characters etc.
`%s` or `%q` --> These format the string correctly. `%s` means that the following thing, eg `message.author.username`, is a string. If you add `%q`, it will turn that string into a quotation. These must always be before the strings. You can also alter strings in other ways, see http://lua-users.org/wiki/StringLibraryTutorial or other websites for details.

Here is an example of a finished version:
`client:on('messageCreate', function(message)
 if message.author == client.user then return end

message.channel:sendMessage(string.format('%s %s', message.author:getMentionString(), ' said something!'))
end)`

returns:
http://prntscr.com/bam014

• `message.author:getMentionString()` returns the @<user> mention. You can replace it with `message.author.username` to just say their name.

##### You can also make it call when someone says something SPECIFIC, e.g '!hello'
After the `messageCreate` function, add this:
`local cmd, arg = string.match(message.content, '(%S+) (.*)')
	cmd = cmd or message.content
`

After this, add an `if statement`:
`if cmd == '!help' then
 -- whatever you want to say
 end`

Here is an example of a finished version:
`client:on('messageCreate', function(message)
 if message.author == client.user then return end
 local cmd, arg = string.match(message.content, '(%S+) (.*)')
	cmd = cmd or message.content
if cmd == 'hello' then
message.channel:sendMessage(string.format('Hello, %s', message.author:getMentionString()))
end
end)`

returns:
http://prntscr.com/bam1hn

• `message.author:getMentionString()` returns the @<user> mention. You can replace it with `message.author.username` to just say their name.

---------
For more help with writing, contact members in the un-official Dicord API chat, under `#lua_discordia`




