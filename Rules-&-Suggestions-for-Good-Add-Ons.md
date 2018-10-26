This page is intended for people who want to help expand Idea by giving it more things to do.

# Rules #
In case these rules are ever out of date, trust Idea. Idea has the most up to date rule-set, so follow those.

Some of these may seem like they're out of left field, but they are what Idea checks for when importing new add-ons.

**1. Use relative file paths.** I know that'll probably sound like a no-brainer to some people, but the amount of issues this can cause is astounding. Nothing should ever start with `C:` or `/`.

**2. Do not override function wrappers.** Methods like `_matches()` and `_action()` should not be declared in an add-on that is being loaded by Idea. If you must override either of those methods, declare them in a separate class that Idea won't load and then make your main add-on a subclass.

**3. Always override methods.** Methods necessary for a regular add-on to function (eg `action()`) should be defined. Ignore this for Dummy add-ons.

**4. Do not use custom file loading systems.** Use python's built-in `open()` or use Idea's built-in `dataloader` library, but do not use anything else to open files. This is mainly to protect Idea from unwanted file access.

# Suggestions #
Some good ideas for Idea add-ons.

* **Write help strings.** Not only do help strings help you understand what you coded, they also help users understand how to use your add-on.

* **Build modularity.** Think small. Build little add-ons that can function on their own, but when combined they blow everyone's socks off.

* **Never fail to be thoughtful.** Idea may be a bot, but the people writing Idea aren't. Make sure your add-on is well thought out and documented so you'll understand what you did when you wake up tomorrow. It'll help when maintaining your add-on in the future.