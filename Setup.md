# Setup #
A quick start guide to Idea

## Setting Permissions ##
Permissions are completely independent of server roles. Instead, **permissions can be set to a specific user with**

```@<Idea mention> command perms -> <command name> @<User mention>``` 

for commands and

```@<Idea mention> reaction perms -> <reaction-command name> @<User mention>```

for reaction commands.

You'll probably want to setup permissions so nobody else can change permissions. To do that, do

```@<Idea mention> command perms -> perms_setter @<yourself>``` where @\<yourself\> is a mention of yourself

*NOTE:* The command for setting permissions is called `perms_setter`

If you spelled everything right, Idea will respond confirming that it set the permissions.

## Setting Emojis ##
Reaction commands are activated by reacting to a message with a specific emoji. While certain reaction commands have pre-configured reactions, most require someone to set up the emojis before Idea will recognise their meaning.

**To link an emoji to an action, use**

```@<Idea mention> emoji -> <reaction-command name>```

Idea will then respond with a message asking for the emoji to link.

*NOTE:* Using custom emojis is recommended for reaction-commands. Regular emojis will also work, but are not recommended.

*NOTE2:* The command for setting up emojis is called `emoji_starter`. You'll probably want to setup permissions on that so only certain people can change reaction emojis.

## News and Updates ##
To get updates about Idea development (release notes, updates, new features, etc.), add a channel to the `Idea Announcements` pipe (make sure Idea has permission to send messages in that channel). As Idea development transitions to a more frequent update schedule, new features and bug fixes will be announced through the pipe.

**To get IdeaBot announcements, use**

```@<Idea mention> add <channel> to pipe "Idea Announcements" ```

Bigger updates will also be announced through the `Idea Broadcasts` pipe.

```@<Idea mention> add <channel> to pipe "Idea Broadcasts" ```