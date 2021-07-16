# New relaying stack

## Layers

1. Transport
   - Private channel (external)
   - Tell
   - Websocket
   - AMQP
2. Transport Protocol
   - None
   - Highway
3. Encryption
   - Fennet
      - Tyrbot
4. Relay Protocol
   - grc (BeBot)
   - gcr (BudaBot)
   - gcrv2 (Nadybot)
   - tyrbot
   - nadynative

## Event and Message passing

### Message

```json
{
    "char": {
        "name": "Pigtail",
        "id": 12345
    },
    "path": [
        {
            "type": "aoorg", // aoorg, aopriv, discord, irc, tradebot, relay
            "name": "Nadybot Testers",
            "label": "NT"
        }
    ],
    "type": "message",
    "message": "Hello world!"
}
```

### Event

```json
{
    "char": {
        "name": "Pigtail",
        "id": 12345
    },
    "path": [
        {
            "type": "aoorg", // aoorg, aopriv, discord, irc, tradebot, relay
            "name": "Nadybot Testers",
            "label": "NT"
        }
    ],
    "type": "event",
    "event": {
        "type": "logon", // "logoff", "joinpriv"
        "time": 1234567898, // Depending on type
    }
}
```

## Layer specs

```php
interface Transport {
    public function send(string $data): bool;
}
```

```php
interface TransportProtocol {
    public function encode(string $data): string;
    public function decode(string $data): string;
}
```

```php
interface Encryption {
    public function encrypt(string $data): string;
    public function decrypt(string $data): string;
}
```

```php
interface RelayProtocol {
    public function encode(object $message): string;
    public function parse(string $data): object;
}
```

## Thoughts

### Chained approach

Data is always received  by the transport, then bubbled all the way up until the RelayProtocol which will then decode it into a routable event or message and pass it to the event hub for further routing.

Therefore, every item in the stack needs to know and be able to send and receive data on its own, thus knowing about its neighbours in the stack:

- The RelayProtocol object needs to know the Encryption object and the event hub
- The Encryption object needs to know the Relay Protocol object and the TransportProtocol object
- The TransportProtocol object needs to know the Encryption object end the Transport object
- The Transport object needs to know the TransportProtocol object and the object it reads data from

### Separate relay class

Alternatively, we have a class/object that stands for the full relay stack and just bubbles the data all the way up. In that case, we need 3 interfaces:

1. one for the transport
2. one for the relay protocol
3. one for everything else

The only thing they all need to know is how to contact the stack as a whole:

```php
class RelayStack {
    public string $name;
    public array $stack = [];

    public function __construct(string $name) {
        $this->name = $name;
    }

    public function setStack(
        Transport $transport,
        RelayProtocol $protocol,
        RelayStackMember ...$stack
    ) {
        $this->stack = [$transport, …$stack, $protocol];
        foreach ($this->stack as $member) {
            $member->setRelay($this);
        }
    }

    /** Send messages to the relay */
    public function send(RoutableEvent $event): void {
        $data = $event;
        // Chain-call the send() method from top to bottom
        for ($i = count($this->stack); --$i;) {
            $data = $this->stack[$i]->send($data);
        }
    }

    /** Receive messages from the relay. Called by transport */
    public function receive(string $data): void {
        // Chain-call the receive() method from bottom to top
        for ($i = 1; $i < count($this->stack); $i++) {
            $data = $this->stack[$i]->receive($data);
        }
        $data->prependSource(new Source(Source::RELAY, $this->name));
        $this->eventHub->route($data);
    }
}
```

From an outside perspective, we send Routable Events to the event hub and the event hub will route (send) the events to the relay. The relay will encode them all the way down to the transport layer and send them.

When receiving messages, they are actually received by the transport. The transport then calls the relay's `receive()` function which will decode the message all the way up to the RelayProtocol and then send the decoded Routable Event off to the EventHub for further processing and routing.

## Creating a stack from command line

- Basic GCR2

     ```txt
     !relay create test
        transport=priv,channel=aorelay
        relay-protocol=gcrv2
     ```

- Nadybot's new native stack

     ```txt
     !relay create test
        transport=websocket,address=wss://127.0.0.1
        transport-protocol=highway,room=d669cf56-65e1-4582-a41b-43d73c38cf2b
        encryption=Fernet,password=12334,salt=hammertime,hash=sha256
        relay-protocol=nadynative
     ```

## The hub

The role of the hub is to route events and messages between registered "channels". What is routed when is configured by the admin with a command.

### Concepts

There are several things we need to clarify:

- The **hub** is the object that routes messages and events from one channel to another
- An **event receiver** is a channel where the hub can route events to. This can be specific like `aopriv(foo)` or generic `aopriv(*)` if the endpoint is capable of handling more than 1 channel.
- An **event emitter** is a channel that sends messages to the hub
- A **channel** is an event receiver and/or emitter. Every channel has a type and a name and is usually address with type(name) or type, e.g. `relay(test)`, `aopriv(aorelay)`, `discord(relay-test)`, `aopriv` or `aoorg`
- A **route** describes a path from an event emitter (with or without wildcard, e.g. `relay(*)`) to an event receiver with 0 or more event modifiers attached to it
- An **event modifier** is an object that takes an event, modifies it and returns either null or another (or the same) event. The idea is for a route to be able to add prefixes to messages, only route certain events or only route if a message has a special prefix like `-` or `*`

### The hub interface

```php
interface EventHub {
    /**
     * This is how other objects can register themselves
     * as a new target for a route
     */
    public function registerEventReceiver(EventReceiver $eventReceiver): self;

    /**
     * This is how other objects can register themselves
     * as a new source for a route
     */
    public function registerEventEmitter(EventEmitter $eventEmitter): self;

    /**
     * Route an event if a route exist
     */
    public function route(RoutableEvent $event): void;

    /**
     * Register a new route
     */
    public function addRoute(EventRoute $route): self;
}
```

### The event modifier

```php
interface EventModifier {
    /* Either return a modified event or return null to drop it */
    public function modify(?RoutableEvent $event=null): ?RoutableEvent;
}
```

### The event route

```php
class EventRoute {
    protected string $source;
    protected string $dest;

    protected array $modifiers = [];

    public function __construct(string $source, string $dest) {
        $this->source = $source;
        $this->dest = $dest;
    }

    public function getSource(): string {
        return $this->source;
    }

    public function getDest(): string {
        return $this->dest;
    }

    public function getModifiers(): array {
        return $this->modifiers;
    }

    public function addModifier(EventModifier $modifier): self {
        $this->modifiers []= $modifier;
        return $this;
    }

    public function modifyEvent(RoutableEvent $event): ?RoutableEvent {
        $modifiedEvent = clone $event;
        foreach ($this->modifiers as $modifier) {
            $modifiedEvent = $modifier->modify($modifiedEvent);
            // Returning null means to drop this event
            if (!isset($modifiedEvent)) {
                return null;
            }
        }
        return $modifiedEvent;
    }
}
```

Event routes can be created via the command line like this:

- Generic routing from a source of type relay with any name to the org channel:

     ```php
     !route add from relay(*) to aoorg
     ```

- Routing all messages from the org channel to the relay named test if they start with `-`:

     ```php
     !route add from aoorg to relay(test)
       filter:type=message
       needsprefix:prefix=-
     ```

- Routing all tradebot messages to discord:

     ```php
     !route add from tradebot(*) to discord(spam)
     ```

So it generally is: `<modifier-name>:<parameter>=<value>[,<parameter>=<value>]`

## Open issues

- Events do not have a source. Without a source, we cannot route them, unless we come up with a dummy source like "events"
- Since events don't have a source, we cannot route them. So we cannot route a "login" event from aoorg to aopriv to make it show who logged in in the aopriv channel. This means, the only way to "show" logon events is to have a handler in all sources that can be switched on and off
- Currently, showing the logon/off messages is handled by "relay"ing the message from the org channel to the prov channel. If we continue that, we will also relay the logon/off information to the relay, even if we also relay the  logon/off event. We need a way to couple these events to the messages, so the relay can choose not to display a relayed logon-message if it wants to handle displaying the logon message from the event by itself.