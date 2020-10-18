This tutorial is for beginners who want a basic understanding of some frequently used Discordia features, such as [Events](https://github.com/SinisterRectus/Discordia/wiki/Events). Before starting this tutorial, if you haven't already, please do the [other tutorials](https://github.com/SinisterRectus/Discordia/wiki#tutorials) before starting this one, as they provide essentials that this tutorial does not cover. 

## Step 1: Events

Events are a class of emitter. Without going into the nitty-gritty, events are emitted when something happens, such as a new member joining the guild. You can use listeners to listen for these and their respective arguments. Then, using them, you can use a function to complete a task, such as sending a message or, in our case, banning someone.

## Step 2: Setting up Your Listener

For this tutorial, we'll be using the messageCreate event and its message argument. We'll create a listener for this event, along with some boilerplate code to get Discordia working.

```lua

local discordia = require('discordia')
local client = discordia.Client()

client:on('messageCreate', function(message)
	-- Once a message is sent, this function will activate.
end)

client:run('Bot YourBotToken')
```
The first two lines are our dependencies, while the last line runs the bot itself. We synced our listener to the messageCreate event, so whenever someone sends a message, the listener will activate, and its corresponding function will as well.

## Step 3: Validating the Command

Now that we have our listener and our function, we need to validate our command. For this tutorial, we'll be using `!ban` and making sure the user has the Ban Members' permission. To do this, we'll perform some checks.

```lua
local discordia = require('discordia')
local client = discordia.Client()

client:on('messageCreate', function(message)
	if string.lower(string.sub(message.content, 1, 4)) == "!ban" and message.guild:getMember(message.author):hasPermission(0x00000004)
	and message.author.bot == false and message.mentionedUsers ~= nil then
		-- Do this if all of those are true.
	end
end)

client:run('Bot YourBotToken')
```

We validate the command by taking the content of the message and turning it into lowercase and checking if the first four characters of this are `!ban`, the message's sender has the Ban Members permission, the message's sender is not a bot, and it mentions a user to ban. If all of these are true, then the code goes onward. Otherwise, it ends.

## Step 4: Banning

Now that we have our checks in place, it's time to execute the action. To do this, we'll take our message and find all mentions of users, then once we have them, ban them.

```lua
local discordia = require('discordia')
local client = discordia.Client()

client:on('messageCreate', function(message)
	if string.lower(string.sub(message.content, 1, 4)) == "!ban" and message.guild:getMember(message.author):hasPermission(0x00000004)
	and message.author.bot == false and message.mentionedUsers ~= nil then 
		for i, User in pairs(message.mentionedUsers) do
			if message.guild:getMember(message.author).highestRole.position > guild:getMember(user).highestRole.position then 
				User.message.guild:banUser(User.id)
		end
	end
end)

client:run('Bot YourBotToken')


```

This code loops through the array of all mentioned users from `message`'s properties, checking if the person who initiated the command has a higher role than the people to be banned. If they do, it executes. Otherwise, it ends.

----

Prev: [Writing Your First Bot](https://github.com/SinisterRectus/Discordia/wiki/Writing-Your-First-Bot)