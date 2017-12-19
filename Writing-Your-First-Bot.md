This tutorial will walk you through the steps required to get a simple bot up and running. If you have not already created a bot account, you must do this: see [[Setting up a Discord application]]. If you have not already installed Discordia, you must do this: see [[Installing Discordia]].

## Step 1: Learn Lua

This tutorial assumes that you already know how to use the Lua programming language. If you do not, you will need to learn the basics before you write a Discord bot. Here are some resources that you can use to learn more about Lua, LuaJIT, and Luvit:

- https://www.lua.org/about.html - More about the Lua language
- http://lua-users.org/wiki/LuaTutorial - Introductory tutorial
- http://lua-users.org/wiki/TutorialDirectory - Main directory for the tutorial above
- https://www.tutorialspoint.com/lua/ - Contains all the basics and some extra
- https://www.lua.org/pil/contents.html - *Programming In Lua* textbook. The first version is available for free online.
- https://www.lua.org/manual/5.1/ - Lua reference manual most relevant to Luvit
- https://luvit.io/ - Luvit's website
- https://github.com/luvit - Luvit's repositories
- http://luajit.org/ - LuaJIT's website

## Step 2: Find a good text editor

Any text editor will work, but simple ones like Notepad on Windows may not be sufficient. A popular alternative to Notepad is [Notepad++](https://notepad-plus-plus.org/). You might also want to consider [Atom](https://atom.io/), [VSCode](https://code.visualstudio.com/), or [Sublime](https://www.sublimetext.com/). There is also [Emacs](https://www.gnu.org/software/emacs/), [Vim](http://www.vim.org/), and a ton of others. Pick your favorite and install it.

## Step 3: Create a Lua File

All Lua files have the extension `.lua`. In the same directory where you installed Luvit earlier, make a new file with the name `bot.lua` and open it with the text editor you installed above. The name can be anything, but we'll use "bot" for simplicity.

## Step 4: Start Creating Your first Code

## Please format this correctly, I do not know how to, Thanks!


``These are your `dependencies` do not delete these.
local discordia = require('discordia')
local client = discordia.Client()

This signs in to your bot and checks the token and if its valid, It will print that you are logged into Your bots username
client:on('ready', function()
	print('Logged in as '.. client.user.username)
end)

This is the command that will create your first message, You can change "!ping" and "Pong!"
client:on('messageCreate', function(message)
	if message.content == '!ping' then
		message.channel:send('Pong!')
	end
end)

This is what logs in to your bot, replace "TOKEN" with your bot's token :D
client:run('Bot TOKEN')``

After doing this go into your folder/area with your Bot's file and type 
"Luvit (FILENAME).lua"
Windows PowerShell does not load commands from the current location by default. Instead Type
 ".\luvit (FILENAME).lua"


Prev: [[Installing Discordia]]
