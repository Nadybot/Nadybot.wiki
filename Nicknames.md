# Nicknames

## What are nicknames?

Nicknames were introduced in Nadybot 6.1.1 and they can be set by anyone with the required rights to run the `!nick`-command. They will be displayed in various places instead of the main's name or the character's name, mainly in the `!online`-list, but you can also configure your routed messages to display them instead.

## Allowed names

Nicknames are allowed to be up to 25 characters long and (currently) not limited to any set of characters. So your nickname can be `]Nady[` if you feel like it. Watch out though, because the nickname will be displayed as is, without capitalization of the first letter. So `nady` could be a poor choice, `the Count` maybe not…

> **Note:** Nicknames have to be unique in the database, so if you share your database with multiple bots, they will also share nicknames.

## Setting / Unsetting a nickname

Use `!nick set <nickname>` to set a nickname, `!nick del` to delete it and `!nick` to display your current nickname. It's (currently) not possible to see someone else's nickname, other than running a `!whois <name>` on them.

## Scope

Nicknames are for displaying only. You cannot use the nickname as a command target or anything. So `!whois <nickname>` won't work, you have to use a character name.

## Configuring the display

In order to distinguish nicknames from regular names, they are, by default, displayed in italic. But you are completely free to change the way they are displayed. Use `!settings change nick_format` to see some suggestions and an exhaustive explanation of the format used to define the display:

![example formats](img/nick-format.png)

The `!online`-list will change depending on the configuration:

![online list without nick](img/online-main.png)
![online list with nick](img/online-nick.png)

Because nicknames can also be identical to existing character names, it's highly advised to somehow make it clear that `Piggy` is a nickname and not an actual main. When sorting the `!online`-list, main characters and nicknames will be mixed, so if the main's name is `Zeta` and the nick is `Alpha`, then it will be sorted as `Alpha`, not `Zeta`

Nicknames can also be used in join/leave and logon/logoff-messages as well as the Alt-list. Since the alt-list is a link, styling like italic or colors won't work:

![altlist with nickname](img/nick-altlist.png)

Since all 4 messages provide the nickname as `{nick}` (name only, no styling) and `{c-nick}`, you can pick one of the styles that will also display the nickname. To be on the absolute safe side, prefixing nicknames with an asterisk (`*`) character should be unambiguous.

## Routing messages

Nicks are also supported in routed messages. Routed messages are messages that are being routed from one source to another, e.g. from the Org channel to the private channel, but also to and from the relay(s).

By default, routed messages will *always* display the name of the **sender** of the message, but since the introduction of nicknames, you are also free to configure this with `!settings change routed_sender_format`:

![example values for routed_sender_format](img/routed_sender_format.png)

The default being the first, so the nickname is never shown in routed messages. Keep in mind, that you can also add arbitrary characters to this template as well, so `{?nick:*{nick}}{!nick:{char}}` is perfectly fine. Colours are heavily discouraged, because they will cause problems in old routing protocols.

Notice that even though the sender name changes, the reply-links will still work and send the reply to `{char}`, no matter what's being displayed.

![Routed name example](img/routed-name-example.png)

Clicking any of the 3 link-variants `Pigtail`, `Piggy`, or `Piggy (Pigtail)` will open a chat with Pigtail.

> **Note:** You don't even have to use the nickname, you can  also use the main's name with `{main}` in the templates if you prefer that or don't want to allow setting arbitrary nicknames.

> **Tip:** You can also set a nick for your bot with `!runas <botname> nick set Bot`, so routed messages from your bot are shorter
