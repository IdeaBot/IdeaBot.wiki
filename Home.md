Welcome to the IdeaBot wiki!

I'm sure you're just here because you wanted to click on all the nice tabs and see what they did. Nevertheless, I will explain how tf this thing works.

### Setup
If you're looking for how to set up Idea on your server, [click here](https://github.com/IdeaBot/IdeaBot/wiki/Setup).

Otherwise, continue to learn how to host your own bot.

### Running it for the first time:
IdeaBot contains some submodules, so be sure to use `--recursive` in your clone command. Alternately, do
```git submodule update --init```
after cloning IdeaBot to initialize and clone the submodules.

You need to install some Python3 dependencies before the bot will function properly. These are stored in the requirements.txt file(s) so it's one easy command:

```pip3 install -r <path to IdeaBot directory>/requirements.txt <path to IdeaBot directory>/addons/**/requirements.txt```

or

```pip install -r <path to IdeaBot directory>/requirements.txt <path to IdeaBot directory>/addons/**/requirements.txt```.

If both of those commands give an error, you probably need to install pip, or connect to the internet.

### Config

In order to connect to the Discord API, you need to create a credentials.config file in the /data folder containing the following:

```
[DEFAULT]
token=<your token>
```
Replace `<your token>` with your Discord bot token generated from the [Discord developper site](https://discordapp.com/developers/applications/).

### Startup

Now the bot is ready to run! (Yes, Idea is supposed to be that easy to set up)

To start the bot, run the following in your terminal (or command prompt):

```python3 main.py``` (if you only have Python3.6 or greater installed)

or 

```python3.6 main.py``` (if you have other Python3 versions installed)

and the bot should start up. 

To stop it, simply press CTRL+C.

**NOTE:** IdeaBot is fully tested on Linux. The bot may also work on Windows, but I'm not sure why you'd want to put yourself through that when you can install Linux from the Windows 10 store.

### Suggesting Features:
If you want a feature added, and you don't want to make it yourself, ask for it in the #wishlist channel [on our Discord](https://discord.gg/gwq2vS7) or create an Issue!