# The HIGHNET_MODULE

## What is Highnet?

Highnet is a network between all Nadybots that acts a lot like Darknet/Lightnet, except that it uses the org- and raid-bots to distribute messages, instead of tells.
Much like Darknet, Highnet has a set of "channels" that the bot can subscribe to and much like Darknet, you can only send messages to channels, you are receiving messages for.

The difference is, that you don't subscribe or unsubscribe to channels, but you route them, or not, or you block them, or not. More about this later. The other difference is that messages are not sent/received via tells, but via network packets to our server, so Highnet isn't prone to the Anarchy Online rate-limit for sending or receiving data. Displaying the messages, of course, falls under the rate limit of the channel we display them on.

Highnet does not employ a central instance to filter messages. Instead, our approach allows each bot to autonomously determine whom to block or allow, be it an individual, a channel, or a dimension. Chit-chat is not discouraged, nor is it prohibited. We want you to enjoy your experience on Highnet.

## Routing Highnet

Highnet messages come as routing-sources:

* highnet(chat)
* highnet(pvm)
* highnet(pvp)
* […]
* highnet(rp)

and as an additional routing destination (just "highnet")

Routing `highnet(chat) -> aoorg` will display every message sent on the chat-channel to your org-channel. Messages are rate-limited to avoid killing your communication, but they could slow it down nevertheless.

Routing `aoorg -> highnet(chat)` will automatically route every communication of your org-chat to the Highnet-chat-channel - clearly something you don't want. Instead, you can use the special `highnet` routing destination, which will only route messages to Highnet, if they start with `@<channel>`.

## How to setup Highnet

Highnet is setup by default for all new Nadybots and those that automatically accept new features. Those that don't need to do a `!config mod HIGHNET_MODULE enable all`. If you wanna be 100% sure, you can also do a `!highnet reset`, which will reset all Highnet-routes and configs to their default. Check that it's working with `!highnet`. You should see something like

> Connected to the following Highnet channels: PVM, PVP, Chat, RP, WTS, WTB and FFA with XXX clients attached \[instructions]

If you get an error-message, it will tell you what the issue is.

By default, for org-bots, the org-chat and web-chat are setup to receive all Highnet channels and to reply to them via `@<channel> <message>` (`@chat Hello world!`). For non-org-bots, it's the private channel and the web-chat.

To read Nadybot-messages from a specific channel, you can route `highnet(<channel>)` into your channel of choice and then route that channel back to just `highnet`, so you only route prefixed messages.

## Talking on Highnet

To talk on Highnet, most people will just use `@<channel> <message>`, e.g. `@chat Yay!`. To make it even easier, you can leave out the parts of the channel-name that aren't necessary to make it unique:

* `@c` -> chat
* `@f` -> ffa
* `@r` -> rp

You can change the default prefix of `@` with `!settings change highnet_prefix` and choose a predefined one, or set a custom one yourself. If you're trying to talk to an unknown channel, your message won't be routed, and you won't see any error-message whatsoever. So you can still do `@nady How are you?`, without Highnet interfering.

## Blocking players

Contrary to Darknet, Highnet is completely unmoderated by choice. Instead, the bots can block messages by

* Sender
* Bot used to send the message
* Dimension
* Channel

You can create temporary (up to 24h), or permanent blocks. But think twice about blocking someone too fast, because due to the nature of Highnet not requiring an Anarchy-Online-account, it's theoretically possible to impersonate someone else and spread lies on behalf of them.

Every message that's routed via Highnet gets a link with a popup that allows blocking messages temporarily and permanently by the abovementioned criteria. If you need further documentation on how to add a filter/block, use `!help highnet`.

## Ratelimits

On Highnet, there is a rate-limit on the Highway-server that limits inbound messages from a single connection, and a routing rate-limit to these messages on each Nadybot. This ensures that a person spamming hundreds of messages will neither fill the bots' inbounce-traffic, nor their org-channels. Spamming is pointless. And bad behaviour anyway.

## Discord + Highnet = ♥

Of course you can also route Highnet-messages directly into Discord-channels. Given that you have a dedicated channel `#pvm` on Discord, you could actually do a proper two-way routing: `!route add highnet(pvm) <-> discordpriv(pvm)`. That's it, you're all set.
