# Making Reactions Do Stuff #

This page is intended for people who want to help expand IdeaBot by giving it more things to react to.  It assumes you have a basic understanding of Python.

## The ReactionCommand Interace ##

There is Reaction<Add/Remove>Command interface (located in libs/reaction.py if you're curious) that you need to implement for the bot to recognize your reaction command.  There is one method you must write, and another that is optional (in case you need it).

*Note: There are Admin extensions of these interfaces that pass the client (bot) variable into the command as well, which is useful when information from the bot is needed*

**Required:** `action(self, reaction, user)` should do whatever you want the bot to do when responding to your reaction.  You can assume that `reaction` and `user` already passed the `matches` method you wrote, so you don't have to do validation on it. If your action implementation does not have `yield from` in it somewhere, you must import asyncio and classify action as a coroutine (with `@asyncio.coroutine` on the line above `def action(...):`)

**Optional:**`matches(self, reaction, user)` should return `True` when the message should be responded to by the bot. The `matches` method is only called when the emoji set up for your reaction-command is added to or removed from a message. Note that `reaction` is a `discord.Reaction` object, so to get the emoji, you'll have to do `reaction.emoji`. To get the text from the reaction, you'll have to do `reaction.message.content`. Also note the creator(author) of the message is `reaction.message.author` while the creator of the reaction is `user`.

For your reaction command to be loaded, save your .py file in the `addons` folder or an immediate subfolder of `addons`.

## A Simple Example ##

This is the Retry Command (located in [addons/basics/ping.py](https://github.com/IdeaBot/basics/blob/master/ping.py)).

For demonstration purposes matches is implemented, but it does not have to be.

```python
from libs import reaction as reactioncommand

class Reaction(reactioncommand.AdminReactionAddCommand):

    def matches(self, reaction, user):
        return reaction.emoji == (self.matchemoji(self.emoji) or False) and user == reaction.message.author
        # (None or False) = False ; this prevents returning a NoneType when expecting a bool

    def action(self, reaction, user, client):
        yield from client.on_message(reaction.message)
```

It may look like a lot to take in at first, but it's actually quite simple.  Let's break it down a few lines at a time so we can see how it works

```python
from libs import reaction as reactioncommand
```

The `reactioncommand` import has the ReactionCommand interface class as well as some utility interfaces that can mix in extra functionality to your commands. In this case, AdminReactionAddCommand is used because we need the client (bot) variable (hence `Admin`) and we want the reaction command to run when a reaction is added (hence `Add`).

```python
class Reaction(reactioncommand.AdminReactionAddCommand):
```

This is declaring the Reaction class and extending a class: AdminReactionAddCommand.  This is a utility interface from `reaction`, imported as `reactioncommand` to be more verbose.  Ideally you should use `ReactionAddCommand` and/or `ReactionRemoveCommand` whenever appropriate in your own commands, instead of their Admin counterparts. In this case we want the client variable though, so using the Admin interface is appropriate.

You can declare other classes in the same file as your reaction command, but the `Reaction` class must be declared. IdeaBot calls the each `Reaction` class while loading each reaction command, so the loading of your reaction command will fail if a `Reaction` class does not exist in your Python file.

```python
    def matches(self, reaction, user):
        return reaction.emoji == (self.matchemoji(self.emoji) or False) and user == reaction.message.author
        # (None or False) = False ; this prevents returning a NoneType when expecting a bool
```

This is the matches method.  This will match the emoji ID you set up earlier by running the emoji setup command (`@Idea emoji -> retry`). In this case, matches also checks to make sure the user is the author, to prevent people from running other people's messages.

```python
    def action(self, reaction, user, client):
        yield from client.on_message(reaction.message)
```

This runs `on_message` for the message The `yield from` syntax may be unfamiliar to you, but this is just due to using some `asyncio` stuff in the discord library.

## Hooking Your Reaction Command Into IdeaBot ##

IdeaBot automatically loads all reaction commands placed directly in `/reactions/` or `/reactions/*/` (ie one folder deep). When you write your reaction command, save it in its own file in the reactions directory.

After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure you command works the way you want it to before sending a pull request.

## Utility Interfaces ##

A lot of utility interfaces are similar between the command and reaction libs.

### On Reaction Add ###
Extending `ReactionAddCommand` will make your command get checked every time an emoji reaction is added to a message. This interface, or `ReactionRemoveCommand`, must be extended by your command if it doesn't extend any other utility interfaces.

### On Reaction Remove ###
Extending `ReactionRemoveCommand` will make your command get checked every time an emoji reaction is removed from a message. This interface, or `ReactionRemoveCommand`, must be extended by your command if it doesn't extend any other utility interfaces.

### Private Reacting ###
Extending `PrivateReactionCommand` will make your command require to be sent in a Private Message to Idea to match it.

### Accessing bot variables ###
Extending `AdminReactionCommand` will make your command's `action` method be called with an extra parameter, the bot's namespace (this is the `self` namespace of the bot class). Your command's action command must be able to accept the bot variable, like this:
```python
def action(self, message, send_func, client):
    # whatever you want it to do
    pass
```

### Watched messages ###
Extending `WatchCommand` will give you access to the `self.always_watch_messages` list, which contains all the messages the bot will always watch. Add a command to the list to make sure the bot won't forget about the message when it hits it's memory quota for messages.

### Roles ###
Extending `RoleReaction` will give you access to the `self.role_messages` variable, which is a dictionary of dictionaries, stored by message id, associating emoji ID (or emoji strings, if it's a Unicode emoji) to role ID.

### Useless? ###
Extending `Dummy` will make your command do nothing. Both `matches` and `action` won't be called. This is useful in conjunction with `Multi` to set up variables for other commands in the same folder.

### Config ###
Extending `Config` will give your command access to your configuration file for the command, as set by `<your command name>config=<your command's configuration's name>.config` in `/data/config.config`. The configuration file is a `dataloader.datafile` assigned to `self.config`.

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
> **help_args_str**: the rest of the help message. E.g. if the help message content is `@Idea help my_command some stuff` afterwards, help_args_str will contain `some stuff afterwards`. See UIdea's UI.py add-on for an example of how to use this to modify the behaviour.
>
> **returns** helpstring (defaults to the class's docstring unless help() is overriden)

### Object-specific attributes ###

#### matches ####
> **Reaction.matches(self, reaction, user)** : *bool*
>
> **reaction**: discord.Reaction object of the reaction.
>
> **user**: discord.User object of the user who added/removed the reaction
>
> **returns** is match (whether action should be called for this command)

#### action ####
> *@asyncio.coroutine*
>
> **Reaction.action(self, reaction, user)** : *None*
>
> **reaction**: discord.Reaction object of the reaction.
>
> **user**: discord.User object of the user who added/removed the reaction
>
> **returns** None
