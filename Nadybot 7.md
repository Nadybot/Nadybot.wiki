# Migrating to Nadybot 7

Nadybot 7 is a big change in the internal API of the bot: a lot of functions are now accepting different parameters and returning different results. This is common for big version changes for programs following semantic versioning.

A new major version number also gives the coders the opportunity to remove deprecated functions, APIs, or code in general, whereas usually, there isn't much new in terms of functionality. Nevertheless, Nadybot 7 has some improvements under the hood that will make the experience better, and the bot easier to setup and configure.

## A new configuration file format

Older Nadybots were using a PHP configuration format that came all the way from Budabot. This has proven to be a problem for a lot of people not familiar with PHP syntax. We tried and discussed several config file formats (json, yaml, and toml), and finally went with supporting json, php, and toml in parallel, but prefering toml for new configs.

»Why TOML?«, you might ask? It's a typed format that is a really good fit for this bot's config, while still easy to read for everyone. Example:

```toml
[database]
type = "postgresql"
name = "nadybot"
host = "127.0.0.1"
username = "nady"
password = "sup3rs3cr3t"

[main]
login = "username"
password = "s3cr3tp4ssw0rd123"
character = "Char1"
dimension = 5

[[worker]]
character = "Char2"

[[worker]]
character = "Char3"
```

The same code in PHP is horrible in comparison, but we still support it. We also support the old config file variable names, but it's not guaranteed to be supported forever. best is to upgrade your configuration with the `!upgradeconfig` command. This will give you your current configuration as TOML, including password – yes –, so it should be pretty straightforward.

## No more AOChatProxy

Nadybot 7 uses a completely different backend to connect to the server, allowing the bot to connect with multiple accounts at the same time, without requiring the AOChatProxy. These additional proxy (or worker) characters are configured via `[[worker]]` in TOML. It accepts the same fields as the `[main]` config., but you can leave out anything that's identical to `[main]`.

Configuration examples look like this:

### Worker-config for TOML

```toml
[main]
login = "username"
password = "s3cr3tp4ssw0rd123"
character = "Char1"
dimension = 5

[[worker]]
login = "username2"
character = "Char2"
password = "s3cr3tp4ssw0rd2"

[[worker]]
login = "username3"
character = "Char3"
password = "s3cr3tp4ssw0rd3"
```

### Worker-config for PHP

```php
<?php declare(strict_types=1);
$vars['main'] = [
    'login' => "username",
    'password' => "s3cr3tp4ssw0rd123",
    'character' => "Char1",
    'dimension' => 5,
];

$vars['worker'] = [
    [
        'character' => 'Char2',
        'login' => 'mylogin',
        'password' => 'youguessedit',
    ],
    [
        'character' => 'Char3',
        'login' => 'myotherlogin',
        'password' => 'anotherone',
    ],
];
```

### Worker-config for JSON

```json
{
    "main": {
        "login": "username",
        "password": "s3cr3tp4ssw0rd123",
        "character": "Char1",
        "dimension": 5,
    },
    "worker": [
        {
            "character": "Char2",
            "login": "mylogin",
            "password": "youguessedit",
        },
        {
            "character": "Char3",
            "login": "myotherlogin",
            "password": "anotherone",
        },
    ]
}
```

By now, you've probably already guessed why we prefer TOML for configuring the bot …

Currently, the bot doesn't support all the parameters that the old AOChatProxy offered. If needed, they might be re-added later on as config switches in the bot, not in the config itself.

## Speed issues with BlockingFilesystemDriver

Nadybot 7 fully relies on Amphp3's implementation of async filesystem access. Depending on the libraries and PHP modules available on your system, the bot will automatically choose the most stable driver available.

Sadly, Amphp3's ParallelFilesystemDriver has issues on a lot of systems (Windows, Raspberry Pi), so the bot will switch to a blocking, non-async driver called `BlockingFilesystemDriver`. This is far from great, and if you can, you should leverage the power of true async filesystem access by using `libuv`.

### Installing php-uv

The solution is to use `libuv`, a cross-platform event-based filesystem- and network-layer that supports proper async access, meaning: more speed, less CPU usage. You should try to use it if possible for the best experience.

#### Installing on Raspberry Pi

Given that PHP 8.2 is the current default installation for  the Raspberry Pi, the php-uv extension can be compiled and activated like this:

```bash
apt install libuv1-dev php-dev pkg-php-tools
pecl install channel://pecl.php.net/uv-0.3.0
echo "extension=uv.so" > /etc/php/8.2/cli/conf.d/20-uv.ini
```