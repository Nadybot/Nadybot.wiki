Starting with Nadybot 5.0, the old `RAID_MODULE` was renamed `LOOT_MODULE`, because there were actually no commands to manage a raid, but rather to flatroll loot and loot lists to add loot from. The new `RAID_MODULE` is modelled after what we used at Hodorraid but also borrowed some ideas from tnet.

# Basic concepts

The raid module revolves around a large group of people (henceforth called `raid`) that does stuff together. Everyone who wants to join the group must `!raid join` on the bot, so the raid leader/admin can then check if everyone is with them.

If you want to use them, the module also provides you with everything needed to auction items to the raid force: rewarding people with points, manipulating them, etc.

The module provides you with 6 new ranks (3 raid leader ranks and 3 raid admin ranks) to assign rights tot he different raid commands. The basic idea is that the raid leaders have all the rights to manage raids and admins have additional rights to directly manipulate a raider's raid points. Also, each raid rank allows that person to promote other people to one rank below them. But, of course, you are free to not use the ranks at all or to use them for something else.

The `RAID_MODULE` is designed to be used purely in the private channel of the not due to the rate limits which are enforced on the org channel via tell.

# Managing the raid

## `!raid start`
The raid is started with `!raid start <description>`. A raid must always have a description, whether you want to or not.

Once started, the person who started it will automatically join the raid. The bot will by default continuously inform people in the private channel that a raid is running and give a link to join. Let's start an APF raid:

![!raid start example](img/raid-start.png)

In that link, you can also see whether the raid is open (meaning: people can join with `!raid join`) or locked (only a raid leader can add them) as well as if and how points are given for this raid. You can not configure anything but the description when starting the raid. All other parameters are pulled from the default settings which you can see with `!config RAID_MODULE`

## Settings

![All RAID_MODULE settings](img/raid-settings.png)

* **Add raid initiator to the raid**: If set, the person who started the raid will automatically join the raid.
*  **Allow auctions only for people in the raid**: If this is set, auctions are only available when a raid is running and only people who joined the raid will be allowed to bid. This does not affect the `!raffle` or `!loot` command!
*  **Announce the raid periodically**: If this is enabled, the the bot will periodically announce a message like this:
![Raid is running: APFs @ 18:00 UTC :: click to join](img/raid-announcement-msg.jpg)
* **Announcement interval**: if the last option is enabled, this specifies the interval between 2 consecutive raid announcements. The bot will never announce if there wasn't any message on the private chat since the last announcement in order to prevent spam.
* **Bidding grace period**: When bidding, timing is essential. To prevent that someone "snipes" a high order in 1s before the end and people don't have time to react, this setting specifies the time that is always available after someone raised the current bid. So if this setting is at 10s, then, if someone raised the offer 5s before the end, the auction is extended, so it will end after 10s instead of 5s.
* **Duration for auctions**: This is the default duration after which auctions will end unless they are extended by the bidding grace period.
* **Give raid points based on duration of participation**: If this is enabled, then newly created raids will automatically have a raid point ticker enabled that will give everyone who joined raid points. The interval between giving 1 point is configured with *Point rate, in seconds*.
