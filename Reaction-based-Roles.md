**This page is designed to inform users. This should not be taken as official documentation, since it only provides a surface explanation of the feature.**

# Assigning Roles Through Reactions #
This has been implemented for a general case, with a more concrete implementation for choosing colour roles, for your convenience.

## Colour Roles ##
Once the message is created, this is completely reaction-based. To get there, it's just one command.

To have Idea add a colour role to you, react to Idea's colour role message with the appropriate reaction.

To make Idea create a colour role message, use `@<Idea's Username> create colour role message` in the channel that you want it in.

Use `@<Idea's Username> delete colour roles` until Idea removes all of it's colour roles before you create another colour role message.

Note: Idea must have the appropriate permissions to create roles, add roles, remove roles, send messages and add reactions in order for this command to work properly and predictably.

## General Role Management ##
Once the message is create, this is completely reaction-based.

To create a message that Idea can interpret properly, it must be formatted as follows:
```
<emoji ID> : <role ID>
<emoji ID> : <role ID>
...
```
surrounded by ` ``` ` (one at the beginning, one at the end).
Once the message is sent, activate it by reacting with the `rolemessagecreate` emoji (probably a power button or something similar).

Once the message is created, you can go ahead and edit the messsage to make it look nicer (probably by removing 100% of the content in the message and replacing it with something that is actually user-readable).



### *Notes:* ###

*- To find an emoji's ID, send a message with ` ID ` in it, and then react with the emoji you want identified (permissions permitting).*

*- To find the ID of a role, find the ID beside the role you want in the list Idea replies with when you send `@<Idea's Username> roles ID` (permissions permitting).*