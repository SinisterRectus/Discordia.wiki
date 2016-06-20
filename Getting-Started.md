 
 #### Step 1: Install Luvit
 
 Using a command prompt or terminal, open a new directory where you'd like to install the Luvit executables. For example:
   - `cd C:\` or `cd ~/`
   - `mkdir luvit`
   - `cd luvit`
 
 After you have done this, you can install Luvit using the instructions at https://luvit.io/install.html.

 #### Step 2: Install Discordia
Your current working directory should be the luvit folder that you made earlier. Enter `dir` or `ls` to make sure that you have a `lit`, `luvi`, and `luvit` executable. If you do not, then your installation did not work.
If you do have the three, then run `lit install SinisterRectus/discordia` or `./lit install SinisterRectus/discordia`. Note the lowercase D in discordia here. The project is officially named Discordia, but lit package names are traditionally lowercase. This should install the latest version of Discordia and its dependencies into a folder named `deps`. Make sure that folder appeared.
 
 #### Step 3: Add Luvit to your PATH (optional)
 *Soon™*
 
 ### Lua Programming
 @@ -49,9 +35,7 @@ Notepad will work, but it is not a tool for productivity. You'll want to use som
 
 #### Step 2: Open a new file
All lua files have the extension `.lua`. So, in your luvit directory, make a new file with a name like `firstprogram.lua` and open it with the text editor you installed above
 
 #### Step 3: Hello, world!
 
 @@ -72,7 +56,6 @@ Congratulations, you've successfully installed Luvit and used it to run a Lua pr
 - https://luvit.io/ - Luvit's website
 - https://github.com/luvit - Luvit's repositories
 - http://luajit.org/ - LuaJIT's website
 
 If you have successfully installed Luvit and Discordia, and are comfortable with using Lua, proceed to the next step of this tutorial: [[Writing your first bot]].