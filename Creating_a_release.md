# How to create a Nadybot release

1. Edit src/Core/BotRunner.php to the latest release
2. Update changelogs:
   1. `docs/releasenotes.txt`
   2. `packages/rpm/nadybot.spec.rpkg`
   3. `debian/changelog`
3. git commit the changes without a version tag
4. Create a new release on GitHub unstable branch with proper tag
5. Merge unstable into stable
6. Create the RPM package: `rpkg --path packages/rpm build nadybot/Nadybot`
7. Create the Ubuntu/Debian build:
   1. `cd debian/; build.sh <release>`
   2. `cd transfer`
   3. `dput ppa:nadybot/release`
8.  Wait for the releases to finish and copy the Ubuntu version over
9.  Announce new release on Discord, optionally on Reddit/AO forums
