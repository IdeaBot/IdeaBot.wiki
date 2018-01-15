# Making Commands #

This page is intended for people who want to help expand IdeaBot by giving it more things to react to.  It assumes you have a basic understanding of Python.

## The Command Interace ##

There is Command interface (located in commands/command.py if your curious) that you need to implement for the bot to recognize your command.  There are two methods you need to write in your command: matches and action.

`matches(self, message)` should return `True` when the message should be responded to by the bot.  Note that `message` is a `discord.Message` object, so to get the text of the message, you'll have to do `message.content`.  Also note that regex `MatchObject`s habe boolean values, so you can return the result of `re.search`.

`action(self, message, send_func)` should do whatever you want the bot to do when responding to your command.  You can assume that `message` already passed the `matches` method you wrote, so you don't have to do validation on it.  `send_func` is a `discord.Client::send_message` function.  Call it like `yield from send_func(message.channel, "<Your text here>")`.

## A Simple Example ##

This is the Ping Command (located in commands/ping.py)

```python
from commands import command
import re

class PingCommand(command.DirectOnlyCommand, command.BenchmarkableCommand):
    '''PingCommand is a command that responds to the word "ping" as a quick way
    of checking that the bot is working correctly.'''

    def matches(self, message):
        # match objects have a boolean value, so we can just return
        return re.search(r'\bping\b', message.content, re.IGNORECASE)

    def action(self, message, send_func):
        yield from send_func(message.channel, "PONG.")
```

It may look like a lot to take in at first, but it's actually quite simple.  Let's break it down a few lines at a time so we can see how it works

```python
from commands import command
import re
```

The `command` import has the Command interface class as well as some utility interfaces that can mix in extra functionality to your commands.  The `re` import is the regular expression library, which this command uses to match the message.

```
class PingCommand(command.DirectOnlyCommand, command.BenchmarkableCommand):
```

This is declaring a class and extending two classes: DirectOnlyCommand and BenchmarkableCommand.  Both of these classes are utility interfaces from `command`.  DirectOnlyCommand makes sure that the bot has been mentioned in the message before allowing a command to execute.  BenchmarkableCommand makes it so that if the word benchmark appears in the message, the bot will keep track of how long the action took to complete.  You should use these whenever appropriate in your own commands.  If you don't want to use either of them, just extend `command.Command`.

```python
    def matches(self, message):
        # match objects have a boolean value, so we can just return
        return re.search(r'\bping\b', message.content, re.IGNORECASE)
```

This is the matches method.  `r\bping\b` searches for the full word "ping" anywhere in `message.content`.  If it finds a match, it returns a `MatchObject` which will be interpreted as `True` and if doesn't find a match it will return `None` which will be interpeted as false.  Regular expressions are a good way to quickly match the message content. [RegExr](https://regexr.com/) to test your regexes and to learn what other kinds of cool things you can do with them.

```python
    def action(self, message, send_func):
        yield from send_func(message.channel, "PONG.")
```

As talked about before, this is using the `send_func` function to respond to the message in the same channel.  The `yield from` syntax may be unfamiliar to you, but this is just due to using some `asyncio` stuff in the discord library.

## Hooking Your Command Into IdeaBot ##

When you write your command, save it in its own file in the commands directory.  Unfortunately it's not as simple as just writing a command; you still have to tell the bot that it exists for it to use it.  Fortunately all you need to do is write 2 lines to do this!

In `main.py` there are 2 additions you need to make to get the bot to use your command:

* At the top of the file add the line `from commands import <your_command>` where <your_command> is the name of the file you wrote your command in.
* At the bottom, in the `if __name__ == '__main__':` block, add the line bot.register_command(<your_command>.<YourCommand>(user=user_func))` where your_command is the name of the import and YourCommand is the name of the class in the file you wrote.  If you didn't extend DirectOnlyCommand, you don't even need to include the user param!

After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure you command works the way you want it to before sending a pull request.

## Advanced Commanding ##

TODO (14flash): Write more documentation on other ways to extend Command and how to write utility classes like DirectOnlyCommand.  This will assume a much higher level of Python, maybe it should be a separate page?