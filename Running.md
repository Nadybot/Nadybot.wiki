# Running the bot

Main development for Nadybot takes place on Linux, but we recently got some Windows VMs and were able to verify that Nadybot works on Windows, but we did not test it as much as we usually would on Linux.

Since Nadybot does not ship PHP due to licensing reasons, we created a Powershell script to take care of the installation for you. More about that at the bottom of the page.

So if you are under Windows, some things might not work, but please get in touch if they do not and we will be able to fix them.

## Installation

There are three ways that you can obtain Nadybot:

* Release Archives (recommended for inexperienced users)
* Latest Development
* Cloning the Repository (recommended for developers).

### Release Archives

You can download the latest stable version from link below. If you want the most stable version, choose the latest release.  If you want to test some of the newest features, choose an rc, alpha or beta release.

<https://github.com/Nadybot/Nadybot/releases>

### Latest Development

You can download the very latest unstable or stable version from the link below. Note that this version is a development version, may not have been tested thoroughly, and may contain bugs.

* <https://github.com/Nadybot/Nadybot/archive/unstable.zip>
* <https://github.com/Nadybot/Nadybot/archive/stable.zip>

### Cloning The Repository

Alternatively you can clone the Nadybot git repository. The advantage to doing this is that as new changes are committed you can simply do `git pull` to pull those changes into your copy. Note that you have the choice between the stable and the unstable brand, so it's up to you if you want features faster or are more after stability.
If you are planning on developing on Nadybot, we recommend that you use this method and always work on the unstable branch.

<https://github.com/Nadybot/Nadybot.git>

## Running Nadybot

We support running the bot either directly, or in a container via Docker or Podman.

### Regular setup

Nadybot requires PHP version 7.4 or higher to run, because we make use of a lot of features that were added in 7.4. If you don't have PHP 7.4 installed, running on Docker might just be your thing.

Before you are able to run the bot, you need to install the required composer packages:

```bash
composer install --no-dev
composer dumpautoload --no-dev
```

If you don't have composer installed, read up how to get it on <https://getcomposer.org/download>.

To start the bot, run the `chatbot.bat` file (on Linux run the `chatbot.sh` file). If it is your first time running the bot, it will take you through the configuration wizard to configure the bot. You will need to have a character name that you you want to run the bot as along with the username and password for the account that has that character. If you want to run this bot as an org bot, you will also need the EXACT org name of the org and the character that the bot runs as will need to have already been invited to the org.

On Linux, you can create a systemd unit file for the bot and have it start on system boot:

```ini
[Unit]
Description=My Cool Bot
After=network.target

[Service]
Type=simple
User=the user you want to run this as
ExecStart=/usr/bin/env php \
    /path/to/main.php \
    /path/to/config/config.php
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Note**: While it's possible to run the bot as root user, do not do it. Never. There is absolute no need to and you risk exposing your system to bad things.

### With Docker

Docker is a containerization environment available for Linux. It allows bundling the software with all its dependencies, so you are guaranteed to run a supported version of PHP with all required modules.

It exists on Windows as well, but relies on a Linux VM. Only use it on Linux, otherwise, you'll see huge performance issues.

You can use my pre-made Docker images that I provide at <https://quay.io/repository/nadyita/nadybot>. Address them as `quay.io/nadyita/nadybot`

You can then run the bot in test-mode like this:

```shell
docker run \
    --rm \
    -it \
    -e CONFIG_LOGIN=myaccount \
    -e CONFIG_PASSWORD=mypassword \
    -e CONFIG_BOTNAME=Mybot \
    -e CONFIG_SUPERADMIN=Myplayer \
    -e CONFIG_DB_TYPE=sqlite \
    -e CONFIG_DB_NAME=testdb \
    -e CONFIG_DB_HOST=/tmp \
    quay.io/nadyita/nadybot:stable
```

The database in this approach will be fresh on every start (because it's created in `/tmp` which will be created anew on every container start) and you will expose your bot's password in the process list. Only use this for testing!

A systemd service for this type of configuration, using MariaDB in another docker container as database could look like this:

```ini
[Unit]
Description=My Cool Bot
Requires=docker.service
Requires=mariadb.service
After=docker.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop "%n"
ExecStartPre=-/usr/bin/docker rm -f "%n"
ExecStart=/usr/bin/docker run \
    --rm \
    --name "%n" \
    --env-file /etc/sysconfig/mycoolbot \
    --link mariadb.service:mariadb \
    quay.io/nadyita/nadybot
ExecStop=-/usr/bin/docker stop "%n"
ExecReload=/usr/bin/docker stop "%n"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

and the corresponding configuration file in `/etc/sysconfig/mycoolbot`:

```ini
CONFIG_LOGIN=myaccountname
CONFIG_PASSWORD=mypassword
CONFIG_ORG=Myorg
CONFIG_SUPERADMIN=Mychar
CONFIG_BOTNAME=Mycoolbot
CONFIG_DIMENSION=5
CONFIG_DB_TYPE=mysql
CONFIG_DB_HOST=mariadb
CONFIG_DB_NAME=my_db_name
CONFIG_DB_USER=my_db_username
CONFIG_DB_PASS=my_db_pass_for_dbuser
#CONFIG_AMQP_SERVER=127.0.0.1
#CONFIG_AMQP_USER=guest
#CONFIG_AMQP_PASSWORD=guest
```

This prevents passwords from showing up anywhere in the process list, but make sure you set the permissions of this file to `0600`, so no one except root can see your password.

This is the recommended way to run the bot, because it allows switching between different versions with ease and guarantees that you meet all requirements.

Alternative systemd unit if you want to use a SQLite database which will be stored in `/opt/aodb` on the host system:

```ini
[Unit]
Description=My Cool Bot
Requires=docker.service
Requires=mariadb.service
After=docker.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop "%n"
ExecStartPre=-/usr/bin/docker rm -f "%n"
ExecStart=/usr/bin/docker run \
    --rm \
    --name "%n" \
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

and then change the database location in the config file to `/db`:

```ini
CONFIG_LOGIN=myaccountname
CONFIG_PASSWORD=mypassword
CONFIG_ORG=Myorg
CONFIG_SUPERADMIN=Mychar
CONFIG_BOTNAME=Mycoolbot
CONFIG_DIMENSION=5
CONFIG_DB_TYPE=sqlite
CONFIG_DB_HOST=/db
CONFIG_DB_NAME=nadybot
```

### Developing with Containers

Developing the bot using Containers (Docker, Podman, etc.) is very easy. You basically run the container and mount your local checkout over `/nadybot`.

You don't need php or composer installed for this setup since the docker image will already contain everything you need to get started.

#### Docker

```shell
docker run \
    --rm \
    -it \
    -v "$(pwd)":/nadybot \
    -e CONFIG_LOGIN=myaccount \
    -e CONFIG_PASSWORD=mypassword \
    -e CONFIG_BOTNAME=Mybot \
    -e CONFIG_SUPERADMIN=Myplayer \
    -e CONFIG_DB_TYPE=sqlite \
    -e CONFIG_DB_NAME=testdb \
    -e CONFIG_DB_HOST=/tmp \
    quay.io/nadyita/nadybot
```

#### Rootless Podman

```shell
podman run \
    --user root \
    --security-opt label=disable \
    -v "$(pwd)":/nadybot \
    --rm \
    -it \
    -e CONFIG_LOGIN=myaccount \
    -e CONFIG_PASSWORD=mypassword \
    -e CONFIG_BOTNAME=Mybot \
    -e CONFIG_SUPERADMIN=Myplayer \
    -e CONFIG_DB_TYPE=sqlite \
    -e CONFIG_DB_NAME=testdb \
    -e CONFIG_DB_HOST=/tmp \
    quay.io/nadyita/nadybot
```

## Running on Windows

### Downloading Nadybot

On Windows, we strongly recommend to use the release bundle that includes all dependencies and will save you one system-wide install. Head [here](https://github.com/Nadybot/Nadybot/releases), download the latest `bundle.zip` and extract it.

### Installing PHP

If you do not have PHP 7.4 or later installed, we advise you to either download it manually or run the Powershell script that does it for you. All you need to do in that case is open the Nadybot folder, run it, wait and confirm the Visual C++ install by hand. GIF below:

![Nadybot Windows PHP Installer](img/windows-install.gif)

### Running the bot

Nadybot ships a `chatbot.bat` file that you can double click to start the bot (as seen at the end of the GIF) and a `chatbot-loop.bat` that does essentially the same but will restart the bot infinitely.
