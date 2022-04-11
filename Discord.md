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

9. Go to the "OAuth2" tab, then the "URL Generator" sub-tab to the left and tick the box with "Bot", select "Administrator" in the new box below, then hit the "Copy" button<br/>
![Invite URL](img/invite-url.png)

10. Paste it in a new browser tab and select your Org's Discord server (you will need Admin permissions there). Click "Authorize" and you're done.<br/>
![Invite Page](img/invite-page.png)

11. Turn on your Discord module with<br/>
`!config mod DISCORD_GATEWAY_MODULE enable all`

The token you copied will be used to log in as the bot. If you watch your bot's log, it should now show you that the Gateway module logs into the gateway and starts receiving events.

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

## Configuring notifications

While message routing hasn't been rolled out to all of the bot, you can specify a channel for receiving notifications.

In order to set this channel, you can either do it manually or use a channel picker.

### Manual way

First of all, enable the Developer Mode in Discord, so you are able to copy & paste channel IDs, which is needed now.

Go to your user settings, choose "Appearance" and scroll all the way down to Developer mode

![Developer Mode](img/developer_mode.png)

Activate it and leave user configuration. From now on, when right clicking on any Discord channel, you get the choice to "Copy ID".

Get the channel id of the channel you want your bot to send notifications into and save it with `!settings save discord_notify_channel your_copied_channel_id`

This, again, will be validated immediately. If your Discord bot does not have access to the channel, you should see an error message, disallowing you to pick that channel.

### Easy way

For this, you need to be connected to the Discord via the gateway module. Just run `!discord notify` and pick a channel. Done.

## Calling bot commands

By default, Nadybot does not allow executing commands via discord channels - only via direct messages.

On Nadybot 5, you need to enable command execution by doing `!settings save discord_process_commands 1`, which will enable command processing on all channels. If you want to limit this, do `!settings save discord_process_commands_only_in <channel id>`. See above how to get a channel's ID.

On Nadybot 6, you need to create a command mapping to a permission set. Assuming you want to use the "priv" permission set, do `!cmdmap create discordpriv(*) priv`. If you only want to execute commands in one or more channels, use `!cmdmap create discordpriv(<channel name or id>) priv`

In order to call any commands with an accesslevel other than "all" on the bot from Discord, you must "link" a Discord user and an AO bot user. This works by requesting to be linked to an AO user from Discord and accepting the link on AO-side.

You do this by sending a `!extauth request Nadyita` from Discord to the bot **in a direct message** if you want to link your current Discord user to the AO character "Nadyita". Obviously, change "Nadyita" to whatever your AO character is.

Your AO character should have received a message from the bot to either accept or reject the link. Keep in mind that linking these will grant your Discord user essentially the same rights as your AO user. Once connected, you can use commands prefixed by whatever prefix you set from the Discord channel you relay into or with private messages.
