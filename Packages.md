# Nadybot package for easy install

## Installation

Nadybot provides packages in both RPM and DEB format. These will install Nadybot globally as a service that can start automatically when your machine boots up and also provide a small configuration utility to get you started.

This comes with the additional benefit of a system-wide, secure installation with its own, unprivileged user and easy updates via your normal tools apt, apt-get, yum or dnf.

The downside is, that the configuration tool only supports one SQLite database per bot (and not MySQL), but you can always manually change the settings later.

### Windows 10/11

I do not provide special packages for Windows, but I'm going to show how to use WSL, the Windows Subsystem for Linux, to use Ubuntu packages on Windows.

#### Install WSL

Unless you've already done so, let's install WSL. To do that, open a powershell and do

```powershell
wsl --install -d ubuntu
```

After that, you have to reboot and once the machine is up again, launch `Ubuntu` from the launcher. This can really take some time and after **several minutes**, you're being asked for username and password. Choose whatever you like, it has no impact on the bot itself.

#### Install the bot

Since the bot is just a regular Ubuntu package, start Up the `Ubuntu`-application and run this:

```bash
sudo apt -y install software-properties-common
sudo add-apt-repository -y ppa:ondrej/php
sudo add-apt-repository -y ppa:nadybot/release
sudo apt-get update
sudo apt -y install nadybot
```

Once installation is over, just type `nadybot` to start the interactive configurator. After that, it tells you to start the bot with some `systemctl`-command

#### Start the bot manually

Instead of using systemd, we want to start the bot manually. We do this with the following commands **in Ubuntu**:

```bash
cd /opt/nadybot
sudo -u nadybot php main.php /etc/config.php
```

You have to do this every time you want to start the bot. It won't automatically restart or anything.

#### Start the bot via systemd

Systemd is not enabled by default for WSL, but you can do so like this:

```bash
echo -e "[boot]\nsystemd=true" | sudo tee /etc/wsl.conf
```

Then exit Ubuntu and open it again. After that, enable the Nadybot service with

```bash
systemctl enable --now nadyboot`
```

This will ensure the service is started and kept up every time you start your `Ubuntu` program on Windows. This is by far the most convenient way.

### Ubuntu 18.04, 20.04 and 21.04

Because these Ubuntu versions don't ship with PHP 8.0, we need to enable the repository that provides it alongside with Nadybot:

```bash
sudo apt -y install software-properties-common
sudo add-apt-repository -y ppa:ondrej/php
sudo add-apt-repository -y ppa:nadybot/release
sudo apt-get update
sudo apt -y install nadybot
```

### Ubuntu 21.10 or newer

Unbuntu 21.10 and newer come with the correct PHP version packaged, so all we need to do is enable the PPA and install Nadybot:

```bash
sudo apt -y install software-properties-common
sudo add-apt-repository ppa:nadybot/release
sudo apt-get update
sudo apt -y install nadybot
```

### Raspbian based on Debian 10 or 11 (Pi3 and Pi4, 32bit + 64bit)

Because Raspbian doesn't ship with PHP 8.0 yet, we need to enable the repository that provides it alongside with Nadybot:

```bash
sudo wget -qO /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
sudo wget -qO /etc/apt/trusted.gpg.d/nadybot.asc 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0x8da89f5cec83fe50'
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
echo "deb https://ppa.launchpadcontent.net/nadybot/release/ubuntu focal main" | sudo tee /etc/apt/sources.list.d/nadybot.list
sudo apt-get update
sudo apt -y install nadybot
```

### Fedora 35+

```bash
sudo dnf copr enable nadybot/Nadybot
sudo dnf install -y nadybot
```

### openSUSE Tumbleweed

openSUSE is supported via automatic copr-builds:

```bash
zypper addrepo https://copr.fedorainfracloud.org/coprs/nadybot/Nadybot/repo/opensuse-tumbleweed/nadybot-Nadybot-opensuse-tumbleweed.repo
zypper refresh
zypper install -y nadybot
```

### CentOS 7

CentOS 7 doesn't come with PHP7.4, so we also need to enable the repository from Remi that provides us with PHP7.4

```bash
sudo yum install -y \
    https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm \
    https://rpms.remirepo.net/enterprise/remi-release-7.rpm \
    yum-plugin-copr
sudo yum -y copr enable nadybot/Nadybot
sudo yum install -y nadybot
```

### CentOS 8

CentOS 8 also doesn't come with PHP7.4, so we also need to enable the repository from Remi that provides us with PHP7.4

```bash
sudo dnf install -y \
    https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm \
    https://rpms.remirepo.net/enterprise/remi-release-8.rpm \
    'dnf-command(copr)'
sudo dnf -y copr enable nadybot/Nadybot
sudo dnf install -y nadybot
```

## Initial Configuration

The configuration file for Nadybot resides in `/etc/nadybot/config.php`.
Since it's written in PHP, it could be easy to screw up the syntax, so
I wrote a little helper tool to edit the config. Just run

```bash
nadybot
```

and you will see a little GUI that allows you to setup your bot in a minute:

### Account information

Use the arrow keys to move between the fields and press &lt;return&gt; once you have all your settings in

![nadybot config tool](img/nadybot-config-1.png)

### Dimension

Usually, you want to make a bot for Rubi-Ka and not test or 2019, so that's preselected.

![nadybot config tool](img/nadybot-config-2.png)

### Modules

If you are new to the bot, select "All", which is why it's the default. You can always change these any of these settings later by re-running `nadybot`.

![nadybot config tool](img/nadybot-config-3.png)

## Starting the bot

Once configuration is done, the bot service can be started with

```bash
sudo systemctl start nadybot
```

To view the output, do a

```bash
sudo journalctl -u nadybot -f
```

If you see any errors that might be related to your configuration, run the `nadybot` command again.

Otherwise, you should, at some point, see a message that says

```text
[ INFO] All Systems ready!
[ INFO] [Nadybottest] Nadybottest: Nadybot 6.0.0 is now online.
[ INFO] [Nadybottest] Nadybottest: Checking for new NadyUI release...
[ INFO] >>> You can now configure this bot at http://127.0.0.1:8080/
[ INFO] >>> Login with username "Nady" and password "bc10386bf131bbc2225f251f"
```

This means, the bot is up and running and you can configure it with NadyUI at [the given address.](http://127.0.0.1:8080/) with the given username and password.

> **Note:** The default settings only allow configuration via the webfrontend if you run the bot on your local machine, not if you are installing remotely via SSH.

## Automatic start after each boot

If you are happy with your configuration, you can tell your OS to automatically start the bot on each reboot with

```bash
sudo systemctl enable nadybot
```

## Running multiple bots

The packages also supports running multiple bots with just 1 installation.

Let's setup another bot, "Nadyraid", by copying your `/etc/nadybot/config.php` to `/etc/nadybot/nadyraid.php`:

```bash
sudo cp /etc/nadybot/config.php /etc/nadybot/nadyraid.php
```

Then, because my tool doesn't support it yet, open that file in your favorite editor as root, change the settings and save.

To run "Nadyraid", you can now start

```bash
sudo systemctl start nadybot@nadyraid
```

where "nadyraid" is the name of the filename you choose, just without the `.php` at the end.

Once you are happy with that configuration, just

```bash
sudo systemctl enable nadybot@nadyraid
```

and the bot will also start on boot.

You can create any number of bots this way and they will only share the cache, not any personal data or even databases.
