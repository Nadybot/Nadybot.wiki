# How to create a Nadybot release

1. Edit `src/Core/BotRunner.php` to the latest release
2. Edit `html/api.json` to the latest release or create a new version with `php generateApiDoc.php > html/api.json`
3. If new composer modules are required, check for them in the BotRunner.php
4. Update changelogs:
    1. Review `CHANGELOG.md`
    2. `packages/rpm/nadybot.spec.rpkg` (make sure to edit `release`!)
    3. `debian/changelog`
5. git commit the changes without a version tag
6. Create a new release on GitHub **unstable** branch with proper tag
7. Merge unstable into stable
8. `git pull` the new tags into the local checkout
9. Create the RPM package: `rpkg --path packages/rpm --config rpkg.user_macros=rpkg.macros build nadybot/Nadybot`
10. Create the Ubuntu/Debian build:
    1. `cd debian; ./build.sh <release>`
    2. `cd transfer`
    3. `dput ppa:nadybot/release`
11. Wait for the releases to finish and copy the Ubuntu version over
    1. Check [Launchpad](https://launchpad.net/~nadybot/+archive/ubuntu/release/+packages)
    2. Check [copr](https://copr.fedorainfracloud.org/coprs/nadybot/Nadybot/builds/)
    3. [Copy versions](https://launchpad.net/~nadybot/+archive/ubuntu/release/+copy-packages)
12. Announce new release on Discord, optionally on Reddit/AO forums
