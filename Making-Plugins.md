# Making Plugins #

This page is intended for people who want to help expand IdeaBot by adding features.  It assumes you have a basic understanding of Python.

## The Plugin Interface ##

There is a Plugin interface (located in libs/plugins.py if you're curious) that you need to implement in order for the bot to recognize and run your plugin.

`action(self)` is the most important method to implement. Use this method to add whatever functionality you want. It will be looped externally for the whole time the bot is running, so plan accordingly.

For your plugin to be loaded, save your .py file in the `addons` folder or an immediate subfolder of `addons`.

## Some examples ##

Check out plugins in plugins/ for examples. The Plugin interface is very powerful, so it is capable of doing just about anything. You can also link your plugin with command(s) and reaction(s) to make it do even more things!

## Loading Plugins into IdeaBot ##

IdeaBot will automatically load all plugins in plugins/ and plugins/*/ (ie one folder deep) on startup. When you write your plugin, be sure to save it in the right folder.
After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure your plugin works properly before sending a pull request.

# Utility Interfaces #

**WIP**

## plugin.Plugin ##
Extending `Plugin` will allow you to create your own simple plugin.

 *__CONFIGURATION__:* `(defined in <plugin name>.config, under [DEFAULT])`

- `period`*: defines the length of time, in seconds, between calls to `action()`

*-required

## Attributes ##

### Inherited Attributes ###

#### send_message ####
> [discord.Client.send_message](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.send_message)

#### send_file ####
> [discord.Client.send_message](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.send_file)

#### add_reaction ####
> [discord.Client.add_reaction](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.add_reaction)

#### remove_reaction ####
> [discord.Client.remove_reaction](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.remove_reaction)

#### send_typing ####
> [discord.Client.send_typing](https://discordpy.readthedocs.io/en/latest/api.html#discord.Client.send_typing)

#### help ####
>**Addon.help(self, help_args_str)** : *str*
>
> **help_args_str**: the rest of the help message. E.g. if the help message content is `@Idea help my_command some stuff afterwards`, help_args_str will contain `some stuff afterwards`. See UIdea's UI.py add-on for an example of how to use this to modify the behaviour.
>
> **returns** helpstring (defaults to the class's docstring unless help() is overriden)

### Object-specific attributes ###

#### action ####
The plugin's main action. This is looped externally.
> *async*
>
> **Plugin.action(self)** : *None*
>
> **returns** None

#### \_\_init\_\_ ####
Creates the Plugin. You should call `super().__init__(*args, **kwargs)` first, so that the interface works properly.
> **Plugin.\_\_init\_\_(self, \*args, \*\*kwargs)** : *None*
>
> **args**: list of parameters passed into the method.
>
> **kwargs**: dict of keyword arguments passed into the method.
>
> **returns** None

#### shutdown ####
Called when Idea shuts down. This should be used for saving information that you will load next time Idea is started (you can do that in your `self.__init__` function).

> **Plugin.shutdown(self)** : *None*
>
> **returns** None
**All of the following objects are sub-classes of Plugin, so they all have the same methods, even if it is not explicitly written.**

#### public_namespace ####
A package-wide object for sharing variables
> **Plugin.public_namespace** : *CustomNamespace*

## plugin.ThreadedPlugin ##
Extending `ThreadedPlugin` will allow you to declare `threaded_action(self, q)`, which is spawned in a separate thread to allow for true non-blocking operations. The downside to this is you lose access to shared variables (they won't update in the new thread).

 *__CONFIGURATION__:* `(defined in <plugin name>.config, under [DEFAULT])`

- `threadedperiod`*: defines the length of time, in seconds, between calls to `threaded_action()`
- `endprocess`*: defines how the Process should be shutdown. Valid options are `terminate`, `join`, `none` and `kill` (Python3.7+ only)

*-required

### Object-specific Attributes ###

#### \_\_init\_\_ ####
Similar to **Plugin.\_\_init\_\_**, but with a special keyword argument
> **ThreadedPlugin.\_\_init\_\_(self, \*args, should_spawn_process=True, \*\*kwargs)** : *None*
>
> **should_spawn_process** : boolean value which controls the starting of the threaded_action Process. Set this to False if you want to set up some variables before the process is spawned and cut of from the main execution thread's variables.

#### spawn_process ####
Spawns the `threaded_action` Process in a seperate thread. As soon as this method is called, the threaded_action thread will possess a copy of variables, unless they're threadsafe like `multiprocessing.Queue`.
> **ThreadedPlugin.spawn_process(self)** : *None*

#### threaded_action ####
The action to be carried out in the separate thread. By default, `queue` can be used to send certain API tasks to the main thread. 
> **ThreadedPlugin.threaded_action(self, queue, \*\*kwargs)** : *None*
> 
> **queue** : multiprocessing.Queue object for sending (pickle-able) information to the main thread. This can also be accessed through `ThreadedPlugin.queue`. The default `ThreadedPlugin.action` allows the inherited `discord.Client` attributes to be called by sending a dict through `queue` with one of the constants as key to a dict containing args (key `plugin.ARGS`) and kwargs (key `plugin.KWARGS`) for `discord.Client` method.
>
> **kwargs** : dict of keyword arguments. Items in `ThreadedPlugin.threaded_kwargs` will be passed in as keyword arguments.

#### queue ####
> **ThreadedPlugin.queue** : A `multiprocessing.Queue` object for communication between the `threaded_action`'s thread and the main thread

### plugin.AdminPlugin ###
Extending `AdminPlugin` will allow your Plugin to have access to the bot variables, through `self.client`.

#### client/bot ####
> **AdminPlugin.client** : The client variable. This is a modified (subclass) `discord.Client` object

> **AdminPlugin.bot** : alias of `AdminPlugin.client`

## plugin.OnReadyPlugin ##
Extending `OnReadyPlugin` will make sure `action` is not called before the discord API is online and ready. Similar to `OnLoginPlugin`, but `OnReadyPlugin`s may call `action` before the discord API is fully online and ready.

## plugin.OnLoginPlugin ##
Extending `OnLoginPlugin` will make sure `action` is not called before the discord API is logged in. Similar to `OnReadyPlugin`, but `OnLoginPlugin`s calls `action` after the discord API is fully online and ready. Great for preventing crashes for plugins that use a lot of information about the bot account, like `AdminPlugin`s.

### plugin.OnMessagePlugin ###
Extending `OnMessagePlugin` will make `action` fire only after a message is sent, in any channel on any server (that Idea has access to). This is very similar to commands.

#### action ####
Similar to `Plugin.action` but possessing another parameter.
> *async*
> 
> **OnMessagePlugin.action(self, message)** : *None*
>
> **message** : A discord.Message object of the most recent message sent

### plugin.OnReactionPlugin ###
Extending `OnReactionPlugin` will make `action` fire only after a message is reacted to, in any channel on any server (that Idea has access to). This is very similar to reactions.

> *async*
> 
> **OnReactionPlugin.action(self, reaction, user)** : *None*
>
> **reaction** : A discord.Reaction object of the reaction to a message
>
> **user** : A discord.User object of the user who reacted to the message