Starting with Nadybot 5.0, the old `RAID_MODULE` was renamed `LOOT_MODULE`, because there were actually no commands to manage a raid, but rather to flatroll loot and loot lists to add loot from. The new `RAID_MODULE` is modelled after what we used at Hodorraid but also borrowed some ideas from tnet.

# Basic concepts

The raid module revolves around a large group of people (henceforth called `raid`) that does stuff together. Everyone who wants to join the group must `!raid join` on the bot, so the raid leader/admin can then check if everyone is with them.

If you want to use them, the module also provides you with everything needed to auction items to the raid force: rewarding people with points, manipulating them, etc.

The module provides you with 6 new ranks (3 raid leader ranks and 3 raid admin ranks) to assign rights tot he different raid commands. The basic idea is that the raid leaders have all the rights to manage raids and admins have additional rights to directly manipulate a raider's raid points. Also, each raid rank allows that person to promote other people to one rank below them. But, of course, you are free to not use the ranks at all or to use them for something else.

The `RAID_MODULE` is designed to be used purely in the private channel of the not due to the rate limits which are enforced on the org channel via tell.

# Joining and leaving the raid

When the raid is started, it will by default continuously inform people in the private channel that a raid is running and give a link to join