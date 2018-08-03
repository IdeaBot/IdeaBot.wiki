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

### plugin.ThreadedPlugin ###
Extending `ThreadedPlugin` will allow you to declare `threaded_action(self, q)`, which is spawned in a separate thread to allow for true non-blocking operations.

> self.__init__(should_spawn_process=True, **kwargs)

Creates the ThreadedPlugin object. Set `should_spawn_process=False` if you plan on using `self.spawn_process()` later, 
otherwise `self.threaded_action()` will be spawned in a new thread when `__init__()` is called, 
along with a separate copy of all variables declared up to that point.
This should not be called outside of `__init__()` and never more than once.

> self.spawn_process()

Starts `self.threaded_action()` in a separate thread. All variables declared in this `ThreadedPlugin` up to this point will be copied over to the other thread, but variables created or changed afterwards will not be synced.

Utility function for spawning the process

> self.threaded_action(queue, **kwargs)

The action to be carried out in the separate thread. By default, `queue` can be used to send certain API tasks to the main thread. 
Use the constants declared in `plugin` to associate `plugin.ARGS`(arguments) and `plugin.KWARGS` (keyword arguments) to an API method. Associations should use a dict or dict-like object.
This will be repeated externally, so there is no need to loop internally to prevent the thread from completing.

> self.action()

This is setup by default. Uses the constants declared in `plugin` to interpret dict or dict-like objects in `self.queue`

> self.queue

A `multiprocessing.Queue` object for communication between the `threaded_action`'s thread and the main thread

### plugin.AdminPlugin ###
Extending `AdminPlugin` will allow your Plugin to have access to the bot variables, through `self.client`.

> self.client

The client variable. This is a modified (subclass) `discord.Client` object

> self.bot

An alias of client

### plugin.Multi ###
Extending `Multi` will give you access to variables shared by other plugins, commands and reactions contained in the same folder through `self.public_namespace.<variable>`.

> self.public_namespace

A class object shared between all plugins, commands and reactions in subfolders sharing the same name in their respective directories.

### plugin.OnReadyPlugin ###
Extending `OnReadyPlugin` will make sure `action()` is not called before the discord API is online and ready. Great for preventing crashes for plugins that require a lot of interaction with the discord API often.

### plugin.OnLoginPlugin ###
Extending `OnLoginPlugin` will make sure `action()` is not called before the discord API is logged in. Similar to `OnReadyPlugin`, but probably calls `action()` before the discord API is fully online and ready. Great for preventing crashes for plugins that use a lot of information about the bot account, like `AdminPlugin`s.

### plugin.OnMessagePlugin ###
Extending `OnMessagePlugin` will make `action()` fire only after a message is sent, in any channel on any server (that Idea has access to). This is very similar to commands.

> self.action(message)

`action` is given another argument, `message`, as `discord.Message` object. Must be defined with `async def`.

### plugin.OnReactionPlugin ###
Extending `OnReactionPlugin` will make `action()` fire only after a message is reacted to, in any channel on any server (that Idea has access to). This is very similar to reactions.

> self.action(reaction, user)

`action` is given two more arguments, `reaction`, a `discord.Reaction`, and `user`, a `discord.Member` who create the reaction. Must be defined with `async def`.