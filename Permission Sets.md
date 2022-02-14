# Permission sets

> Nadybot6 or newer only

Permission sets group together which commands are enabled/disabled in that set and which access level is required to execute each one of them.
A permission set always has a name, and a short letter (which is used, for example, in the `!config <module name>` page to better spot, in which set it's enabled and disabled)

## Command sources

Although command sources could very well require a wiki page of their own, they are only useful in conjunction with a permission set. Command sources are the sources that *can* be used to send a command to a bot. Among these are the org channel, tells, private channel messages, discord messages, and the console.
Command sources have the same naming as Routing sources (see [Routing](Routing.md)). You can see a list of available command sources with `!cmdmap list src`. Much like message routing, command sources can have wildcards (`aotell(*)` or `aopriv(*)`), which means that you can allow/disallow command execution not only generically for all tells or private channel messages, but more specifically for tells from a person or commands in a specific private channel.
So much for command sources.

## The default

By default, there are 3 permission sets:

- guild (G)
- msg (T)
- priv (P)

All of these default permission sets allow executing all commands, and all the commands require the same access level on the different permission sets. So the `raid start` command requires the same access level on guild, msg and priv.

By default, these permission sets are already mapped to command sources like this

- guild: `aoorg`
- priv: `aopriv(<yourbot>)` and `web`
- msg: `discordmsg(*)`, `aotell(*)`, `console` and `api`

This means: commands, received via a tell-message in AO, are mapped to the permission set "msg". Whether a particular command can be executed via tell depends on whether the command was enabled in that permission set and if you have the required access level, as defined in that permission set.

> These default permission sets mimick the exact same behavior that Budabot had, which is why they were kept. You're by no way forced to keep them.

## Mapping permission sets

In order to assign a command source to a permission set, you use the `!cmdmap`-command like so:

- `!cmdmap create <source> <permission map>`

To start executing commands on Darknet's private channel, using the "priv" permission set, use `!cmdmap create aopriv(Darknet) priv`. You should not do that, this is just to illustrate, how it works.

Prior to Nadybot 6, you were unable to listen to commands in more than 1 private channel. You can now, but you have to configure it properly. So please pay attention and avoid annoying people by listening to commands on "public" private channels.

## The command-mapping options

Command mappings, not only map a command source to a permission set, they also have some other configuration options:

- Which letter to use as a prefix for a command?
- Is that prefix required, or is everything sent via that command source considered a command?
- Should the bot complain when trying to execute an unknown command?

It might sound like these are rarely changed and have not much use, but that's not true. Especially on Discord, you usually have more than 1 bot, so it's common to either have different command prefixes for each of them, or simply not complain when a command is mistyped.
And also in AO, having more than 1 bot is not too uncommon, so having different prefixes, or - like I said - not complaining about unknown commands, is important.

Also, keep in mind that in direct messages (aotell and discordpriv), you usually don't want to require a prefix, because you usually don't route them (you can, but that's definitely a rare use-case).

## Managing permission sets

The command to interact with permission sets is `!permset`. You can create, change or delete permission sets, but you cannot delete a permission set that is currently assigned to a command source.

If you create a new permission set, it will have the default access level requirements of the bot and all commands enabled. To enable or disable a command and to set its access level requirement for a permission set, you will have to use the `!config` command like so: `!config cmd <command name>`

You can also clone an existing permission set, so your newly created one will start with the same configuration as the old one. Why would you want to do that? You could, for instance, create a specialized one for trusted members of the bot and grant them access to commands, they wouldn't otherwise have, like `!shutdown` and `!restart`.

Let's see how, in an Example:

- `!permset clone msg into vipmsg V` - Clone the existing permission set "msg" into our new "vipmsg"
- `!cmdmap create aotell(Nadyita) vipmsg` - AO-tells from "Nadyita" will be executed with the permission set "vipmsg"
- `!config cmd shutdown admin vipmsg member` - Set the access level to "member"
- `!config cmd restart admin vipmsg member`

From now on, Nadyita only requires access level "member" to shut down or restart the bot via tell. It won't work on org chat or private channel, though. It's maybe an odd example, because you very likely don't want to do something like this, but it shows nicely what *could* be done.

## Simplifying permissions

For 90% of all people, there is no reason to have different access levels for a command, depending on the command source, so why still have 3 permission sets and overcomplicate things? Because people are used to it. If you don't want this, you can simply map all commands to the "msg" permission set, delete the others and rename the "msg" permission set to whatever you like:

- `!cmdmap rem web`
- `!cmdmap create web msg`
- `!cmdmap rem aoorg`
- `!cmdmap create aoorg msg`
- `!cmdmap rem aopriv(<your bot name>)`
- `!cmdmap create aopriv(<your bot name>) msg`
- `!permset rename msg to default`
- `!permset letter default D`
- `!permset del priv`
- `!permset del guild`

Bear in mind that this only works if you execute these commands via tell or console. Otherwise, you'd remove your ability to execute commands in the middle of the change.

## Allowing execution of Discord commands

You might have noticed, that by default, `!cmdmap` says

- `Unmapped command sources: discordpriv(*)`

This is, because by default, Nadybot does **not** allow command execution via Discord when used on a channel (private messages do work). If you've studied these docs carefully, you will already know what to do now:

- `cmdmap create discordpriv(*) priv`

This will allow command execution on all the discord channels. Only want some of them?

- `cmdmap create discordpriv(bot-spam) priv`
- `cmdmap create discordpriv(admins) priv`

You can use either channel names, or -ids, by the way.
