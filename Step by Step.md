# Ubuntu 18.04 + 20.04

## Video

Open [Soju's Youtube video](https://youtu.be/e6T4Mjfr1ew) for a video explanation based on this guide.

## Install PHP 7.4 (for Ubuntu 18.04)

Ubuntu 18.04 ships with PHP 7.2 by default. Nadybot needs PHP 7.4 or later, so we need to add a PPA that provides us with PHP 7.4:

```bash
sudo apt-get update
sudo apt -y install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt -y install php7.4
```

## Install PHP 7.4 (for Ubuntu 20.04)

```bash
sudo apt-get update
sudo apt -y install php7.4
```

## Checkout the sourcecode

Now that you have PHP 7.4 installed, we need the sourcecode of the bot, so you can actually run it.

```bash
git clone https://github.com/Nadybot/Nadybot.git
cd Nadybot
```

### Stable or Unstable?

By default, git will checkout the `unstable` branch of Nadybot. This is where the development happens and it might, as the name suggests, not always be 100% stable. Usually, things stay in here for several weeks until they are considered stable enough to be moved over to the stable branch.

If you don't want the latest and greatest features, but only stable releases, you will need to switch to the `stable` branch by running

```bash
git checkout stable
```

Whatever branch you choose – stable or unstable – updating to the latest version of Nadybot is now a matter of running

```bash
git pull
```

in this very directory, restart your bot and you're done. That simple.

## Download PHP composer and Nadybot's dependencies

> ***Background***: Nadybot requires some external software to run. It doesn't ship with these dependencies by default, unless you are using a release .zip-file. Since we are running Nadybot from git, so we can easily stay up-to-date, we need to make sure that all these external dependencies are installed. PHP uses a program called "composer" to install the required software, so we need to download this first.

Download the latest stable composer from [https://getcomposer.org/download/](https://getcomposer.org/download/) which is always available under [https://getcomposer.org/composer-stable.phar](https://getcomposer.org/composer-stable.phar)

```bash
wget https://getcomposer.org/composer-stable.phar
```

Now run composer one time:

```bash
php composer-stable.phar install
```

Notice how it will complain about a bunch of PHP extensions that are required for the composer modules to be installed.

> ***Background***: PHP extensions are part of the PHP programming language that, depending on your Linux distribution, may or may not already be installed. These are different from PHP modules, which are written in PHP, because you need to install PHP extensions via your package manager `apt-get` / `apt`. So it  can sometimes be hard to find how Ubuntu called the package the contains a certain PHP extension.

Among a lot of messages, you will see that you are missing the following PHP extensions:

* ext-sqlite3
* ext-curl
* ext-pdo_sqlite
* ext-pdo_mysql
* ext-mbstring
* ext-bcmath
* ext-simplexml
* ext-dom

In Ubuntu, these are provided by the following packages:

```bash
sudo apt-get install -y php7.4-{sqlite3,curl,mysql,mbstring,bcmath,xml,zip}
```

Now run `php composer-stable.phar install` again and wait for it to finish. This time, it should finish without errors. Ignore any warnings you might see, they are not important to us.

## Setting up the bot

Now start the bot for the first time:

```bash
./chatbot.sh
```

It will detect that you don't have a configuration yet and guide you through your initial configuration by asking you questions like username, password and the name of the bot. Additionally, you will also need to provide the name of a SuperAdmin, which usually is your main character.

You should say yes to having all modules enabled by default. Do not choose manual database setup, but instead go with the default for now.

Once entered, the bot will automatically restart and finish setting up.

Once it's done, you should see a line looking like this:

```text
2021-03-18 15:20:05.188 INFO  >>> You can now configure this bot at http://127.0.0.1:8080/
2021-03-18 15:20:05.188 INFO  >>> Login with username "Nady" and password "fa81f5a8477ebc095af84a91"
```

Now, open your browser at [http://127.0.0.1:8080/](http://127.0.0.1:8080/) and login with the name and password shown, of course without the quotes.

This will take you to NadyUI, the web-frontend of the bot, which will make it much, much easier to configure and finish setting up your bot.

The way you started your bot (via `chatbot.sh`), it will automatically restart until you send it a `shutdown` command, or keep pressing `ctrl+c` until it eventually stops.

By default, the bot will also spawn a command-line console for interacting with the bot as Superadamin. Try it out, you can just enter commands in the bot window as if you were in the game. You just don't need the `!`, because you cannot chat from this console - only enter commands.
Try it out, run some `whois nady` or something like that.
