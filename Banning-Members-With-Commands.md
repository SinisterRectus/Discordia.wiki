This tutorial is for beginners who want a basic understanding of some frequently used Discordia features, such as [Events](https://github.com/SinisterRectus/Discordia/wiki/Events). Before starting this tutorial, if you haven't already, please do the [other tutorials](https://github.com/SinisterRectus/Discordia/wiki#tutorials) before starting this one, as they provide essentials that this tutorial does not cover. 

## Step 1: Events

Events are a class of emitter. Without going into the nitty-gritty, events are emitted when something happens, such as a new member joining the guild. You can use listeners to listen for these and their respective arguments. Then, using them, you can use a function to complete a task, such as sending a message or, in our case, banning someone.

## Step 2: Setting up Your Listener

For this tutorial, we'll be using the messageCreate event and its message argument. We'll create a listener for this event, along with some boilerplate code to get Discordia working.

```lua

local Discordia = require('discordia')
local client = Discordia.client()

client:on('messageCreate', function(message)
	-- Once a message is sent, this function will activate.
end)

client:run('Bot YourBotToken')
```

## Step 3: Validating the Command

Now that we have our listener and our function, we need to validate our command. For this tutorial, we'll be using ```!ban``` and making sure the user has the Ban Members' permission. To do this, we'll perform some checks.

```lua
local Discordia = require('discordia')
local client = Discordia.client()

client:on('messageCreate', function(message)
	if string.lower(string.sub(message.content, 1, 4)) == "!ban" and message.member:hasPermission(0x00000004) and message.author.bot == false and message.mentionedUsers ~= nil then
        --We validate the command by taking the content of the message and turning it into lowercase and checking if the first four characters of this are "!ban", the message's sender has the Ban Members permission, the message's sender is not a bot, and it mentions a user to ban.
    end
end)

client:run('Bot YourBotToken')
```


## Step 4: Banning

Now that we have our checks in place, it's time to execute the action. To do this, we'll take our message and find all mentions of users, then once we have them, ban them.

```lua
local Discordia = require('discordia')
local client = Discordia.client()

client:on('messageCreate', function(message)
	if string.lower(string.sub(message.content, 1, 4)) == "!ban" and message.member:hasPermission(0x00000004) and message.author.bot == false and message.mentionedUsers ~= nil then 
		for i, User in pairs(message.mentionedUsers) do
                   if message.member.highestRole.position > guild.members:get(User.id).highestRole.position then 
                      User.message.guild:banUser(User.id)
		end
	end
end)

client:run('Bot YourBotToken')


```


## Explanation

Now that it's up and running, here's an explanation of what you just wrote, using an example.

If someone were to send a message, such as, `!ban @Example @User`, then the following would happen.


- The `messageCreate` listener is activated.
- The code checks if:
    - The creator of the message has the Ban Members' permission.
    - The creator is not a bot.
    - The message's first four characters, in lowercase, is the `!ban` command.
    - The message mentions any users to ban.

- If all of these are true, then we loop through every instance of a mentioned user in the message, and the following happens:
    - We check if the user to be banned has a higher role than the banner.
    - If so, we ban the user. Otherwise, nothing happens.

----

Prev: [Writing Your First Bot](https://github.com/SinisterRectus/Discordia/wiki/Writing-Your-First-Bot)