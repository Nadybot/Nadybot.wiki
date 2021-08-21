# Upgrading/Changing to Nadybot

## Upgrade from an older Nadybot release

### Using release bundles

1. Extract the new `nadybot-bundle-X.X.X.zip` into a new directory.
   Make sure you **don't extract it over your old release** - sometimes
   we have to delete files.
2. Copy your configuration from the `conf` directory of your old installation
   to your new installation.
3. (optional) If you are running an SQLite database, copy it from the
   `data` directory of your old installation to your new installation.
4. (optional) If you are running the bot on Windows, copy the `php` directory
   of your old installation to your new installation.
5. Run the bot from the new installation directory
6. Delete old installation if all runs well

### Using RPM or DEB packages

1. Just use your regular package manager to upgrade the installation

### Using git

1. `git fetch`
2. Either
   1. `git checkout 5.1.2` to switch to the 5.1.2 release
   2. or `git pull` to update if you are on stable or unstable branch
3. `composer install`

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

I wrote an export-module for BeBot that allows you to export the important data to a movable file and later import this data in Nadybot.

No configuration or customization is preserved, because the bots are too different to do that.

1. You have to install the matching package version from [https://pkg.aobots.org/packages/BeBot-Export](https://pkg.aobots.org/packages/BeBot-Export) to your current BeBot installation.
2. Once installed, you can run `!export fulldump` which will create a pretty complete dump of all the movable data of your BeBot at `export/fulldump.json`. Your BeBot isn't needed from now on.
3. Install and start Nadybot, but don't add any members other than the configured Superadmin.
4. Run `!config mod PACKAGE_MODULE enable all`, followed by `!package install EXPORT_MODULE` on Nadybot and restart the bot.
5. Copy the `fulldump.json` from BeBot to `data/exports/fulldump.json` on Nadybot.
6. Read the help page for the import-command and run the importe with something like
`!import fulldump member=member leader=raid_leader_2 admin=mod superadmin=admin owner=admin` or
`!import fulldump member=member leader=raid_leader_2 admin=raid_admin_2 superadmin=admin owner=admin`
depending on your configuration.
7. Restart Nadybot and configure it to your needs.

This isn't widely tested, so if anything isn't working, please let me know.

## Switching from release bundles to git

Use this if you currently use one of the Nadybot release bundles (zip files), but would like the benefit of easy upgrades via `git pull`.

This assumes you are currently using Nadybot 5.1.2 from a release bundle, so if you are actually using a different version, change the version in step 5 accordingly. It will upgrade you to the stable branch, so all further upgrading will just be running `git pull` with the occasional `composer install` if modules are missing.

1. Change into your Nadybot directory
2. `git init --initial-branch unstable`
3. `git remote add origin https://github.com/Nadybot/Nadybot.git`
4. `git fetch`
5. `git reset 5.1.2 --hard`
6. `git branch --set-upstream-to=origin/unstable unstable`
7. `git checkout stable`
