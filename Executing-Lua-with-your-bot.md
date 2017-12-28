I've seen a significant number of people attempt to execute Lua code with their Discordia bots with varying success. In order to clear up confusion about how this can be done, I will explain one method of doing this. 
 
Note that this guide is for experienced Lua users. Do not attempt to do this if you are new to Lua or programming. 
 
**Additionally, you should restrict the use of this feature only to yourself, the bot owner. Allowing other users to execute code via your bot is a security risk. Trust no one!** 
 
## Content Parsing 
 
This tutorial assumes that you have already parsed your message content for a specific prefix (such as `!` or `/`) and command (such as `lua`, `eval`, or `exec`). Once you have the prefix and command stripped from the content, you should be left with a string of Lua code. For example: 
 
```lua 
"/lua print('hello world')" 
``` 
becomes 
```lua 
"print('hello world')" 
``` 
 
## Dynamic Execution 
 
### Early Filtering 
 
Let's say you have a function that takes Lua code `arg` to execute and the corresponding message object `msg` as arguments. The first thing you want to do is filter some situations: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner 
 
end 
``` 
 
You'll probably want to make sure `arg` is valid if your command handler did not already do this. I also strongly recommend that you restrict the usage of this command to only the owner of the bot, as executing random code can be a security risk. 
 
### Executing Lua Code 
 
In Lua 5.1, `load` is used for executing functions and `loadstring` is used for executing strings. In Lua 5.2, `loadstring` was removed and `load` was changed to execute strings, and was given more features. In LuaJIT and Luvit, the 5.2 version of `load` is used, and `loadstring` is an alias for the same function. For simplicity, I will use `load`, which is documented [here](https://www.lua.org/manual/5.2/manual.html#pdf-load). 
 
As documented, `load` returns a function if it was successful, or a syntax error if it was not. Thus, you can execute code and check for syntax errors first: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  local fn, syntax_err = load(arg) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
end 
``` 
If a syntax error is discovered, it can be sent as a reply to the Discord message. If the function is created, we can execute the code that it represents: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner 

  local fn, syntax_err = load(arg) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors
 
end 
``` 
 
Notice that I used `pcall` here. If there is a runtime error, `pcall` will prevent it from crashing your bot, and will return the error message instead. Like with the syntax error, this can be sent as a reply to the Discord message. 
 
This is actually enough information to execute Lua code, but there are probably some more things that you will want to do. 
 
### Function Environments 
 
Without getting into excessive detail, Lua functions have an environment that contains all of the variables that the function can "see". The default environment for a function created by `load` is a sandboxed standard Lua global environment with nothing special; no Luvit or Discordia features. In order to have advanced functionality, you wil need to define a custom environment table.   
**Using table.copy requires that discordia.extentions() has been called**
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  local sandbox = table.copy(_G) -- create a sandbox environment 

  local fn, syntax_err = load(arg) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
end 
``` 
Of course, you can customize your environment to include or exclude certain features. For example, you might want to excluse the `os` library: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.os = { } -- remove global features if necessary 
  
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
end 
``` 
 
Or you might want to add Discordia objects: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
end 
``` 
 
Now you can do things like send messages to a channel or print your guild's member count. 
 
### Re-directing print statements 
 
One thing you might have noticed is that `print` will print strings to your Lua console (which is expected). What if you want to use your Discord channel as the console? The naive way to do this would be to define print as a message creator: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) 
    msg:reply(...) -- don't do this, this will create a new message for every print() called in the code
  end) 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors  
 
end 
``` 
 
The problem with this is that for every call to `print`, you will create a message. This can become excessive if you have a lot of things to print, or are printing from inside of a lengthy loop. Wouldn't it be better if you can combine all of these printed lines into one message? 
 
To do this takes some trickery. First, you need a place to collect all the printed lines as they are generated during the code execution. Let's use a table: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  local lines = {} -- this is where our printed lines will collect 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
end 
``` 
 
Now you need to re-define `print` so that instead of printing to the console, it dumps its lines to the `lines` table. We can use a helper function to do this: 
 
```lua 
local function dumpline(...) 
  local ret = {} 
  for i = 1, select('#', ...) do 
    local arg = tostring(select(i, ...)) 
    table.insert(ret, arg) 
  end 
  return table.concat(ret, '\t') 
end 
``` 
 
This function simulates the behavior of Lua's print function. It takes a variable number of arguments, converts them to strings, and concatenates them with tabs. The difference is that instead of writing the line to stdout, it returns the line. 
 
You can do the same thing for Luvit's pretty-print function: 
 
```lua 
local pretty = require('pretty-print') 
 
local function pretty_dumpline(...) 
  local ret = {} 
  for i = 1, select('#', ...) do 
    local arg = pretty.strip(pretty.dump(select(i, ...))) 
    table.insert(ret, arg) 
  end 
  return table.concat(ret, '\t') 
end 
``` 
 
These can now be used to populate your `lines` table when ever `print` or `p` are encountered in your code: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner 
 
  local lines = {} -- this is where our printed lines will collect 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) -- intercept printed lines with this 
    table.insert(lines, dumpline(...)) 
  end 
 
  sandbox.p = function(...) -- intercept pretty-printed lines with this 
    table.insert(lines, pretty_dumpline(...)) 
  end 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
end 
``` 
 
After the table has been filled, you need to concatenate the lines and send them to then channel: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) -- intercept printed lines with this 
    table.insert(lines, dumpline(...)) 
  end 
 
  sandbox.p = function(...) -- intercept pretty-printed lines with this 
    table.insert(lines, pretty_dumpline(...)) 
  end 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
  lines = table.concat(lines, '\n') -- bring all the lines together 
  return code(lines, msg) -- and send them as a message reply 
 
end 
``` 
 
### Stripping Input and Output 
 
What if you have a lot of code to input? Sometimes it's easier to put it into a code block, but Lua cannot interpret markdown code blocks. You have to strip the markdown characters from the content before running the code: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  arg = arg:match('```l?u?a?\n(.+)```') -- strip markdown codeblocks 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) -- intercept printed lines with this 
    table.insert(lines, dumpline(...)) 
  end 
 
  sandbox.p = function(...) -- intercept pretty-printed lines with this 
    table.insert(lines, pretty_dumpline(...)) 
  end 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
  lines = table.concat(lines, '\n') -- bring all the lines together 
  return msg:reply({ code = true, content = lines }) -- and send them as a message reply 
 
end 
``` 
 
What if the output is greater than the default Discord message length of 2000 characters? You'll probably want to handle this, since sometimes code output can become lengthy. You can either split it into multiple messages, truncate it or spit to a file which can be read: 
 
```lua 
local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  arg = arg:match('```l?u?a?\n(.+)```') -- strip markdown codeblocks 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) -- intercept printed lines with this 
    table.insert(lines, dumpline(...)) 
  end 
 
  sandbox.p = function(...) -- intercept pretty-printed lines with this 
    table.insert(lines, pretty_dumpline(...)) 
  end 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
  lines = table.concat(lines, '\n') -- bring all the lines together 

  if #lines > 1990 then -- test if lines is too big
    return msg:reply({ content = 'Execution Output was too large!', file = { 'large execution.txt', lines } }) -- throw it out via file
  else
    return msg:reply({ code = true, content = lines })-- and send them as a message reply
  end
 
end 
``` 
 
### Full Code
Using this requires that discordia.extentions() has been called
```lua
local pretty = require('pretty-print') 
 
local function pretty_dumpline(...) 
  local ret = {} 
  for i = 1, select('#', ...) do 
    local arg = pretty.strip(pretty.dump(select(i, ...))) 
    table.insert(ret, arg) 
  end 
  return table.concat(ret, '\t') 
end 

local function dumpline(...) 
  local ret = {} 
  for i = 1, select('#', ...) do 
    local arg = tostring(select(i, ...)) 
    table.insert(ret, arg) 
  end 
  return table.concat(ret, '\t') 
end 

local function exec(arg, msg) 
 
  if not arg then return end -- make sure code was provided
  if msg.author ~= msg.client.owner then return end -- restrict this to only the bot owner
 
  arg = arg:match('```l?u?a?\n(.+)```') -- strip markdown codeblocks 
 
  local sandbox = table.copy(_G) -- create a sandbox environment  
  sandbox.message = msg -- add features if necessary 
 
  sandbox.print = function(...) -- intercept printed lines with this 
    table.insert(lines, dumpline(...)) 
  end 
 
  sandbox.p = function(...) -- intercept pretty-printed lines with this 
    table.insert(lines, pretty_dumpline(...)) 
  end 
 
  local fn, syntax_err = load(arg, 'Lua Execution', 't', sandbox) -- load the code as a lua function
  if not fn then return msg:reply({ code = true, content = syntax_err }) end -- handle syntax errors 
 
  local success, runtime_err = pcall(fn) -- run the code
  if not success then return msg:reply({ code = true, content = runtime_err }) end -- handle runtime errors 
 
  lines = table.concat(lines, '\n') -- bring all the lines together 

  if #lines > 1990 then -- test if lines is too big
    return msg:reply({ content = 'Execution Output was too large!', file = { 'large execution.txt', lines } }) -- throw it out via file
  else
    return msg:reply({ code = true, content = lines })-- and send them as a message reply
  end
 
end 
```

---- 
 
You now should have enough information to set up your own Lua code executor in your Discordia bot. Hopefully this tutorial was informative. Thanks for reading.