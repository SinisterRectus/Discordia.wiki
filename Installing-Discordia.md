**Discordia** requires the Luvit framework to run. It will not run on a standard installation of Lua or LuaJIT. Luckily, installing both Luvit and Discordia is easy. Follow these steps:

### Step 1: Install Luvit

Using a command prompt or terminal, open a new directory where you'd like to install the Luvit executables. For example:
  - `cd C:\` or `cd ~/`
  - `mkdir luvit`
  - `cd luvit`

After you have done this, you can install Luvit using the instructions at https://luvit.io/install.html.

### Step 2: Install Discordia

Your current working directory should be the luvit folder that you made earlier. Enter `dir` or `ls` to make sure that you have a `lit`, `luvi`, and `luvit` executable. If you do not, then your installation did not work.

If you do have the three, then run `lit install SinisterRectus/discordia` or `./lit install SinisterRectus/discordia`. Note the lowercase D in discordia here. The project is officially named Discordia, but lit package names are traditionally lowercase. This should install the latest version of Discordia and its dependencies into a folder named `deps`. Make sure that folder appeared.

**Note**: If you are updating Discordia, delete your old Discordia folder and then re-install the library via lit.

----

Prev: [[Setting up a Discord application]] | Next : [[Writing your first bot]]
