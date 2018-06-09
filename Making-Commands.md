# Making Commands #

This page is intended for people who want to help expand IdeaBot by giving it more things to react to.  It assumes you have a basic understanding of Python.

## The Command Interace ##

There is Command interface (located in commands/command.py if your curious) that you need to implement for the bot to recognize your command.  There are two methods you need to write in your command: matches and action.

`matches(self, message)` should return `True` when the message should be responded to by the bot.  Note that `message` is a `discord.Message` object, so to get the text of the message, you'll have to do `message.content`.  Also note that regex `MatchObject`s have boolean values, so you can return the result of `re.search`.

`action(self, message, send_func)` should do whatever you want the bot to do when responding to your command.  You can assume that `message` already passed the `matches` method you wrote, so you don't have to do validation on it.  `send_func` is a `discord.Client::send_message` function.  Call it like `yield from send_func(message.channel, "<Your text here>")`.

## A Simple Example ##

This is the Ping Command (located in commands/ping.py)

```python
from libs import command
import re

class Command(command.DirectOnlyCommand, command.BenchmarkableCommand):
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
from libs import command
import re
```

The `command` import has the Command interface class as well as some utility interfaces that can mix in extra functionality to your commands.  The `re` import is the regular expression library, which this command uses to match the message.

```python
class Command(command.DirectOnlyCommand, command.BenchmarkableCommand):
```

This is declaring the Command class and extending two classes: DirectOnlyCommand and BenchmarkableCommand.  Both of these classes are utility interfaces from `command`.  DirectOnlyCommand makes sure that the bot has been mentioned in the message before allowing a command to execute.  BenchmarkableCommand makes it so that if the word benchmark appears in the message, the bot will keep track of how long the action took to complete.  You should use these whenever appropriate in your own commands.  If you don't want to use either of them, just extend `command.Command`.

You can declare other classes in the same file as your command, but the Command class must be declared. IdeaBot calls the each `Command` class while loading each command, so the loading of your command will fail if a `Command` class does not exist in your Python file.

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

## Loading Commands into IdeaBot##

IdeaBot automatically loads all commands placed directly in `/commands/` or `/commands/*/` (ie one folder deep). When you write your command, save it in its own file in the commands directory.  
After this, you're ready to test.  There are instructions on how to start the bot in the Home wiki page.  Make sure you command works the way you want it to before sending a pull request.

## Utility Interfaces ##

### Benchmarking ###
Extending `BenchmarkableCommand` allows the user to benchmark the execution time required by your command when they have "benchmark" in them

### Mention required ###
Extending `DirectOnlyCommand` will make your command require a ping directed at Idea (@Idea) to match it.

### Private Messaging ###
Extending `PrivateCommand` will make your command require to be sent in a Private Message to Idea to match it.

### Accessing bot variables ###
Extending `AdminCommand` will make your command's `action` method be called with an extra parameter, the bot's namespace (this is the `self` namespace of the bot class). Your command's action command must be able to accept the bot variable, like this:
```python
def action(self, message, send_func, client):
    # whatever you want it to do
    pass
```

### Watched messages ###
Extending `WatchCommand` will give you access to the `self.always_watch_messages` list, which contains all the messages the bot will always watch. Add a command to the list to make sure the bot won't forget about the message when it hits it's memory quota for messages.

### Global-esque commands ###
Extending `Multi` will give you access to variables shared by other commands contained in the same folder through the `self.public_namespace` command.

### Useless? ###
Extending `Dummy` will make your command do nothing. Both `matches` and `action` won't be called. This is useful in conjunction with `Multi` to set up variables for other commands in the same folder.

### Config ###
Extending `Config` will give your command access to your configuration file for the command, as set by `<your command name>config=<your command's configuration's name>.config` in `/data/config.config`. The configuration file is a `dataloader.datafile` assigned to `self.config`.


## Advanced Commanding ##

TODO (14flash): Write more documentation on other ways to extend Command and how to write utility classes like DirectOnlyCommand.  This will assume a much higher level of Python, maybe it should be a separate page?