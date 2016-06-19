This tutorial will show you how to write your first bot with Discordia
Note: any private info regarding bots are all invalid here, please don't use these

# Tokens
let's start practical
[Click here](https://discordapp.com/developers/applications/me) and click new application
In app name, type the name of your bot
You don't need redirect URI(s)
Put anything in the app description
You don't need an avatar

Click the blue button that says Create a Bot User and then click Yes, do it!
next to token

click where it says
click to reveal

your token should look something like this:
MTk0MDYwOTQ2MzM4MDg2OTEz.Ckgc1w.f13P7KfvWHqbauwahoq0tvrM1Rc

# how the bot gets on to the server
first you need the client id
it will be auto-revealed
it should look something like this:
194061349238734848

now go to https://discordapp.com/oauth2/authorize?client_id=##################&scope=bot
replace the ################## with your client id

now the the address should look like this:
https://discordapp.com/oauth2/authorize?client_id=194061349238734848&scope=bot

choose your server and click Authorize

# how the bot logs in
remember the token from earlier?
we need that
at the bottom of your code you should write

`bot:run('your token')`

example:
`bot:run('MTk0MDYwOTQ2MzM4MDg2OTEz.Ckgc1w.f13P7KfvWHqbauwahoq0tvrM1Rc')`

# how to turn on the lib
you can't just run your bot like that!
you will need the required variables

`local lib = require('discordia')`
`local bot = lib.Client:new()`
`local server`
`local channels = {}`
`local prefix = '&'`

you can put your own prefix, I personally like &

# writing your first table

what do you do to make a command?
you need a table!

example:
`local commands = {}`

# writing your first command
now we have a table let's make a command!

`local commands = {`
	`ping = function(msg)`
		`msg.channel:createMessage('pong')`
	`end`
`}`

well done! you have written your first command!

# how to execute your commands
don't turn your bot on yet!

you need a executor

`bot:on('ready', function()`
	`print('Successfully logged in as ' .. bot.user.username)`
	`bot:setGameName('is active')`
	`bot:on('messageCreate', function(msg)`
		`if msg.author ~= bot.user then`
			`if msg.content:sub(1, prefix:len()) == prefix then`
				`print('Received possible command from ' .. msg.author.username)`
				`local cmd, args = parse(msg.content)`
				`if commands[cmd] then`
					`print('Command found (' .. cmd .. ')')`
					`commands[cmd](msg, args)`
					`print('Ran command: ' .. prefix .. cmd .. ' ' .. args)`
				`end`
			`end`
		`end`
	`end)`
`end)`

the bot:setGameName('is active') is optional but I like it as it shows me I can use my bot

# using the bot
you have finished writing your bot!
now go into your command prompt and type luvit what_you_named_your_file.lua
and type &ping in your chat!

# summary
there you go we have covered the basics of making your own bot!
now there are other possibilities 
search the wiki to learn new things!
