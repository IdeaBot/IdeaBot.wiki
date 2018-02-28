**This page is designed to inform users. This should not be taken as official documentation, since it only provides a surface explanation of the feature.**


# Voting #
There are two types of voting: advanced voting and simple voting. Advanced voting is much more complicated than simple voting (hence their names).

## Simple Vote ##
Simple voting is completely reaction-based, that means there aren't any commands. Every message that the bot can see can be voted on. 

Simple voting involves three emojis - an up vote (or yes vote) emoji, a down vote emoji and a tally votes emoji. 

Each emoji does what it suggests: up vote and down vote add or subtract one vote, respectively, to the tally. Reacting with the tally votes command makes Idea send a message with the result, in the form of an integer.

## Advanced Vote ##
Advanced voting involves reactions and commands to work. The actual process of voting in a poll only involves reactions to make it easier for anyone to vote.

### Voting ###
Voting in a poll is completely reaction-based. To let Idea know you want to vote in a poll, react to the (fancy-looking) message Idea sent saying voting for that poll has started. Idea will then direct message you the poll.

To vote, react with the appropriate emoji for the option(s) you want to choose. For Single Transferable Vote (STV) polls, the choice corresponds to the order you create the reactions in (ie the first reaction you add is your first choice). There is no way to take a vote back once you've made it, so choose carefully.

### Starting a Poll ###
This command requires permission by default. If you don't know much about this command, you most likely don't have permissions to use it.



Use `start vote` to start a vote. You must also mention Idea (@Idea) in this message.

Add `name "<name>"` (quotes required) to change the name from the default one. Any character except for `"` can be part of `<name>`

Add `mode <mode>` to change the mode from the default one. Valid options for `<mode>` include STV and FPTP

Add `options "<option1>" "<option2>"[...]"<optionN>"` (quotes required) to change the options from the default ones. Any character except for `"` can be part of `<option#>`

Add `transferables <integer>` to a poll with the mode set as STV to change the amount of choices (votes) someone can have.

Add `-v` for some (verbose) debug stuff.

Idea will respond with a pretty message about the poll. Use this message to confirm everything you wanted was registered and to vote in the poll you just created!

### Ending a Poll ###
This command requires permission by default. If you don't know much about this command, you most likely don't have permissions to use it.



Use `end <poll_name> vote` to end a vote. You must also mention Idea (@Idea) in this message.

Idea will respond with a pretty message about the poll results. Polls are ***deleted*** when they end, so you will no longer be able to add or change to the poll's votes.