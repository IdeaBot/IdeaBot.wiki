This is up to date with the most recent release, but more detailed. Most recent release is: _v0.1.5_

### This is for users, not the bot maintainer ###
Technically and ideally, Idea has no commands. The intent of the message interpretation system is to allow users to use regular sentences to get the bot to do things, instead of using commands. Of course, currently that isn't really the case, so talking to the bot isn't as intuitive as it could be.

# Using Idea # 
## Getting Idea To Listen ##
Idea will always respond when you ping (@<Idea's Username>) it. This is hard-coded and will always work - if Idea doesn't understand you it will tell you that instead of ignoring you. In order for Idea to do any operation (command), you must ping Idea in the same message as said command.

## Whats ##
1.21 jigawhats

### Converting Times ### 
This is perhaps the most intuitive operation Idea can do right now. In order to convert a timezone, you must send something along the lines of `@<Idea's Username> What's <time> <timezone> in <new timezone>`. This accepts both 12-hour and 24-hour time formats, but will always respond in 24-hour time.

### Getting Your Discord User ID ###
Even though your User ID is mainly a big integer that Discord uses on their back-end, this is also useful if you don't have Developer mode enabled in the Discord app. To get Idea to give you your user ID, type send something like `@<Idea's Username> What's my ID?`.

## Pin ##
Pin pon. Oh no wait, that's not right.

### Pinning a Message ###
A workaround to not give people the ability to delete messages on the server, while still allowing people to pin messages. To get Idea to pin a message, react to the message you want pinned with the pin emoji 📌.

## ToDo List ##
Why do things when you can just add them to a ToDo list for later on?

### Add ###
To add to your personal to do list, send `@<Idea's Username> todo <thing to add to to do list>`

### Remove ###
To remove from your personal to do list, send `@<Idea's Username> todo remove <number>`, where `<number>` is the item's number on the list that you want removed.

### View ### 
To view your personal list, send `@<Idea's Username> todo`.
Idea will always send this to you in a private message, unless you add `-p` to the end.

## Snark ##
Insults are always necessary

### Snark ###
Figure it out yourself, I've already said it twice now. This randomly chooses a message from a list of them, which are stored in a file

### List ###
This will list everything Idea has in said list of snarky comments that are stored in a file. This can be activated by having `list` in the same message that you activate snark with

## Reddit Watchlist ##
Because Reddit is too painful to not automate

### Adding to Watchlist ###
This will try to add a url to the watchlist for the reddit scraper. If successful, notifications about activity on that thread will be announced along with everything else. Do this by sending something like ```@<Idea's Username> add `<url>` to watchlist```. Note the usage of the tack (``` ` ```), as it is required.

## Ping ##
Pong!

### Ping ###
This responds with "PONG.". Because the developer in charge of refactoring thought it'd be funnier than doing nothing. This can be done by sending something like `@<Idea's Username> ping`

## Benchmark ##
My bench is so marked its just a pile of woodchips

### Benchmark ###
This counts the time, in seconds, that it took to do whatever else you wanted it to do. It will send another message after the operation is complete saying the time, in seconds, that the operation took. This can be done by sending something like `@<Idea's Username> benchmark <operation>`.  Benchmarking only works with a few operations now, mainly `ping` and `execute`.

## Feature List/Request ##
Somebody requested a feature to reqeust features.

### Feature List/Request ###
This responds with the forum thread and Google Doc where we're collecting feature requests so that you can add your own ideas to them.  This can be called with `@Idea feature list` or `@Idea feature request`.

# Passive Features #
Idea may or may not respond to these, and they don't require you to ping Idea to activate.

## Blame Josh ##
JK we love you JoshJammer <3

### Blaming Josh ###
Idea will respond with a link to the (edited) screenshot which contains Blame Josh <shrug thingy>. This can be caused by saying something along the lines of `blame josh`

## Potatoes ##
PotatOS is best OS, even better than Linux

### Potato Emoji ###
Idea will react to any post containing `forum post` with a potato. Don't ask, just accept.

# Outro #
The bot does have other features, like scraping and sending messages related to Twitter, Reddit and Proboards (Freeforums). Those aren't really features for users, so they aren't explained here. Further information will be available about the general feature set in Current Features. There is also another command, probably the least intuitive of the bunch, which is locked down to only allow people with the correct permissions to activate it. It is designed as a debug and admin tool, and will be explained further in Advanced Usage.