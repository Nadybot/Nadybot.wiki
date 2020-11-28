# Upgrading/Changing to Nadybot

## Upgrade from Budabot 4.0, 4.1 or 4.2

1. Backup your database. Always do this. Don't assume things always work.
   * For **MySQL/MariaDB**:

      ```bash
      mysqldump <database> \
        --single-transaction \
        --quick \
        --lock-tables=false \
        -u <user> \
        -p \
        > <file to backup to>
      ```

   * For **SQLite**: Just stop the bot and copy the database file
2. Download the latest Nadybot zip bundle from the [Release Page](https://github.com/Nadybot/Nadybot/releases/latest).
3. Extract the bundle **into a new directory**. Never extract it over the old Budabot installation or you will have a broken installation beyond repair. You have been warned.
4. Copy your old Budabot configuration file (usually in `Budabot/conf/config.php`) into `Nadybot/conf/config.php`.
5. Replace the config option for `$vars['module_load_paths']` to look like this:

   ```php
   $vars['module_load_paths'] = [
       './src/Modules',
       './extras'
   ];
   ```

6. Either copy your old SQLite database to the Nadybot directory equivalent of the Budabot installation, or simply ensure your MySQL/MariaDB server is started
7. If you have any custom modules in `Budabot/extras/`, don't copy them to `Nadybot/extras/` yet.
8. Start the Nadybot by either running `chatbot.sh` (Linux/macOS) or `chatbot.bat` (Windows)
9. The database will automatically be upgraded to the latest Nadybot format. If you spot any errors (not warnings!), repeat from step 3 or contact me on Discord.
10. Copy your custom modules from `Budabot/extras` to `Nadybot/extras` and restart the bot. If they aren't working, search for `namespace Budabot\User\Modules\<something>` in all `.php` files and replace it with `namespace Nadybot\User\Modules\<something>`. If that isn't helping, contact me on Discord. All modules can be made to work with little effort.

## Upgrade from Budabot older than 4.0

1. Follow the upgrade instructions of Budabot 4.0 and upgrade to Budabot 4.0 first. You cannot upgrade to Nadybot without going via Budabot 4.0.
2. Follow the instructions for [Upgrading from Budabot 4.0](#upgrade-from-budabot-40-41-or-42).

## Switching from BeBot 0.6.8 or later

This is currently being worked on, but nothing working as of yet.
