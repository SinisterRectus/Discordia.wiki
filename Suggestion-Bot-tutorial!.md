**Detecting Reactions and Adding Reactions**

**In this tutorial you will learn how to make a Suggestion bot, Detect Reactions and add Reactions.**

**We want to start by making a simple message detector and adding a reaction to it, and we do that by using the event 'messageCreate'**

```lua
client:on('messageCreate', function(message)
-- Now we want to detect if the author is a bot so we don't end up getting one infinite loop.
if message.author.bot then return end
-- Since we are making a suggestion we wouldn't want to make every channel a suggestion channel.
local channel = message.channel.id -- For a less messy script.
if channel == "Your suggestion channel ID" then
-- If you would like just creating a command for it you could add if message.content:sub(1, 4) == prefix..'sug Or whatever your command is' then
-- Next: Delete message and send a new one.
```

**Now that we have detected the suggestion channel we will start making the suggestion message.**

