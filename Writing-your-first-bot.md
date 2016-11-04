Before you code your bot, you will need to make a Discord Application:

* Head to https://discordapp.com/developers/applications/me and create your first App:
![](http://i.imgur.com/3RsackU.png)


* Write the **name** you want for your bot and (optionally) choose a neat **icon**! Then press **Create Application**.
![](http://i.imgur.com/WgvT5Cn.png)


You will be prompted to this page:

* Press _Create a Bot User_ and there will appear some more options like "Public Bot" which means, if it's ticked everyone will be able to add it to his server; what is important for us is pressing "click to reveal" right of Token. There will appear a long _thing_. Keep it **safe** and **do not share** it with nobody!
![](http://i.imgur.com/qeQGqVC.png)

* Token:
![](http://i.imgur.com/K2XqNoF.png)

* Once we have our Bot Token you can go to this [Discordia Bot Example](https://github.com/SinisterRectus/Discordia/blob/master/examples/reply.lua) and insert your token in the `run` function at the bottom.
You have now a bot!
* Run `luvit yourFile.lua` in your VPS / command line (you **must** have all [dependencies](https://github.com/SinisterRectus/Discordia/blob/master/README.md) **installed**) and the bot will login. (If you do not have everything installed, go back and read [[Getting-Started]]!)

Edit the source, add functions, do whatever you want, but remember, do not share your token!


## **Let's move on the important part!**

Let's imagine we want to code a bot that will welcome every new user to our server.
The first thing we need to have in mind is:
* The member object has a state.
* The member object is formed like a table with this data: `mute / server / status / nickname / joinedAt / username / ...`; we will see later how to use this data.

_Warning, I highly recommend you to have Developer Mode activated_
![](http://i.imgur.com/cUTy09V.png)


### **Let's Code!**
There is a short example that is full of explanations, click [here](https://github.com/SinisterRectus/Discordia/blob/master/examples/reply.lua) to go there.

By following that example you will be able to message new users!

Look at the gif to see how it looks: https://gyazo.com/4377246031a638a7c0c6782d00003d58
