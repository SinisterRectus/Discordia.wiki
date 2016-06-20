**Discordia** is a library written in Lua for the Luvit framework. This tutorial is meant for beginner users, and will help you understand the first steps required to set up and use Discordia. You can find more general information about Discordia in the repository's [readme](https://github.com/SinisterRectus/Discordia/blob/master/README.md) and more general information about Luvit at https://luvit.io/.

---

### Installation

Discordia requires the Luvit framework to run. It will not run on a standard installation of Lua or LuaJIT. Luckily, installing both Luvit and Discordia is easy. Follow these steps:

#### Step 1: Install Luvit

Using a command prompt or terminal, run the following commands to install and update Lua, LuaJIT and Luvit:

  - `brew install lua` *(Install Lua.)*
  - `brew install luajit` *(Install LuaJIT.)*
  - `brew install lit` *(Install lit.)*
  - `brew install luvit` *(Install Luvit.)*
  - `lit update` *(Update Luvit and lit)*

Lit is Luvit's package manager, which can update Luvit, download APIs, and more. It is mainly useful for installing Discordia and updating Luvit to the latest version.

#### Step 2: Install Discordia

In order to install Discordia, you'll need to run this command:

  - `lit install SinisterRectus/discordia`

Note the lowercase D in discordia here. The project is officially named Discordia, but lit package names are traditionally lowercase.

#### Step 3: Run your Program

Now that you've got Luvit up and running, we'll need to run some code in order to make a bot. No worries, this is as easy as `luvit pie` (if your file is named `pie.lua` that is).

In order to run your program, you'll need to run `luvit [program]` where [program] is the path to your program.

### Additional Links

- https://www.lua.org/about.html - More about the Lua language
- http://lua-users.org/wiki/LuaTutorial - Introductory tutorial
- http://lua-users.org/wiki/TutorialDirectory - A list of tutorials
- https://www.lua.org/pil/contents.html - *Programming In Lua* textbook. The first version is available for free online.
- https://www.lua.org/manual/5.1/ - Lua reference manual most relevant to Luvit
- https://luvit.io/ - Luvit's website
- https://github.com/luvit - Luvit's repositories
- http://luajit.org/ - LuaJIT's website
- http://brew.sh - Homebrew's website

If you have successfully installed Luvit and Discordia, and are comfortable with using Lua, proceed to the next step of this tutorial: [[Writing your first bot]].