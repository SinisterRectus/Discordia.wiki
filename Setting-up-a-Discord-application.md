Before you start using **Discordia**, you will need to make a new Discord application. This allows you and Discord to keep track of your bot or other applications, and associate them with your main account.

If you already have a bot account, you can skip to [[installing Discordia]].

## Discord Applications

* Head to https://discordapp.com/developers/applications/me to open a new application:
![](http://i.imgur.com/3RsackU.png)


* Write the **name** you want for your bot and (optionally) choose an neat **icon**! Then press **Create Application**.
![](http://i.imgur.com/WgvT5Cn.png)


You will be prompted to this page:

* Press _Create a Bot User_ and there will appear some more options like "Public Bot". If this is ticked, everyone will be able to add it to their server. What is important for us is pressing "click to reveal" right of Token. There will appear a long string. Keep it **safe** and **do not share** it with anyone!
![](http://i.imgur.com/qeQGqVC.png)

* Token:
![](http://i.imgur.com/K2XqNoF.png)


## Adding Bots to a Server

Bots cannot join servers in the same way that regular users do (via invites). Server owners or administrators must add them with a special URL.

The easiest way to do this is with the following:

`https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot`

Paste this URL into a browser and you should reach a page that will allow you to add your bot to servers in which you have permission to do so.

Where it says `CLIENT_ID`, replace that with your client ID from your Discord application page (where you got the token from). **The client ID is not your token!**

## Discord Developer Mode

You should enable a special developer mode in your Discord client before you start coding your bot. This will allow you to easily copy and paste Discord Snowflake IDs. It can be found under User Settings > Appearance.

![](http://i.imgur.com/cUTy09V.png)

----

Next: [[Installing Discordia]]
