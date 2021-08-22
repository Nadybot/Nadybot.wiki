# Relays between orgs

***Note: Before reading this, please make sure that you've read about [Routing](Routing.md). Otherwise, you won't be able to exchange messages!***

In order to relay messages between orgs, you will need 1 bot in each org configured in the same way.

Starting with Nadybot 5.2.0, there are tons of ways to relay messages between orgs. You're usually only limited by what other bots support.

## The relay stack

A minimum relay consists of

1. a **relay transport** and
2. a **relay protocol**.

To create such a relay, you use `!relay add <name> <transport> <protocol>`. Nadybot allows you to have any number of relays active simultaneously. Your org can be member in multiple alliances or just use different relays depending on tnhe capabilities of the other bots.

Relays also allow any number of extra layers between the transport and the protocol, for example encryption. Some setups even require such extra-layers, but this will be explained later.

### The relay transport

A relay transport is the medium via which the actual messages are being sent. In the past, this was either 2 bots sending tells to each other, or multiple bots joining a private channel and talking to each other like that.
Modern bots like Nadybot add a number of other transports on top of that:

* AMQP, which was supported since Nadybot 5.0
* Websockets, which is new in the 5.2.0 release

To see which transports your version supports, use `!relay list transports`. You will get a full list of all the supported transports with a short description about them. Some of the transports may require parameters. These are explained in the detail link.

The transport is what *limits the speed* of your relay. If sending a package via the transport takes 1s or is rate-limited, then your relay cannot be any faster than this.

### The relay protocol

The relay protocol takes a message sent from your bot and encodes it so that other bots can parse and understand it. In its simplest form (`grc`), this is done by sending a command (`!grc`) followed by the text all other bots in the relay should display. Modern protocols also allow sharing of online lists and probably even more later.

To get a list of all relay protocols that your Nadybot version supports, use `!relay list protocols`.

The classic relay-protocol that Nadybot talked up until 5.2.0 was called `grcv2`. So if you're unsure what to use, this is probably a very compatible one.

The relay protocol *limits what can be relayed* between your bots. If a protocol doesn't support sharing of online lists, then we cannot do it.

### The relay layers

A relay layer is a layer between the transport and the protocol. It can alter the protocol's data by wrapping it into a different structure, like encrypting it or chunking it into smaller bits, but it can also be a protocol of its own that is needed for things like websockets.

You can stack **any** number of relay layers on top of each other where it makes sense (yes, you can encrypt 10x if you feel like it), but you have to make sure that every bot on the relay does the same. If bot (A) encrypts its data with a different password than bot (B), or if bot (B) encrypts the data 3x and bot (A) only 1x, then they won't be able to talk to each other.

To get a list of all supported relay layers, use `!relay list layers`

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

Old nadybot relay using AMQP:

```text
!relay add amqp amqp(exchange="alliance", server="127.0.0.1", user="guest", "password"="guest") grcv2()
```

As you can see, these are all using one transport and one protocol and no layers. So what's the fuzz with layers?

New relay between Nadybots:

```text
!relay add nady websocket(server="wss://ws.nadybot.org")
highway(room="c3071324-b955-4b9c-a5ce-cf29786d7733")
fernet-encryption(password="pdP9smMfqHYOSjYF", salt="usH6i00p")
nadynative()
```

Even though this might overly complicated, it actually scales better, is more robust and allows for sharing online lists on top. So what is this?
Let's analyze the stack.

### The full nadynative stack

Even though you can use the nadynative protocol  with any transport, I actually recommend using AMQP or Websockets. The reason is that they are more robust and aren't limited by Funcom rate-limits. Even though private-channels aren't rate-limiter per se, large messages take longer to deliver. In general, running `!config` or `!help` will make this limitation very obvious.

* `websocket(server="wss://ws.nadybot.org")`
  We use a public websocket service that I provider for everyone. Data is SSL encrypted and it has a proper SSL certificate. This Websocket server speaks a protocol called "highway".
  Optionally, you can host a highway server yourself, so it becomes even more secure. Encryption would be superfluous then. Keep in mind that it is not necessary though, as the public server is kept running reliably and the only risk you have is someone stealing your room name and password.
* `highway(room="c3071324-b955-4b9c-a5ce-cf29786d7733")`
  Rooms in highway are like private channels in Anarchy Online. When you send a message to a room, everyone else in the room gets the message. The highway protocol allows us to join rooms and send messages to rooms. That's why we need to specify room name. For us to be able to send a message into a room, it must be at least 32 characters long. This is one component of making the stack secure.
* `fernet-encryption(password="pdP9smMfqHYOSjYF", salt="usH6i00p")`
  Because I run this websocket server, I am able to log all the messages that you send into logfiles. Although you can generally trust me, not to publish these, you never know if someone has hacked my server. So you better make sure and encrypt your messages before you send them to me. The encryption and decryption is purely client-side, using AES128 bit CBC under the hood. Everyone must use the same password and salt, otherwise it won't work.
* `nadynative()`
  Finally, the last layer is the nadynative protocol itself. The name was given, because it simply routes all events (and messages are events as well) it receives in the Nadybot native format. It allows full customization up to relaying relayed messages further.

## Manipulating the stack

All relay stacks are manipulated with the `!relay` command.

Just `!relay` will give you a list of currently setup relay stacks and their state:

![Working relay stack](img/relay-stack-1.png)

![Broken relay stack](img/relay-stack-2.png)

So if something isn't working, make sure to check if the command reports the relay as *ready*

You cannot modify a stack, you can only delete it and create a new one. The complexity of this would be way too much to handle properly.

To assist you in deleting and re-creating your stack, there is the `!relay describe <name>` command which will print the command to enter to create this very stack.