This tutorial will help you to start up your Bot

-----------------------------------
### Setting up a Discord Application

#### Step 1: Create an App

Visit this page: https://discordapp.com/developers/applications/me#top, and create a new application

#### Step 2: Get your Oauth2 link

Find the `Client/Application ID` on your application page (Should be the first numbers that come up)
Go to this link, substituting `<ClientID>` with what your ID:
https://discordapp.com/oauth2/authorize?client_id=<ClientID>&scope=bot

That is your Oauth2 link.

#### Step 3: Add the bot to your server

Visit the link you just made above and set it up in a server, once that's done, your application is created.

### Installation

#### Step 1: Download luvit

Go to the luvit website (https://luvit.io/) then follow the instructions provided there for how to install for your platform

#### Step 2: Open up Command Prompt

Search `cmd` in your Start Menu and open up Command Prompt

#### Step 3: Install the discordia library

In Command Prompt, run `lit install SinisterRectus/discordia` which will install the discordia library to your directories.

### Making a Lua Script

#### Step 1: Get a lua writer

Choose a lua writer of your choice, i.e. Sublime - make sure it is set to 'Lua'.

#### Step 2: Write your script

Write out your script. For starters, you may want to use the script in the `examples` folder to start off

#### Step 3: Save your script

Save your script to the directory where the discordia library is installed (for ease of access)
To find out where this directory is, type `dir` in Command Prompt to find out what else is there.

### Running your script

#### Step 1: Find your script

If your script was not saved in the directory where discordia was installed, make sure you have to path ready. Otherwise, skip this step.

#### Step 2: Run your script

If you saved the script in the directory where discordia was installed, run `luvit <script name>` in Command Prompt, if not, run `luvit <script path>` in Command Prompt.

This should start up your bot! 

