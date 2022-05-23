# Discord integration

Nadybot can interact with Discord in 2 ways:

* Send notifications into a configured channel
* Relay messages and commands between a Discord channel and any other channel of the bot.

Both require a working and registered bot in Discord and an authentication token. For relaying, you also need a permanent connection to the discord gateway which is provided by the `DISCORD_GATEWAY_MODULE`.

## Acquiring a token for your Discord bot

In order to interact with Discord, you will need a bot account to communicate and log in.

To create one, follow the following steps:

1. Go to the [Discord developer application page](https://discord.com/developers/applications) and login if you haven't already.

2. Click the blue "New Application" button in the top right corner and give it a fancy name (by default this will match the name in Discord later)<br/>
![Tabs](img/tabs.png)

3. Click "Bot" in the tab to the left and then "Add Bot" to the right. Confirm the selection.

4. (Optional) Upload a fancy avatar or change the nickname of the bot.

5. Scroll down to "Authorization Flow" and **uncheck** "PUBLIC BOT"
![Private](img/public-off.png)

6. Scroll down to "Privileged Gateway Intents" and activate "SERVER MEMBERS INTENT" and "MESSAGE CONTENT INTENT"<br/>
![Intents](img/intents.png)

7. Click "Copy" on the "Token" section to get it into your clipboard.<br/>
![Copy Token](img/copy-token.png)

8. Configure your bot to use the token with `!settings save discord_bot_token your_copied_token`<br/>
It will instantly try and validate if this is a valid token.

9. Go to the "OAuth2" tab, then the "URL Generator" sub-tab to the left and tick the boxes with "bot", and "applications.commands", select "Administrator" in the Bot Permissions below, then hit the "Copy" button<br/>
![Invite URL](img/invite-url.png)

10. Paste it in a new browser tab and select your Org's Discord server (you will need Admin permissions there). Click "Authorize" and you're done.<br/>
![Invite Page](img/invite-page.png)

11. Turn on your Discord module with<br/>
`!config mod DISCORD_GATEWAY_MODULE enable all`

The token you copied will be used to log in as the bot. If you watch your bot's log, it should now show you that the Gateway module logs into the gateway and starts receiving events.

## Letting the bot manage invites

Starting with version 6.0.2, Nadybot supports that the bot creates and tracks Discord invites. This allows the bot to connect the Discord-user and the Anarchy-Online user automatically.

The setting "Rename the Discord name to match the AO name for registered users" is pre-set to `{name}` which will make sure, whenever someone joins the Discord by invitation from the bot, their Discord-name will be changed to their main character name on Anarchy Online and they will have the same access level when executing bot-commands.

To receive an invitation to the Discord-server, all members have to do is say `!discord join` and click on the given link. If you don't want all members of the bot to be able to receive an invite, make sure you set the correct access-level for this command.

### Automatically assign Discord roles

The bot can also automatically assign Discord roles when someone joins on a bot's invitation. Set "ID of the Discord role to automatically assign to registered users" to the id of the role on discord you want everyone to receive. You can also use a colon-separated list of roles, if you want to assign multiple roles. The role-IDs can be found on the server preferences:

![Role Ids](img/role-id.png)

## Message relaying

Once you have your Discord access token setup, it is time to set up the routing for your channels.

`!route list src` should show you all the discord channels of your server. If you want to relay messages to and from any of these, you can use:

* `!route add discordpriv(relay test) <-> aoorg`

to set up message routing between your discord channel "relay test" and your org chat. See [Message Routing](Routing) for more information on setting this up, like only routing when messages have a prefix, etc.

### Discord channels with emojis

Because discord channels can contain emojis, which Anarchy Online cannot display properly, routing to and from such a channel is different, because you can't just copy & paste its name.

Discord channels with special characters in their name also list their channel ID in the source/destination list:

`discordpriv(🥳-party-channel) or discordpriv(885469241694912522)`

Just use the latter version for setting up routes or configuring colors:

`!route add tradebot(*) -> discordpriv(885469241694912522) remove-popups(remove-links=true)`

For this, you need to be connected to the Discord via the gateway module. Just run `!discord notify` and pick a channel. Done.

## Relaying voice-channel join/leave messages

All Discord voice-channels are prefixed with a `< ` in the routing-source list. If you want to see join/leave messages from all voice-channels in your org-chat, do a `!route add discordpriv(<*) -> aoorg`

## Calling bot commands

By default, Nadybot does not allow executing commands via discord channels - only via direct messages.

On Nadybot 6, you need to create a command mapping to a permission set. Assuming you want to use the "priv" permission set, do `!cmdmap create discordpriv(*) priv`. If you only want to execute commands in one or more channels, use `!cmdmap create discordpriv(<channel name or id>) priv`

In order to call any commands with an accesslevel other than "all" on the bot from Discord, you must "link" a Discord user and an AO bot user. This works by requesting to be linked to an AO user from Discord and accepting the link on AO-side.

You do this by sending a `!extauth request Nadyita` from Discord to the bot **in a direct message** if you want to link your current Discord user to the AO character "Nadyita". Obviously, change "Nadyita" to whatever your AO character is.

Your AO character should have received a message from the bot to either accept or reject the link. Keep in mind that linking these will grant your Discord user essentially the same rights as your AO user. Once connected, you can use commands prefixed by whatever prefix you set from the Discord channel you relay into or with private messages.

### Slash-commands

Starting with Nadybot 6.0.3, we support Discord slash-commands. The number of commands is limited to 100, so only a small amount is initially exposed.

* To list all exposed the slash-commands, use `!discord slash`
* To expose one or more commands, use `!discord slash add <command1> <command2> …`

Once you've added all command you need, you can use these commands on Discord with `/whois Nady` and so on.

There are 3 operation modes for slash-commands to choose from (`!settings change discord_slash_commands`):

1. **Disabled** - no commands will be registered and the bot will totally ignore any request
2. **Treat them like regular commands** - Slash-commands usually don't create a visible message to anyone but the person who called them. Using this option, the command itself will be routed to the bot as if it was entered as `!whois Nady` and the reply shown to everyone on Discord and also routed to the bot.
3. **Make request and reply private** (default) - The bot will process slash-commands, but the request and reply will only be shown to the person sending the command.

A further limitation is that a bot can only register 200 commands within one day. Constantly enabling and disabling the slash-commands will (de-)register them

## FAQ

### Some people are shown by name, some by name#1234. Why?

If you changed your nickname on the server, it's send with every message to the bot and if it's found, it will be used. Those with name#1234 just didn't (have to) change their username.
It's always preferable to have as many people link their Discord-user to their AO main, so this name will be shown.

### I always get "access denied" when executing commands

Make sure you connected your Discord user and your Anarchy Online chars with `!extauth request <your currently online char>` from Discord.

### I cannot execute any commands on Discord, the bot doesn't do anything

See [Calling Bot commands](#calling-bot-commands) for information how to enable processing of bot-commands on one or more channels

### I enabled Slash-commands, but none of them show up

There are 2 possible errors:

1. You don't have slash-command enabled in your client. Go into your clients' settings, choose "Text & Images" on the left and enable "Use slash commands"
2. Your bot wasn't invited with the applications.commands scope. This is very likely, because we did not advertise this before, nor did the option exist back then.
   1. Go to [the Discord Developer page](https://discord.com/developers/applications) and log in
   2. Choose your bot application
   3. Go to the "OAuth2" tab, then the "URL Generator" sub-tab to the left and tick the boxes with "**bot**", and "**applications.commands**", select "**Administrator**" in the Bot Permissions below, then hit the "Copy" button
   4. Paste this into a new browser tab and select your Org's Discord server (you will need Admin permissions there). Click "Authorize" and you're done.

### I enabled Slash-commands, but when I select one, nothing happens

There are 3 things to check:

1. Make sure that the `discord(interaction_create)` event is enabled in `DISCORD_GATEWAY_MODULE`
2. Make sure you enabled command-processing on the channel with `!cmdmap` (see [above](#calling-bot-commands))
3. Your internet connection from the bot to Discord could have too much latency. The bot has to reply within 3s to a slash command.

### The bot executes commands in any Discord channel. How do I limit that?

The `!cmdmap`-command can be used to limit this. Remove the one mapping `discordpriv(*)` and then run `!cmdmap add discordpriv(my channel name) priv` (or `!cmdmap discordpriv(my channel id) priv` if the channel-name is not readable on AO)
