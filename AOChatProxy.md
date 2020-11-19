# AOChatProxy

## What is it?

AOChatProxy is a proxy that sits between Nadybot and the AO chat servers that manages multiple chars or accounts, so they appear to Nadybot as a single one.

## Who needs it?

If you want to support…

* orgs with more than 1000 members
* mass messages to more than a handful of people
* raid bots that perform properly

then you will want to use AOChatProxy.

## Spam messaging

One of the lesser known use-cases is that AOChatProxy allows balancing outgoing tells over all linked sub-bots, which allows to send out tell messages at a higher rate than usually, but also to send tell messages without interfering with the main account's rate limit.

## How does it work?

The proxy relays all packets it gets from the "master" bot to the first proxy bot with the exception of FriendUpdate and FriendRemove packets - it automatically load balances all FriendUpdate and FriendRemove packets between all available proxy bots.

For packets coming from the server, only packets sent to the first proxy bot are relayed back to the master bot. This is done to prevent duplicate guild channel messages coming in when the proxy bots are in the same org. This means that only the first proxy bot will respond to commands, tells, etc.

Only one master bot can connect to the proxy at a time. When the proxy detects the connection to the master bot has been dropped, it disconnects all the proxy bots from the ao chat servers. When the master bot makes a new connection it will reconnect the proxy bots to the ao chat servers. This means that when the master bot restarts, the proxy will automatically restart as well, disconnecting all proxy bots and then reconnecting them.

The proxy does not connect the proxy bots to the chat servers until the master bot sends the LoginSelect packet. This is so that the master bot gets all the packets that are sent from the AO chat servers immediately after login is completed.

## Running AOChatProxy

### Regular Linux

Download the latest `AOChatProxy-x.y.zip` from [its release-page](https://github.com/Budabot/AOChatProxy/releases/latest) and extract the content to where you want the service to reside.

If you run multiple bots that need AOChatproxy, then you will also need multiple AOChatProxy installations, because they cannot share the same configuration.

Create a file `config.properties` that looks like this:

```ini
proxyPortNumber=9993
serverAddress=chat.d1.funcom.com
serverPortNumber=7105
spamBotSupport=true

slave1_username=Botaccount
slave1_password=Botpassword
slave1_characterName=raidbot1
slave2_username=Botaccount
slave2_password=Botpassword
slave2_characterName=raidbot2
```

If your bot is for RK19, replace the port `7105` with `7106`. You can add as many slave-bots as you want to. Note that you do *not* need to at your main bot's credentials in here as they will be configured in Nadybot, not in the AOChatProxy.

Then start the proxy by executing the `run.sh` that comes with it.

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
ExecStart=/usr/bin/env java \
    -cp "./:./lib/*" com.jkbff.ao.chatproxy.Program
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

For easy setup, I am providing a docker/podman image that you can use to run AOChatProxy: `quay.io/nadyita/aochatproxy:2.6`. Like all my other images, this one is also configured via environment variables:

```shell
/usr/bin/podman run \
    --rm \
    -e AO_USERNAME=Nadybot \
    -e AO_PASSWORD=p4ssw0rd \
    -e AO_CHARNAME=Nadybot1 \
    -e AO_CHARNAME_2=Nadybot2 \
    -e AO_CHARNAME_3=Nadybot3 \
    -e AO_CHARNAME_4=Nadybot4 \
    quay.io/nadyita/aochatproxy:2.6
```

This will start 4 bots, Nadybot1, 2, 3 and 4, all on the same account and with the same password.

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
        --env-file /path/to/my/config \
        -p 127.0.0.1:9993:9993/tcp \
        quay.io/nadyita/aochatproxy:2.6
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

Download the latest `AOChatProxy-x.y.zip` from [its release-page](https://github.com/Budabot/AOChatProxy/releases/latest) and extract the content to where you want the service to reside.

If you run multiple bots that need AOChatproxy, then you will also need multiple AOChatProxy installations, because they cannot share the same configuration.

Create a file `config.properties` that looks like this:

```ini
proxyPortNumber=9993
serverAddress=chat.d1.funcom.com
serverPortNumber=7105
spamBotSupport=true

slave1_username=Botaccount
slave1_password=Botpassword
slave1_characterName=raidbot1
slave2_username=Botaccount
slave2_password=Botpassword
slave2_characterName=raidbot2
```

If your bot is for RK19, replace the port `7105` with `7106`. You can add as many slave-bots as you want to. Note that you do *not* need to at your main bot's credentials in here as they will be configured in Nadybot, not in the AOChatProxy.

Then start the proxy by executing the `run.bat` that comes with it.