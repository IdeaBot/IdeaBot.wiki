# Making Reactions Do Stuff #

This page is intended for people who want to help expand IdeaBot by giving it more things to react to.  It assumes you have a basic understanding of Python.

## The ReactionCommand Interace ##

There is Reaction<Add/Remove>Command interface (located in reactions/reactioncommand.py if you're curious) that you need to implement for the bot to recognize your reaction command.  There is one method you must write, and another that is optional (in case you need it).

*Note: There are Admin extensions of these interfaces that pass the client (bot) variable into the command as well, which is useful when information from the bot is needed*

**Required:** `action(self, reaction, user)` should do whatever you want the bot to do when responding to your reaction.  You can assume that `reaction` and `user` already passed the `matches` method you wrote, so you don't have to do validation on it. If your action implementation does not have `yield from` in it somewhere, you must import asyncio and classify action as a coroutine (with `@asyncio.coroutine` on the line above `def action(...):`)

**Optional:**`matches(self, reaction, user)` should return `True` when the message should be responded to by the bot.  Note that `reaction` is a `discord.Reaction` object, so to get the emoji, you'll have to do `reaction.emoji`. To get the text from the reaction, you'll have to do `reaction.message.content`. Also note the creator(author) of the message is `reaction.message.author` while the creator of the reaction is `user`.

## A Simple Example ##

This is the Retry Command (located in reactions/ping.py).

For demonstration purposes matches is implemented, but it does not have to be.

```python
from reactions import reactioncommand

class RetryCommand(reactioncommand.AdminReactionAddCommand):

    def matches(self, reaction, user):
        return reaction.emoji == (self.matchemoji(self.emoji) or False) and user == reaction.message.author
        # (None or False) = False ; this prevents returning a NoneType when expecting a bool

    def action(self, reaction, user, client):
        yield from client.on_message(reaction.message)
```

It may look like a lot to take in at first, but it's actually quite simple.  Let's break it down a few lines at a time so we can see how it works

```python
from reactions import reactioncommand
```

The `reactioncommand` import has the ReactionCommand interface class as well as some utility interfaces that can mix in extra functionality to your commands. In this case, AdminReactionAddCommand is used because we need the client variable (hence `Admin`) and we want the reaction command to run when a reaction is added (hence `Add`).

```
class RetryCommand(reactioncommand.AdminReactionAddCommand):
```

This is declaring a class and extending a class: AdminReactionAddCommand.  This is a utility interface from `reactioncommand`.  Ideally you should use `ReactionAddCommand` and/or `ReactionRemoveCommand` whenever appropriate in your own commands, instead of their Admin counterparts. In this case we want the client variable though, so using the Admin interface is appropriate.

```python
    def matches(self, reaction, user):
        return reaction.emoji == (self.matchemoji(self.emoji) or False) and user == reaction.message.author
        # (None or False) = False ; this prevents returning a NoneType when expecting a bool
```

This is the matches method.  This will match the emoji ID you set up earlier in ./data/emoji.config and passed to your class when you initialized it in main.py as well. In this case matches also checks to make sure the user is the author, to prevent people from running other people's messages.

```python
    def action(self, reaction, user, client):
        yield from client.on_message(reaction.message)
```

This runs on_message for the message The `yield from` syntax may be unfamiliar to you, but this is just due to using some `asyncio` stuff in the discord library.

## Hooking Your Reaction Command Into IdeaBot ##

When you write your command, save it in its own file in the commands directory.  Unfortunately it's not as simple as just writing a command; you still have to tell the bot that it exists for it to use it.  Fortunately all you need to do is write 2 lines to do this!

In `main.py` there are 2 additions you need to make to get the bot to use your command:

* At the top of the file add the line `from reactions import <your_command>` where <your_command> is the name of the file you wrote your command in.
* At the bottom, in the `if __name__ == '__main__':` block, add the line bot.register_reaction_command(<your_command>.<YourCommand>(all_emojis_func=bot.get_all_emojis, emoji=bot.get_data(EMOJIS_LOCATION, "<your_emoji>"))` where your_command is the name of the import, YourCommand is the name of the class in the file you wrote and <your_emoji> is the name associated with the emoji's ID in ./data/emoji.config. If you command isn't specific to one emoji, you don't even need to include the emoji parameter!

After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure you command works the way you want it to before sending a pull request.