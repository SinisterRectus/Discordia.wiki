This tutorial is will give you a basic understanding of some frequently used Discordia features, such as [Events](https://github.com/SinisterRectus/Discordia/wiki/Events). Before starting this tutorial, if you haven't already, please do the [previous tutorials](https://github.com/SinisterRectus/Discordia/wiki#tutorials) before starting this one, as they provide essentials that this tutorial does not cover. 

## Step 1: Learn Events

Events are a class of emitter. Without going into the nitty-gritty, events are emitted when something happens, such as a new member joins, someone sends a message, or a reaction is added. To start listening to those events and their respective arguments, you assign a listener to the said event, a listener is basically a callback (a function). Then using those listeners, you execute some logic, such as sending a message, or in this case, banning a member.

## Step 2: Setting up The Listener

For this tutorial, we'll be using the `messageCreate` event to detect when someone wants to use the command.

Require the Discordia module and init a client class, that `client` represents the bot client side, therefor any events from Discord can be listened to from `client`.

```lua

local discordia = require('discordia')
local client = discordia.Client()

```

Then we'll use the `on` method to assign a listener to the `messageCreate` event, this will allow us to know when someone sends a message, such as `hello` or `!ban @member`. We'll also add a check first, whether the member who sent the message is a bot or not, because we do not want bots to interact with our bot!

```lua

client:on('messageCreate', function(message) - Once a message is sent, this function will be executed.
  if message.author.bot then return end -- Make sure a bot cannot execute this command

  -- We still need to implement more logic here!
end)

```

## Step 3: Detecting The Command

Now that we have our listener set up, we need to detect when the message is a command, so it ignores any other message such as `hello` and allow any other message that starts with a command such as `!ban`. To do this we'll check when is the message content starts with the bot prefix (we will assume it is `!` in this tutorial), plus the command name which will be `ban`. The `string.sub` method will subtract the characters starting at 1 and to character 4, and will return that substring, we'll check against that return whether it matches `!ban` or not.

This is the same last piece of code, just added the detecting logic to its callback.

```lua

client:on('messageCreate', function(message)
  if message.author.bot then return end

  if message.content:sub(1, 4) == '!ban' then
    -- This is indeed a message with command, we shall do some logic here
  end
end)

```

## Step 4: Validating The Command

Now that we indeed do know that the user wants to execute the ban command, we need to check somethings, such as, do they have the enough permissions? Are there any mentioned members?

```lua

client:on('messageCreate', function(message)
  if message.author.bot then return end

  if message.content:sub(1, 4) == '!ban' then
    local author = message.guild:getMember(message.author.id)
    local member = message.mentionedUsers.first

    if not member then
      -- The user have not mentioned any member to be banned
      message:reply("Please mention a member to ban!")
      return
    elseif not author:hasPermission("banMembers") then
      -- The user does not have enough permissions
      message:reply("You do not have `banMembers` permissions!")
      return
    end

    -- We still have to implement the actual banning logic here
  end
end)

```

## Step 5: Banning

Now that we have our checks in place, it's time to do the actual banning. To do this, we'll take our message and iterate all of the mentioned users, and ban them one after one. Before every ban we will make sure the user who executed the command have a higher role than the banned user.

```lua

client:on('messageCreate', function(message)
  if message.author.bot then return end

  if message.content:sub(1, 4) == '!ban' then
    local author = message.guild:getMember(message.author.id)
    local member = message.mentionedUsers.first

    if not member then
      -- The user have not mentioned any member to be banned
      message:reply("Please mention a member to ban!")
      return
    elseif not author:hasPermission("banMembers") then
      -- The user does not have enough permissions
      message:reply("You do not have `banMembers` permissions!")
      return
    end

    for user in message.mentionedUsers:iter() do
      member = message.guild:getMember(user.id)
      if author.highestRole.position > member.highestRole.position then
        member:ban()
      end
    end
  end
end)

```

## Step 6: Running Your Bot

Now everything should be set up correctly, we just have to add the `run` method to tell the client to start the auth and start the bot.

Add this line to the very end of the your code.

```lua

client:run("Bot BOT_TOKEN")

```

Make sure to replace `BOT_TOKEN` with your actual bot token. Your code should look something like this now:

```lua

local discordia = require('discordia')
local client = discordia.Client()

client:on('messageCreate', function(message)
  if message.author.bot then return end

  if message.content:sub(1, 4) == '!ban' then
    local author = message.guild:getMember(message.author.id)
    local member = message.mentionedUsers.first

    if not member then
      -- The user have not mentioned any member to be banned
      message:reply("Please mention a member to ban!")
      return
    elseif not author:hasPermission("banMembers") then
      -- The user does not have enough permissions
      message:reply("You do not have `banMembers` permissions!")
      return
    end

    for user in message.mentionedUsers:iter() do
      member = message.guild:getMember(user.id)
      if author.highestRole.position > member.highestRole.position then
        member:ban()
      end
    end
  end
end)

client:run("Bot BOT_TOKEN")

```

Prev: [Writing Your First Bot](https://github.com/SinisterRectus/Discordia/wiki/Writing-Your-First-Bot)