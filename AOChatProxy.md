# AOChatProxy

## What is it?

AOChatProxy is a proxy that sits between Nadybot and the AO chat servers that manages multiple chars or accounts, so they appear to Nadybot as a single one.

## Who needs it?

If you want to support…

* orgs with more than 1000 members
* mass messages to more than a handful of people
* raid bots that perform properly
* have fast orglist queries

then you will want to use AOChatProxy.

## Spam messaging

AOChatProxy allows balancing outgoing tells over all linked sub-bots, which allows to send out tell messages at a much higher rate than usually (scaling linear with the amount of sub-bots), but also to send tell messages without interfering with the main account's rate limit.

It also allows the reverse - accepting tells to the sub-bots and redirecting them to the "main" bot. This allows for a seamless integration of mass-messaging.

## How does it work?

The proxy relays all packets it gets from the "main" bot directly to Funcom with the exception of FriendUpdate and FriendRemove packets - it automatically load balances all FriendUpdate and FriendRemove packets between all available proxy bots.

For packets coming from the server, only packets sent to the main proxy bot are actually processed by the bot. This is done to prevent duplicate guild channel messages coming in when the proxy bots are in the same org. This means that only the first proxy bot will respond to commands, tells, etc (except when opting in to tell relaying from proxy bots).

Only one main bot can connect to the proxy at a time. When the proxy detects the connection to the master bot has been dropped, it disconnects all the proxy bots from the ao chat servers and immediately reconnects them. When the master bot makes a new connection it will be able to handle buffered packets from these proxy bots with almost no downtime. This means that when the master bot restarts, the proxy will automatically restart as well.

The proxy already connects the worker bots to the chat servers, so that when the master bot sends the LoginSelect packet, it will immediately get all the packets that were sent from the AO chat servers after login was completed.

## Running AOChatProxy

### Regular Linux

Download the latest `aochatproxy-*` binary from [its release-page](https://github.com/Nadybot/aochatproxy/releases/latest) and put it into an empty folder where you want the service to reside. If you are on Linux or BSD, make sure to `chmod +x` the binary to mark it as executable. On Linux, you can consider using the `aochatproxy-linux-x86_64-optimized` binary if you're using a processor with AVX support.

> ***Note:** If you run multiple bots that need AOChatproxy, then you will also need multiple AOChatProxy installations, because they cannot share the same configuration.*

Create a file `config.json` that looks like this:

```json
{
    // Log level, leave at info unless you want to see packets
    "rust_log": "info",
    // Port the proxy will listen on
    "port_number": 9993,
    // Remote chat server to connect to, this is RK5
    "server_address": "chat.d1.funcom.com:7105",
    // Whether to support sending messages over workers
    "spam_bot_support": false,
    // If so, whether to send them over the main as well
    "send_tells_over_main": true,
    // Redirect messages from workers to main
    "relay_worker_tells": true,
    // Algorithm to use for message distribution (round-robin or by-charid)
    "default_mode": "round-robin",
    // List of worker accounts (NOT the main) with credentials
    "accounts": [
        {
            "username": "login",
            "password": "password",
            "character": "Nadybot1"
        },
        {
            "username": "login",
            "password": "password",
            "character": "Nadybot2"
        }
    ]
}
```

If your bot is for RK19, replace the port `7105` with `7106`. You can add as many worker-bots as you want to.

> ***Note**: you do *not* need to add your main bot's credentials in here as they will be configured in Nadybot, not in the AOChatProxy.*

Then start the proxy by executing the binary that you downloaded.

#### Systemd unit

If you want to make sure that your AOChatProxy is automatically started on boot, you should create a systemd unit for this that could look like this:

```ini
[Unit]
Description=AOChatProxy for bot X
After=network.target

[Service]
Type=simple
User=the user you want to run this as
WorkingDirectory=/path/to/aochatproxy/install
ExecStart=/path/to/aochatproxy/install/aochatproxy
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

You also need to enable the use of this proxy in your bot's config by setting something like

```php
$vars['use_proxy'] = 1;
$vars['proxy_server'] = "127.0.0.1";
$vars['proxy_port'] = 9993;
```

### Linux with Docker/Podman

For easy setup, I am providing a docker/podman image that you can use to run AOChatProxy: `quay.io/nadyita/aochatproxy:4.0.1`. Like all my other images, this one is also configured via environment variables:

```shell
/usr/bin/podman run \
    --rm \
    --env-file /path/to/your/.env \
    quay.io/nadyita/aochatproxy:4.0.1
```

This will start 2 bots, Nadybot1 and Nadybot2.

A systemd unit would look like this:

```ini
[Unit]
Description=AOChatProxy
After=network.target

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop "%n"
ExecStartPre=-/usr/bin/docker rm -f "%n"
ExecStart=/usr/bin/docker run \
        --rm \
        --name "%n" \
        --v /path/to/your/config.json:/config.json \
        -p 127.0.0.1:9993:9993/tcp \
        quay.io/nadyita/aochatproxy:3.0.0
ExecStop=-/usr/bin/docker stop "%n"
ExecStopPost=-/usr/bin/docker rm -f "%n"
ExecReload=/usr/bin/docker stop "%n"
Restart=always

[Install]
WantedBy=multi-user.target
```

you then also need to enable to use the proxy on the config of the bot itself. With my docker image, you just have to update the config with
```ini
CONFIG_USE_PROXY=1
CONFIG_PROXY_SERVER=aocb
```
and link the aochatproxy container to your bot's:

```ini
[Unit]
Description=My Cool Bot
Requires=docker.service
Requires=mariadb.service
Requires=aochatproxy.service
After=docker.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop "%n"
ExecStartPre=-/usr/bin/docker rm -f "%n"
ExecStart=/usr/bin/docker run \
    --rm \
    --name "%n" \
    --link "aochatproxy.service:aocp" \
    -v /opt/aodb:/db \
    --env-file /etc/sysconfig/mycoolbot \
    quay.io/nadyita/nadybot
ExecStop=-/usr/bin/docker stop "%n"
ExecReload=/usr/bin/docker stop "%n"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Windows

Download the latest `aochatproxy-windows.exe` binary from [its release-page](https://github.com/Nadybot/aochatproxy/releases/latest) and put it into an empty folder where you want the service to reside.

> ***Note:** If you run multiple bots that need AOChatproxy, then you will also need multiple AOChatProxy installations, because they cannot share the same configuration.*

Configure a `config.json` file the same way as described in [the Linux documentaion](#regular-linux), then start the proxy by executing the `aochatproxy-windows.exe` that you downloaded.

## Configuring the bot

### Always use mass tells

> ***Note:** For mass tells to work properly, you **always** have to enable `spam_bot_support` on the proxy, otherwise all outgoing messages that are not explicitely targeted to be sent via a chosen worker, will be sent via the main account and you only benefit from an increased buddylist.*

The setting "When using the proxy, always send tells via the workers" is the option to use if you **always** want to spread **all** the tell-messages of the bot via the workers. Depending on your setting of `send_tells_over_main` on the proxy, this includes the main account as well (if true), or not.

The reason you would want to do this is to send out tells as fast as possible and if `send_tells_over_main` is false, without straining the tell queue of the main bot,, so you free your send queue for important stuff.

> ***Note**: the raid module already sends tells via the workers, if possible and where it makes sense, so only enable this option if you're unhappy with the current behaviour.*

### Allow workers to relay messages

If you run a raid bot, where naturally, a lot of messages are sent via mass tells (mass invites, raid notin reminders, etc.), you usually want to send those out via the workers (enable `spam_bot_support` on the proxy).

The problem is that these messages have the workers as senders and usually, people cannot reply to them. However, there is an option `relay_worker_tells` in the proxy that will relay these incoming tells to the main bot, so they can be interpreted.

If you want the bot to reply to these relayed tells **on the same worker on which they were received**, enable the "When using the proxy, always reply via the worker that sent the tell" option on the bot.

### Don't send paged messages via different workers

If you receive a message that has multiple pages and you enabled the "When using the proxy, always send tells via the workers", this leads to these messages being sent from different workers and arriving in sort of a random order. The upside is, they are sent as fast as possible, so with 20 workers, you can receive a 20 pages long tell in 1 or 2 seconds.

The downside is, that the order is garbled. If you want to avoid this garbled order and not spread multi-page messages over several workers, enable the "When using the proxy, always send multi-page replies via one worker" option.

If you enabled the "When using the proxy, always reply via the worker that sent the tell" option and you sent a tell to a worker, that reply will never be spread via different workers, even if it's a multi page reply.

### Assign each player its own worker

If you set `default_mode` to `by-charid` on the proxy, then all mass messages will be sent via a worker that is calculated by the receiver's user id, so it never changes. If you also enabled `relay_worker_tells`, then it's a seamless experience for the player as tells can be sent to the main bot or the worker.

It doesn't scale as well as the default round-robin, but it's a great alternative if you cannot, for whatever reason, use any of the other methods and it doesn't require any support on the bot-side.
