# Making Plugins #

This page is intended for people who want to help expand IdeaBot by adding features.  It assumes you have a basic understanding of Python.

## The Plugin Interface ##

There is a Plugin interface (located in libs/plugins.py if you're curious) that you need to implement in order for the bot to recognize and run your plugin.

`action(self)` is the most important method to implement. Use this method to add whatever functionality you want. It will be looped externally for the whole time the bot is running, so plan accordingly.

## Some examples ##

Check out plugins in plugins/ for examples. The Plugin interface is very powerful, so it is capable of doing just about anything. You can also link your plugin with command(s) and reaction(s) to make it do even more things!

## Loading Plugins into IdeaBot ##

IdeaBot will automatically load all plugins in plugins/ and plugins/*/ (ie one folder deep) on startup. When you write your plugin, be sure to save it in the right folder.
After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure your plugin works properly before sending a pull request.

## Utility Interfaces ##

**WIP**

### Threaded Plugin ###
Extending `ThreadedPlugin` will allow you to declare `threaded_action(self, q)`, which is spawned in a separate thread to allow for true asynchronous (non-blocking) operations.

### Accessing bot variables ###
Extending `AdminPlugin` will allow your Plugin to have access to the bot variables, through `self.client`

### Global-esque plugins ###
Extending `Multi` will give you access to variables shared by other plugins, commands and reactions contained in the same folder through `self.public_namespace.<variable>`

