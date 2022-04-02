# The Nadybot routing stack

Routes allow you to configure the flow of messages inside the bot. This applies to messages sent by the bot as well as messages sent by players.

For the impatient: `!route add aopriv <-> aoorg` allows you to set up "relaying" of the bot's private channel into the org channel and vice versa.

## Terminology

Since version 5.2.0, Nadybot generates messages in **Event Emitters** and processes them in **Event Receivers**.

Simply speaking, messages are passed from emitters to receivers. To which receivers a message is passed, is fully customizable.

Defining from where messages are being routed to where is called **Routing**, and you do this by setting up a **Route**.

A **Route** has exactly one **Source** and one **Destination** and 0 or more **Event Modifiers**. You can have any number of **Routes**.

**Routes** can be either **Unidirectional** or **Bidirectional**. **Bidirectional Routes** route from **Source** to **Destination** and also back from **Destination** to **Source**.

A **Source** and a **Destination** are in the format `type(name)`, where **type** is something like `aoorg` (An Anarchy Online org channel), `aopriv` (An Anarchy Online private channel) or `relay` (Any relay you define).
The **name** specifies which of that type exactly (e.g. `relay(nady)` - the relay called "nady").

An **Event Modifier** is a building block that either modifies the event that is being routed or stop it from being routed. You can put none, one or many **Event Modifiers** into a route.

## Listing the routes

You can either list your defined routes as a tree view with `!route`:

![!route tree](img/route-tree.png)

This will give you a list of routes, excluding system messages.
To include these, use `!route all`.

To get a list view of your routes, use `!route list`

![!route list](img/route-list.png)

The arrows indicate the direction of a route.
Note that there is no Source or Destination with any wildcard operator (`*`). We would be able to route from `system(*)`, but internally, that's handled the same as just saying `system`.

None of the routes has any modifiers defined.

## Listing sources and destinations

To see all types and names you can use as a routing source, use `!route list src`.

![!route list src](img/route-list-src.png)

To see all types and names you can use as a route destination, use `!route list dst`.

![!route list dst](img/route-list-dst.png)

## Adding a route

The syntax for adding a route is

* `!route add <from> -> <to> [<modifiers>]` for a uni-directional or
* `!route add <from> <-> <to> [<modifiers>]` for a bidirectional route

The Source can be either `type(name)` or just `type`, e.g. `system` or `system(gsp)`. Not giving a name is the same as the name being `*`. So `system` is the same as `system(*)`. Both mean: any system event.

The destination of a route can never contain any wildcard (except for just giving `aoorg`, because there can only be one org channel and `aopriv`, which defaults to your own bot's channel). So you cannot set up a `!route add aoorg <-> aotell(*)`. To which character should a message from `aoorg` be routed?

With routes, setting up a relay between Your org and your private channel is as easy as `!route add aoorg <-> aopriv`. But that would relay **all** messages and events, so you would see people coming online and all messages. There would be no way *not* to route a message.
If we want more control, we need route modifiers.

## Route modifiers

Every time you set up a route, you can add any number of route modifiers. Route modifiers are building blocks that modify your event/message being routed, as the name implies. But they can also drop messages.

To see a list of all available route modifiers with a description of what they do and which  parameters they take, use `!route list mods`.

Modifiers have the form `name(param1=value1, param2=value2)`. Even if you don't pass any parameters to your modifier, you need to add the brackets. `if-not-command` is not a valid modifier, but `if-not-command()` is.

Usually, the bot is very good at parsing your values, but if they contain non-alphanumeric characters, you need to put them into two quotation marks: `if-has-prefix(prefix="-")`

Make sure to read the instructions carefully. Why does `if-has-prefix(prefix="-")` route messages from the relay to our org/private channel, even though they usually don't come with a `-` prefix? Because by default, this modifier doesn't filter out messages coming from a relay, only the other way around. If you want to change this behavior, use `if-has-prefix(prefix="-", for-relays=true)`. But I have yet to see a relay not removing the prefix when relaying the message.
Speaking of which, use `if-has-prefix(prefix="-", for-relays=true, trim=false)` if you don't want to remove the dash. Read the documentation carefully, it's the only source of truth.

## Use-case scenarios

### Org and Guest chat relay

If we want to unconditionally display all messages from our guest chat in our private chat and vice versa:

* `!route add aoorg <-> aopriv`

If we don't want to route commands and its output, we use

* `!route add aoorg <-> aopriv if-not-command()`

And if we only want to relay messages that start with a dash, we use

* `!route add aoorg <-> aopriv if-has-prefix(prefix="-")`

The last command uses the `if-has-prefix()` modifier which, by default, also
stops routing event messages, like who went online. If you don't want this:

* `!route add aoorg <-> aopriv if-has-prefix(prefix="-", for-events=false)`

### Routing Darknet

If you configured your `TRADEBOT_MODULE` correctly, your bot will provide you with a new routing source `tradebot(Darknet-*)`.

Route all Tradebot messages into your org chat:

* `!route add tradebot(*) -> aoorg`

Send all Tradebot messages that contain the word "machi" (case-insensitive) to Nady:

* `!route add tradebot(*) -> aotell(Nady) if-matches(text=machi)`

Send all Tradebot messages to our discord channel "Market", but remove the popups to report people, because it doesn't work with Discord anyway:

* `!route add tradebot(*) -> discordpriv(Market) remove-popups(remove-links=true)`

Same as above, but only routing lootrights and using the discord channel ID instead of the name:

* `!route add tradebot(*-lootrights) -> discordpriv(885469241694912522) remove-popups(remove-links=true)`

### Routing selected tower events to discord and notify

Let's assume you are a PvP org, clan side, and want to have all tower attacks of clan fields in your Discord, channel name "attacks". You also want to notify everyone with `@here` so they get pinged:

* `!route add system(tower-attack) -> discordpriv(attacks) if-matches(text="attacked <clan>") change-message(add-prefix="@here ") remove-popups()`

The first modifier `if-matches` will check for the text `attacked <clan>`. You probably need to know some internals to figure that one out. `<clan>` is a configurable color for the side clan and part of the message that's being sent when a tower field is attacked, because the message will contain the name of the org being attacked, colored in the side-color. So a full example text would look like this: `<omni>Obeja<end> attacked <clan>Vengeance<end>…` followed by some more stuff, like name of the attacker, etc.

The second modifier will add `@here ` (notice the trailing space) in front of the `X attacked Y` message and

the third modifier will then remove the popup, because that's super annoying on Discord.


### Relaying to 2 alliances

Our bot is in 2 different alliances. One of them (pegasus) is a mix of all kind of bots and uses the old agcr protocol. The other one (hercules) uses Nadybots only.
I am assuming that the 2 relays have already been set up with `!relay add pegasus…` [See here how to setup relays](Relaying%20(from%205.2%20onward)).

First, we want to communicate with Pegasus by using a dash (`-`) prefix. We want to relay their messages into our org chat only. We don't want to send "XXX came online" messages to them, because that would be annoying in an alliance like this. Since we require a prefix, commands and their answer won't be routed over. Luckily, `if-has-prefix()` also stops sending event-messages, so the "XXX came online" won't be routed

* `!route add relay(pegasus) <-> aoorg if-has-prefix(prefix="-")`

Then we want to communicate with Hercules with an asterisk (`*`) prefix. It's a small alliance, and we want to share online lists (which we can, because we are using the nadynative protocol) and online messages. This relay should also be routed to the org channel, but in addition to the guest channel and vice verse:

* `!route add relay(hercules) <-> aoorg if-has-prefix(prefix="*", for-events=false)`
* `!route add relay(hercules) <-> aopriv if-has-prefix(prefix="*", for-events=false)`

And because we're in a good mood, we also want to relay these messages into our Discord channel "Relay" and our web chat, again with prefix:

* `!route add relay(hercules) <-> discordpriv(Relay) if-has-prefix(prefix="*")`
* `!route add relay(hercules) <-> web if-has-prefix(prefix="*")`

Because web and discord currently don't provide "XXX came online" messages,
there is no need to stop `if-has-prefix()` from not routing them.

## Colors

Alongside routing, hop colors were introduced with Nadybot 5.2.0. A hop is a checkpoint a message passes when being routed and usually rendered in square brackets.

A classic routed message could look like this if coming from the private channel into the org channel:

* `[Guest] Nady: You guys okay over there?`

`Guest` is the only hop (the source) this message has passed. The destination is never a hop from a colorization perspective, it's a destination.

Although this hop is displayed as `Guest`, we know that the type is aopriv and the actual name is our bot's name. Every hop has a third attribute called "label" which is used to override the name. You've seen it with this `Guest`, but also with relays between orgs when messages weren't coming from `[Nadybot Testers]`, but rather `[NBT]`. This is due to a setting in the RELAY_MODULE which allows you to specify a short name for your org.

We have to keep that in mind, because it can be a pitfall when choosing how to colorize messages and hops.

### Message color

To get a list of all defined colors, use `!route color`. More specific routes are preferred over more generic ones. The order in which the colors are listed is the order in which they are processed: top to bottom, first match wins.

![!route color](img/route-color.png)

In this example, you can see that there are 2 definitions for `aoorg`, but `aoorg(Nadybot Testers)` is more specific. This just means that messages from the org channel of `Nadybot Testers` will have gray text, all other org messages will be yellow/golden.

The message text's color is determined by a message's first passed hop (meaning: where it was created). Inside a bot, you usually never pass more than 1 hop, but when you relay between orgs, then several hops are being passed. Consider the following example:

* `[NBT] [Guest] Nady: You guys okay over there?`

We see that 2 hops have been rendered: `[NBT]` and `[Guest]`. The first hop that was passed is `[Guest]`, because the message was created there, then it was handed over to the relay, which then added the org as another hop and then also (an invisible) hop of type `relay` which we know exists, because we route to and from it.

To set the color of messages sent **from** a private channel, use

* `!route color text pick aopriv`

This will also set the color of our own private channel's messages if it's relayed into our org channel, unless it's overwritten with a more specific hop like `aopriv(Mybotname)`

You can also define colors depending on where a hop is being rendered:

* `!route color text pick aopriv -> web`

This will define the color of **any** private channel displayed in the webui. While this might sound overly complicated, it gives us a lot of freedom as to what the looks of our private channel should be. Look at this example:

* `!route color text set aopriv FF0000`
* `!route color text set aopriv -> aopriv FFFF00`

This would rendered routed private channels red, except for those routed into a private channel, where it would render the text yellow. How is this useful? You can have completely different color schemas for org and guest chat as well as web chat. And discord. If it had colors...

Keep in mind that the most specific routing color will be picked, so the order which is displayed in `!route color` is the order in which they are checked.

### Tag color

To change the color of the `[Guest]` tag, use

* `!route color tag pick aopriv`

To change the color of the `[NBT]` tag, use

* `!route color tag pick aoorg`

Once again, this would also change how tags are displayed in an `aoorg <-> aopriv` route, unless you specify colors more specific like `!route color tag pick aoorg(Nadybot Testers)`. This would color the `[NBT]` tag in the chosen color, regardless of all other orgs.

Alternatively, you can alsways use `source -> dest` color specifiers, like

* `!route color tag pick aopriv -> aoorg`

which would only change how private channel tags are rendered in your org chat - not in yout private chat.

### Via colors

Starting with Nadybot 5.2.2, colors can also be defined based on which hop they pass. This is especially useful if you want to pick colors depending on the relay the message came from.

The syntax is the same as for regular color specification, but you add an additional `via type(name)` to the end (resp. before the color). A few examples:

```text
!route color text set aoorg via relay(ally1) #990099
!route color tag set aoorg via relay(ally1) #ffffff

!route color text pick aoorg via relay(ally1)
!route color text pick aoorg -> aopriv via relay(ally1)
```

### Priority

The priority in which colors are applied is the same in which they are listed in the `!route color` command (top highest, bottom lowest).

The highest priority is the specification of the source - the longer the higher the priority. `aoorg(Nadybot Testers)` is more specific than `aoorg`.

The second highest priority is the destination of the color (given with `-> type(name)`). More specific destinations are a higher priority.

The third priority is the via clause, which is only considered if the first 2 priorities are the same. Generally, the ranking would be:

1. `aoorg(Nadybot Testers) -> aopriv via relay(ally1)`
2. `aoorg(Nadybot Testers) -> aopriv`
3. `aoorg(Nadybot Testers) via relay(ally1)`
4. `aoorg(Nadybot Testers)`
5. `aoorg(*) -> aopriv via relay(ally1)`
6. `aoorg(*) -> aopriv`
7. `aoorg(*) via relay(ally1)`
8. `aoorg(*)`
9. `aoorg -> aopriv via relay(ally1)`
10. `aoorg -> aopriv`
11. `aoorg via relay(ally1)`
12. `aoorg`

### Hop display

To see a list of all currently defined hop display formats, use `!route format`. By default, there are already several defined.

For each hop, you can decide whether you want to render (display it) or not and if you choose to render it, which text should be used.

Let's say, we have a discord routing active to a channel called `Relay` on discord.

By default, discord channels (`discordpriv`) are rendered, and this one would be displayed as `[#Relay] Nady: You okay over there?`. If, instead, we wanted to display this as `[Discord] Nady: You okay over there?`, we'd have to change the hop's display format like so:

* `!route format display discordpriv Discord`

If instead, we wanted to prefix the channel name with a `D:`, we could do

* `!route format display discordpriv D:%s`

The `%s` will then be replaced with the label of the hop, or - if not set - with the name of the hop.
This would now look like `[D:Relay] Nady: You okay over there?`

Let's disable the rendering with

* `!route format render discordpriv false`

The message would now become `Nady: You okay over there?`.

By default, we don't render system-messages, relay-hops or the tradebot hop. If we rendered the system-hop, then city waves would be rendered like `[city-wave] Wave counter started by Nady`, because the source is `system(city-wave)` and the default display format is simply `%s`, which means: the hop's label or name.

Most people will never need to touch the hop rendering, except for the display of maybe Discord channel names.

## Writing custom modifiers (Nadybot 6+)

Custom modules can add any number of custom route modifiers. The only thing you have to do is putting them into a file of its own and then registering them.

An example event modifier file `MyModifier.php`:

```php
<?php declare(strict_types=1);

namespace Nadybot\User\Modules\MY_MODULE;

use Nadybot\Core\Attributes as NCA;
use Nadybot\Core\EventModifier;
use Nadybot\Core\Routing\RoutableEvent;

#[
	NCA\EventModifier(
		name: "my-modifier",
		description: "This modifier does some crazy stuff.\n".
			"Because it's just an example, I won't be ".
			"writing a proper description, sorry."
	),
	NCA\Param(
		name: "param-one",
		type: "bool",
		description: "This is the first parameter",
		required: false,
	),
]
class MyModifier implements EventModifier {
	public function __construct(
		public bool $paramOne=false
	) {
	}

	public function modify(?RoutableEvent $event=null): ?RoutableEvent {
		// Your code
	}
}
```

Your module can then parse and register your event modifier in its `@Setup` block:

```php
<?php declare(strict_types=1);

namespace Nadybot\User\Modules\MY_MODULE;

use Nadybot\Core\Attributes as NCA;
use Nadybot\Core\Util;
use Nadybot\Core\MessageHub;

class MyClass {
	#[NCA\Inject]
	public Util $util;

	#[NCA\Inject]
	public MessageHub $messageHub;

	#[NCA\Setup]
	public function setup(): void {
		$spec = $this->util->getClassSpecFromClass(MyModifier::class, "EventModifier");
		$this->messageHub->registerEventModifier($spec);
	}
}
```

You can add any number of modifiers and there are only 3 rules you have to follow:

1. If your modifier defines any parameters, they will be passed to the class's `__construct()` function in the order they were declared. So the order of the parameters of your `__construct` and the `@Param()` blocks must match.
2. If you want your modifier to drop a message, have the `modify()` function return null.
3. If you want to change the data of the event in your modifier, you have to `clone` it. Otherwise you will change the event itself and all other routes will see the changed event.
