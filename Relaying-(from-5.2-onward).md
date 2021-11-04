# Relays between orgs

***Note: Before reading this, please make sure that you've read about [Routing](Routing). Otherwise, you won't be able to exchange messages!***

In order to relay messages between orgs, you will need 1 bot in each org configured in the same way.

Starting with Nadybot 5.2.0, there are tons of ways to relay messages between orgs. You're usually only limited by what other bots support.

## Quickrelay

For everyone who doesn't want to bother how things work under the hood, I created the `!quickrelay` command. It takes one parameter, the type of relay, and it will spit out the commands to set up the relay and the routing.

Currently, supported are

* `!quickrelay old`<br/>
Using a private channel for the bot-communication and the old Nadybot protocol
* `!quickrelay alliance`<br/>
Using a private channel for the bot-communication and the `agcr` protocol that was provided by the `ALLIANCE_RELAY_MODULE`.
* `!quickrelay nady`<br/>
Using the public websocket server to relay between any number of Nadybots with shared online lists
* `!quickrelay tyr`<br/>
Using your own installation of Tyrence's websocket server. As of now, this provides maximum compatibility with Tyrbots.

Even if you want to set up a more sophisticated relay and/or routing, `!quickrelay` will only print the commands to execute, so you're free to change them or just use them as a reference.

## The relay stack

A minimum relay consists of

1. a **relay transport** and
2. a **relay protocol**.

These are also called layers, building blocks of a stack.

To create such a relay, you use `!relay add <name> <transport> <protocol>`. Nadybot allows you to have any number of relays active simultaneously. Your org can be a member in multiple alliances, or just use different relays depending on the capabilities of the other bots.

Relays also allow any number of extra layers between the transport and the protocol, for example encryption. Some setups even require such extra layers, but this will be explained later.

### Message passing

Every layer of your relay stack has 2 functions: for sending and for receiving, which can also be read as encoding and decoding.

If you send a message to a relay it will traverse the relay stack from the bottom to the top: it will be processed by the relay protocol first, which encodes it into its protocol, then it will pass the extra layers from bottom to top and be encoded by all of them until it finally hits the transport layer which will then encode it by sending it off.

Receiving a message works the other way around: your transport layer receives a package. It decodes it into a string and passes it downwards through all layers, asking them to decode the data until it hits the protocol layer, which decodes the data into the actual event or message and passes it to the message hub for routing.

### Syntax

Much like [Routing modifiers](Routing#route-modifiers), the layers that make up the whole relay stack have the format

* `layername(param1=value1, param2=value2)`

You can have any number of parameters, and you must separate the parameters with a comma from each other. Even if you don't pass parameters to a layer, you still have to add brackets to the layer name like so: `layername()`

The values are typed:

* `int`<br/>
  A number. You are only allowed to use digits, with or without a sign.
* `bool`<br/>
  Allowed values are `true` and `false`
* `string`<br/>
  Anything is allowed, but if your string contains a non-alphanumeric char, you have to enclose it in quotation marks like `"high-octane"`. If you need to put a quotation mark into your string, you have to escape it with a backslash like so: `"8Gsk[l\"E1_"` and if you want to put a backslash in the string, you have to escape that one as well. Like this: `"This\\That"`. This allows the use of any character in a string, which is especially useful for passwords.
* `string[]`<br/>
  Internally known as an array of strings, it just means that you can pass the same parameter multiple times, like so: `highway(room=RoomA, room=RoomB)`.

### The relay transport

A relay transport is the medium via which the actual messages are being sent. In the past, this was either 2 bots sending tells to each other, or multiple bots joining a private channel and talking to each other like that.
Modern bots like Nadybot add a number of other transports on top of that:

* AMQP, which was supported since Nadybot 5.0
* Websockets, which is new in the 5.2.0 release

To see which transports your version supports, use `!relay list transports`. You will get a full list of all the supported transports with a short description about them. Some transports may require parameters. These are explained in the detail link.

The transport is what *limits the speed* of your relay. If sending a package via the transport takes 1s or is rate-limited, then your relay cannot be any faster than this.

### The relay protocol

The relay protocol takes a message sent from your bot and encodes it so that other bots can parse and understand it. In its simplest form (`grc`), this is done by sending a command (`!grc`) followed by the text all other bots in the relay should display. Modern protocols also allow sharing of online lists, and probably even more later.

To get a list of all relay protocols that your Nadybot version supports, use `!relay list protocols`.

The classic relay-protocol that Nadybot talked up until 5.2.0 was called `grcv2`. So if you're unsure what to use, this is probably a very compatible one.

The relay protocol *limits what can be relayed* between your bots. If a protocol doesn't support sharing of online lists, then we cannot do it.

### Other relay layers

There can also be layers between the transport and the protocol. They can alter the protocol's data by wrapping it into a different structure, like encrypting it or chunking it into smaller bits, but they can also be a protocol of its own that is needed for things like websockets.

You can stack **any** number of relay layers on top of each other where it makes sense (yes, you can encrypt 10x if you feel like it), but you have to make sure that every bot on the relay uses the same.
If bot (A) encrypts its data with a different password than bot (B), or if bot (B) encrypts the data 3x and bot (A) only 1x, then they won't be able to talk to each other.

To get a list of all supported relay layers, use

* `!relay list layers`

The relay layers don't limit anything, but you should read their documentation carefully to understand what they do and if you need them.

## Some example relays

Old private channel relays using the private channel "Myrelaybot":

```text
!relay add compat private-channel(channel="Myrelaybot") grcv2()
```

Old tell relay between your bot and one called "Alice":

```text
!relay add compat aotell(bot=Alice) grcv2()
```

Old relay from the `ALLIANCE_RELAY_MODULE`:

```text
!relay add compat private-channel(channel="Myrelaybot") agcr()
```

Old Nadybot relay using AMQP:

```text
!relay add amqp amqp(exchange="alliance", server="127.0.0.1", user="guest", password="guest") grcv2()
```

As you can see, these are all using one transport and one protocol and no layers. So what's the fuzz with layers?

New relay between Nadybots:

```text
!relay add nady websocket(server="wss://ws.nadybot.org")
highway(room="c3071324-b955-4b9c-a5ce-cf29786d7733")
aes-gcm-encryption(password="pdP9smMfqHYOSjYF")
nadynative()
```

Even though this might look overly complicated, it actually scales better, is more robust and allows for sharing online lists on top. So what is this?
Let's analyze the stack.

### The full nadynative stack

Even though you can use the nadynative protocol with any transport, I recommend using only Websockets. The reason is that they are more robust and aren't limited by Funcom rate-limits. Even though private-channels aren't rate-limited per se, large messages take longer to deliver. In general, running `!config` or `!help` will make this limitation very obvious.

While AMQP has been the transport of choice until recently, it does not support proper sharing of online lists, because we are not informed when a bot goes offline. The players on that bot will appear to be online until you restart your bot.

The full nadynative stack looks like this:

* `websocket(server="wss://ws.nadybot.org")`<br/>
We use a public websocket service that I provide for everyone. Data is SSL encrypted, and it has a proper SSL certificate. This Websocket server speaks a protocol called "highway".<br/>
Optionally, you can host a highway server yourself, so it becomes even more secure. Encryption would be superfluous then. Keep in mind that it is not necessary, though, as the public server is kept running reliably and the only risk you have is someone stealing your room name and password.
* `highway(room="c3071324-b955-4b9c-a5ce-cf29786d7733")`<br/>
Rooms in highway are like private channels in Anarchy Online. When you send a message to a room, everyone else in the room gets the message. The highway protocol allows us to join rooms and send messages to rooms. That's why we need to specify room name. For us to be able to send a message into a room, it must be at least 32 characters long. This is one component of making the stack secure.
* `aes-gcm-encryption(password="pdP9smMfqHYOSjYF")`<br/>
Because I run this websocket server, I am able to log all the messages that you send into log files. Although you can generally trust me, not to publish these, you never know if someone has hacked my server. So you better make sure and encrypt your messages before you send them to me. The encryption and decryption is purely client-side, using AES256 bit GCM under the hood. GCM secures the message against tempering and also provides us with a new seed/iv/nonce for every packet. In contrast to the still more common CBC, it's also not vulnerable to padding oracle attack. Everyone must use the same password, otherwise it won't work.
* `nadynative()`<br/>
Finally, the last layer is the nadynative protocol itself. The name was given, because it simply routes all events (and messages are events as well) it receives in the Nadybot native format. It allows full customization up to relaying relayed messages further.<br/><br/>
*Note: If you share online lists with someone on the relay, you need to make sure not to share uers with them via natinative. Otherwise they will show up twice.*

## Manipulating the stack

All relay stacks are manipulated with the `!relay` command.

Just `!relay` will give you a list of currently setup relay stacks and their state:

![Working relay stack](img/relay-stack-1.png)

![Broken relay stack](img/relay-stack-2.png)

So if something isn't working, make sure to check if the command reports the relay as *ready*

You cannot modify a stack, you can only delete it and create a new one. The complexity of this would be way too much to handle properly.

To assist you in deleting and re-creating your stack, there is the `!relay describe <name>` command, which will print the command to enter to create this very stack.

## Relaying online lists only

If you are already in an existing relay-setup and cannot (or don't want to) switch to a more modern setup, you can also use the nadynative protocol in parallel to an already existing relay-setup.

For this to work, setup a new nadynative stack first:

1. Use `!quickrelay nady` to get a good configuration and run the suggested `!relay`-command (not the `!route`-commands) on all bots you want to share the online list with
2. Run the following on all bots that should share online lists:
   1. `!route add aoorg -> relay(nady)` <- this pushes the org online list
   2. `!route add aopriv -> relay(nady)` <- this pushes the guest channel online list. If you don't want to publish it, don't run this!
3. Use `!online all` from now on to see everyone using this relay, or `!setting save online_show_relay 1` to make this the default behavior.

## Relaying non-routable events

Relays are able to relay 2 types of events:

1. Routable events
2. Non-routable (sync) events

Routable events are those that originate in a channel and can thus be routed into another channel. Currently, there's only the `online` event as a routable event and this will probably stay like this for a while.

Non-routable events are basically all the other events. There is a special sub-type, called "sync events" - all of which have a name in the form "sync(*)" - which you can relay via your nadynative relay.

Currently, the only relay protocol supporting these sync events, is the nadynative() protocol. It doesn't matter which transport you're using (private channel, tell, websocket, AMQP), but the protocol on top has to be nadynative.

You can configure your nadynative relays for syncing of events with `!relay config <relay name>`. If your relay is named `nady`, it could look like this:

![!relay config output](img/relay-config.png)

In order to receive sync events from other bots, you have to enable Incoming events of that type. So if you want other bots to be able to send you a tara timer, you have to enable incoming `sync(worldboss)` events.

In order to send sync events, you can either enable these as outgoing on the relay, or prefix the command generating them with `!sync`. If you always want to propagate your tara timers, enable outgoing `sync(worldboss)` events, otherwise, you can also sync them once with e.g. `!sync tara kill`.

> *Note: if you enable incoming events of a certain type, they will be allowed regardless of who sends them over the relay. You cannot choose to only accept `sync(worldboss)` events from a certain bot, you can only limit it to the relay the bot is on.*

If you want one bot to be able to set the (tara) timer and all the other bots should just receive updates to their local (tara) timers, you have to enable incoming `sync(worldboss)` on all your bots except the "master"<sup>[1](#master)</sup> (sender) and very likely outgoing `sync(worldboss)` on your sender. If you then type `!tara kill` on your sender, all the other bots (receivers) will get their tara timers set accordingly.

### Requirements:

In order to relay sync events, there are 3 requirements:

1. You need to have all the bots who want to receive and/or send these events on the same relay.
2. This relay must "speak" the nadynative protocol
3. Everyone who wants to receive events, needs to enable incoming events of that type on the relay.

> *Note: relaying sync events does not need routes, because they are non-routable events. You can setup a nadynative relay for the sole purpose of sharing events, without the need to relay messages or anything else.*

In short: you can create a relay, just to relay events. If you are currently using a relay to communicate with your alliance that is not speaking nadynative, simply set up another one and use it exclusively for event relaying and/or online list sharing.

***

[<a name="master">1</a>]: I do not like to use the terms "master" and "slave" and in this context "sender" and "receiver" are the proper terms to use. Sadly, there are still a lot of people who are having an easier time understanding the "old" words.
