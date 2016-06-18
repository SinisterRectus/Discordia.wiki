**Discordia** is a library written in Lua for the Luvit framework. This tutorial is meant for beginner users, and will help you understand the first steps required to set up and use Discordia. You can find more general information about Discordia in the repository's [readme](https://github.com/SinisterRectus/Discordia/blob/master/README.md) and more general information about Luvit at https://luvit.io/.

---

### Installation

Discordia requires the Luvit framework to run. It will not run on a standard installation of Lua or LuaJIT. Luckily, installing both Luvit and Discordia is easy. Follow these steps:

#### Step 1: Install Luvit

##### Without Homebrew

Using a command prompt or terminal, open a new directory where you'd like to install the Luvit executables. For example:
  - `cd C:\` or `cd ~/`
  - `mkdir luvit`
  - `cd luvit`

After you have done this, you can install Luvit using the instructions at https://luvit.io/install.html.

##### With Homebrew

If you have Homebrew installed and working, this process will be a lot simpler.

If you do not have `lua` installed, install it using `brew install lua`.
Then you need to install `lit`: `brew install lit`
Then, install `luvit`: `brew install luvit`

There you go! The `lit` and `luvit` commands should work. Go ahead and try them out!

#### Step 2: Install Discordia

Your current working directory should be the luvit folder that you made earlier. Enter `dir` or `ls` to make sure that you have a `lit`, `luvi`, and `luvit` executable. If you do not, then your installation did not work. But if you installed luvit using homebrew, you do not need these.

If you do have the three, then run `lit install SinisterRectus/discordia` or `./lit install SinisterRectus/discordia`. Note the lowercase D in discordia here. The project is officially named Discordia, but lit package names are traditionally lowercase. This should install the latest version of Discordia and its dependencies into a folder named `deps`. Make sure that folder appeared. Again, if you installed `luvit` and `lit` using Homebrew, the folder will not appear.

#### Step 3: Add Luvit to your PATH (optional)

Note: If you installed `lit` and `luvit` with Homebrew, you should be good to go.

*Soon™*

### Lua Programming

If you already know how to program, great. If you are already proficient with Lua, even better. You can probably skip this part if you've even read this far. Otherwise, here is a short tutorial on writing and running your first Lua program.

#### Step 1: Get a decent text editor

Notepad will work, but it is not a tool for productivity. You'll want to use something else. A popular alternative to Notepad is [Notepad++](https://notepad-plus-plus.org/). You might also want to consider [Atom](https://atom.io/) or [Sublime](https://www.sublimetext.com/). There is also [Emacs](https://www.gnu.org/software/emacs/), [Vim](http://www.vim.org/), and a ton of others. Pick your favorite and install it.

#### Step 2: Open a new file

All lua files have the extension `.lua`. So, in your luvit directory, make a new file with a name like `firstprogram.lua` and open it with the text editor you installed above.

If you do not have a luvit directory, and you installed `lit` and `luvit` with homebrew, you can create a directory for your program instead.

#### Step 3: Hello, world!

- In your new lua file, enter the following text: `print("Hello, world!")` and save it.
- If your command prompt or terminal is not still open, open it, and navigate to your luvit directory, where the `luvit` executable and `firstprogram.lua` both exist. For example: `cd C:\luvit` or `cd ~/luvit`.
- Run `luvit firstprogram.lua` or `./luvit firstprogram.lua` and you should see `Hello, world!` printed to the console.
- If you got a Lua error, go back to check your lua code, and make sure there are no mistakes.

Congratulations, you've successfully installed Luvit and used it to run a Lua program.

### Additional Links

- https://www.lua.org/about.html - More about the Lua language
- http://lua-users.org/wiki/LuaTutorial - Introductory tutorial
- http://lua-users.org/wiki/TutorialDirectory - Main directory for the tutorial above
- https://www.lua.org/pil/contents.html - *Programming In Lua* textbook. The first version is available for free online.
- https://www.lua.org/manual/5.1/ - Lua reference manual most relevant to Luvit
- https://luvit.io/ - Luvit's website
- https://github.com/luvit - Luvit's repositories
- http://luajit.org/ - LuaJIT's website
- http://brew.sh/ - Homebrew's website

If you have successfully installed Luvit and Discordia, and are comfortable with using Lua, proceed to the next step of this tutorial: [[Writing your first bot]].



