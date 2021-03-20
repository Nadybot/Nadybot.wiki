# Linux Example Setups

I want to give you some example setups for copy, paste and change on this page. All examples are purely written for systemd.

## Simple org bot

This is a simple orgbot for an org with less than 1000 org members, using an SQLite database. This one is run as user `orgbot`:

`~/.config/systemd/user/orgbot.service`:

```ini
[Unit]
Description=Orgbot
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/orgbot/nadybot
ExecStart=/usr/bin/env php \
    /home/orgbot/Nadybot/main.php \
    /home/orgbot/Nadybot/config/config.php
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Simple org bot with podman

Same as above, just with Podman and no other config files required.

`~/.config/systemd/user/orgbot.service`:

```ini
[Unit]
Description=Orgbot
After=network.target

[Service]
Type=simple
ExecStartPre=-/usr/bin/podman stop "%n"
ExecStartPre=-/usr/bin/podman rm -f "%n"
ExecStartPre=-/usr/bin/podman rm --storage "%n"
ExecStartPre=/usr/bin/podman pull quay.io/nadybot/nadybot:unstable
ExecStart=/usr/bin/podman run \
        --rm \
        --name "%n" \
        --security-opt label=disable \
        --userns keep-id \
        --user %U:%G \
        -p 8080 \
        --env-file /home/orgbot/.config/orgbot/bot \
        -v /home/orgbot/data/db:/nadybot/data/db \
        -v /home/orgbot/data/cache:/nadybot/cache \
        -v /home/orgbot/data/html:/nadybot/html \
        quay.io/nadybot/nadybot:unstable
ExecStop=-/usr/bin/podman stop "%n"
ExecStopPost=-/usr/bin/podman rm -f "%n"
ExecReload=/usr/bin/podman stop "%n"
Restart=always
RestartSec=5
StartLimitInterval=0

[Install]
WantedBy=multi-user.target
```

`/home/orgbot/.config/orgbot/bot`:

```ini
CONFIG_LOGIN=Account
CONFIG_PASSWORD=p4ssw0rd
CONFIG_BOTNAME=Orgbot
CONFIG_ORG=My Little Org
CONFIG_DIMENSION=5
CONFIG_SUPERADMIN=Nady
CONFIG_DB_TYPE=sqlite
CONFIG_DB_HOST=/nadybot/data/db
CONFIG_DB_NAME=nadybot.db
```

## Raidbot with MariaDB database and proxy in podman

All services are running as the user `raidbot`. Port 8080 is exposed to `127.0.0.1:8080`, so if you want to be able to access the web interface, you will also need something like an Nginx reverse proxy in front of that.

`/home/raidbot/.config/systemd/user/bot.service`:

```ini
[Unit]
Description=Raidbot bot wrapper
After=network-online.target

[Service]
Type=oneshot
TimeoutStartSec=300
ExecStartPre=-/usr/bin/podman pod stop "%n"
ExecStartPre=-/usr/bin/podman pod rm -f "%n"
ExecStart=/usr/bin/podman pod create \
        --name "%n" \
        -p 8080:8080/tcp \
        --infra
ExecStop=/usr/bin/podman pod rm -f "%n"
ExecReload=/usr/bin/podman pod stop "%n"
Restart=no
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

`/home/raidbot/.config/systemd/user/mariadb.service`:

```ini
[Unit]
Description=MariaDB Server
Requires=bot.service
After=bot.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/podman stop "%n"
ExecStartPre=-/usr/bin/podman rm -f "%n"
ExecStart=/usr/bin/podman run \
        --rm \
        --pod "bot.service" \
        --name "%n" \
        --env-file /home/raidbot/.config/raidbot/mariadb \
        -v /home/raidbot/mariadb:/var/lib/mysql:z \
        mariadb:10.3
ExecStop=-/usr/bin/docker podman "%n"
ExecStopPost=-/usr/bin/podman rm -f "%n"
ExecReload=/usr/bin/podman restart "%n"
Restart=always

[Install]
WantedBy=multi-user.target
```

`/home/raidbot/.config/systemd/user/aochatproxy.service`:

```ini
[Unit]
Description=AOChatProxy
Requires=bot.service
After=bot.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/podman stop "%n"
ExecStartPre=-/usr/bin/podman rm -f "%n"
ExecStartPre=/usr/bin/podman pull quay.io/nadyita/aochatproxy:2.6
ExecStart=/usr/bin/podman run \
        --rm \
        --pod "bot.service" \
        --name "%n" \
        --env-file /home/raidbot/.config/raidbot/aochatproxy \
        quay.io/nadyita/aochatproxy:2.6
ExecStop=-/usr/bin/podman stop "%n"
ExecStopPost=-/usr/bin/podman rm -f "%n"
ExecReload=/usr/bin/podman stop "%n"
Restart=always

[Install]
WantedBy=multi-user.target
```

`/home/raidbot/.config/systemd/user/raidbot.service`:

```ini
[Unit]
Description=Raidbot Bot
Requires=bot.service
Requires=aochatproxy.service
Requires=mariadb.service
After=bot.service
After=aochatproxy.service
After=mariadb.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/podman stop "%n"
ExecStartPre=-/usr/bin/podman rm -f "%n"
ExecStartPre=-/usr/bin/podman rm --storage "%n"
ExecStartPre=/usr/bin/podman pull quay.io/nadybot/nadybot:unstable
ExecStart=/usr/bin/podman run \
        --rm \
        --name "%n" \
        --pod "bot.service" \
        --security-opt label=disable \
        --userns keep-id \
        --user %U:%G \
        --env-file /home/raidbot/.config/raidbot/bot \
        -v /home/raidbot/data/html:/nadybot/html \
        -v /home/raidbot/data/cache:/nadybot/cache \
        quay.io/nadybot/nadybot:unstable
ExecStop=-/usr/bin/podman stop "%n"
ExecStopPost=-/usr/bin/podman rm -f "%n"
ExecReload=/usr/bin/podman stop "%n"
Restart=always
RestartSec=5
StartLimitInterval=0

[Install]
WantedBy=multi-user.target
```

`/home/raidbot/.config/raidbot/mariadb`:

```ini
MYSQL_ROOT_PASSWORD=123456
```

`/home/raidbot/.config/raidbot/aochatproxy`:

```ini
AO_USERNAME=Nadyraid
AO_PASSWORD=supers3cr3t
AO_CHARNAME=Nadyraid1
AO_CHARNAME_2=Nadyraid2
AO_CHARNAME_3=Nadyraid3
AO_CHARNAME_4=Nadyraid4
```

`/home/raidbot/.config/raidbot/bot`:

```ini
CONFIG_LOGIN=Nadyraid
CONFIG_PASSWORD=supers3cr3t
CONFIG_BOTNAME=Nadyraid
CONFIG_DIMENSION=5
CONFIG_SUPERADMIN=Nady
CONFIG_DB_TYPE=mysql
CONFIG_DB_HOST=127.0.0.1
CONFIG_DB_NAME=nadyraid
CONFIG_DB_USER=nadyraid
CONFIG_DB_PASS=123456
CONFIG_USE_PROXY=1
```
