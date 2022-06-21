
We suggest you be familiar with discord.py and python. This is a Ticket Bot guide so it couldn't contain a lot of python explanations.

***

## Installing discord.py
We need to install the library [discord.py](https://discordpy.readthedocs.io/en/stable/)

If you are using Windows, then the following should be used instead:
```py
py -3 -m pip install -U discord.py
```

If you are using another operating system or virtual machine go to this [site](https://discordpy.readthedocs.io/en/stable/intro.html#installing).


## Installing discord-components

We need to install the library [discord-components](https://devkiki7000.gitbook.io/discord-components/)

```py
pip install --upgrade discord-components
```
if the above command does not work try this:
```py
py -m pip install --upgrade discord-components
```

> ⚠️ If you meet an error `No matching distribution found for discord-components` when installing, try updating the python version! (It must be upper than 3.6)

## Installing the bot


### Create an Application
Before you're able to create a [bot account](https://discord.com/developers/docs/topics/oauth2#bots) to interact with the Discord API, you'll need to create a new OAuth2 application. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click New Application at the top right of the page.

![image](https://user-images.githubusercontent.com/75272665/174896810-4282af96-973f-4b7c-afea-8fa3b4efceb7.png)

You'll then be prompted to enter a name for your application.

![image](https://user-images.githubusercontent.com/75272665/174896844-759e4f8a-cd8a-4162-a876-f2e97371bed1.png)

The name of your application will be the name displayed to users when they add your bot to their Discord server.
With that in mind, it would be a good idea for your application name to match the desired name of your bot.

Enter your desired application name into the text box, then hit the `Create` button.

After you hit `Create`, you'll be taken to the application page for your newly created application.

![image](https://user-images.githubusercontent.com/75272665/174897050-400054ed-4c6c-47fb-989d-ff5f074ca65f.png)

That was easy, wasn't it?

Before you move on, you may want to upload an icon for your application and provide a short description of what your bot will do. As with the name of your application, the application icon and description will be displayed to users when adding your bot.

### Add a Bot Account

Now that you have an application created, you'll be able to add a brand new bot account to it.

Head on over to the bot page of your application by clicking on `Bot` in the left panel.
From there, click on the `Add Bot` button at the top right of the page.

![image](https://user-images.githubusercontent.com/75272665/174897194-5bd12d26-c0f0-4e2b-b452-527d5ba6bc5e.png)

Then confirm the creation of the bot account.

![image](https://user-images.githubusercontent.com/75272665/174897235-83395a88-d28f-49f3-b2b7-f0d5b3905724.png)

### Invite Your Bot

Now that you have a bot account, you'll probably want to invite it to a server!

A bot account joins a server through a special invite link that'll take users through the OAuth2 flow; you'll probably be familiar with this if you've ever added a public Discord bot to a server. To get the invite link for your bot, head on over to the OAuth2 page of your application.

![image](https://user-images.githubusercontent.com/75272665/174897374-5e31289c-5656-43ff-816b-bc90104bd10f.png)

We'll be using the OAuth2 URL Generator on this page.
Simply tick `bot` under the scopes panel; your bot invite link will be generated directly below.

![image](https://user-images.githubusercontent.com/75272665/174897432-b9ab9477-f95f-40cf-bbb1-d51aa8034ae2.png)

By default, the generated link will not grant any permissions to your bot when it joins a new server.
So make sure you give `Administrator` permission to the bot.

![image](https://user-images.githubusercontent.com/75272665/174897913-faa05682-7bee-4a9a-8e0d-72b145a1df9b.png)

### Get Bot Token

Head back to the bot page and click on `Click to Reveal Token` just above the `Copy` and `Regenerate` buttons to take a peek at your token.

![image](https://user-images.githubusercontent.com/75272665/174898482-14b42824-3d71-4c0a-a770-59749a9667ee.png)

> ⚠️ Handle your bot token with care! Anyone who has your token will have access to your bot account. Be sure to store it in a secure location and never give it to anybody.
>If you ever believe your token has been compromised, be sure to hit the Regenerate button (as seen above) to invalidate your old token and get a brand new token.

