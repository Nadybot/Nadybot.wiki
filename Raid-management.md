# The `RAID_MODULE`

Starting with Nadybot 5.0, the old `RAID_MODULE` was renamed `LOOT_MODULE`, because there were actually no commands to manage a raid, but rather to flatroll loot and loot lists to add loot from. The new `RAID_MODULE` is modelled after what we used at Hodorraid but also borrowed some ideas from tnet.

## Basic concepts

The raid module revolves around a large group of people (henceforth called `raid`) that does stuff together. Everyone who wants to join the group must `!raid join` on the bot, so the raid leader/admin can then check if everyone is with them.

If you want to use them, the module also provides you with everything needed to auction items to the raid force: rewarding people with points, manipulating them, etc.

The module provides you with 6 new ranks (3 raid leader ranks and 3 raid admin ranks) to assign rights tot he different raid commands. The basic idea is that the raid leaders have all the rights to manage raids and admins have additional rights to directly manipulate a raider's raid points. Also, each raid rank allows that person to promote other people to one rank below them. But, of course, you are free to not use the ranks at all or to use them for something else.

The `RAID_MODULE` is designed to be used purely in the private channel of the not due to the rate limits which are enforced on the org channel via tell.

## Managing the raid

### `!raid start`
The raid is started with `!raid start <description>`. A raid must always have a description, whether you want to or not.

Once started, the person who started it will automatically join the raid. The bot will by default continuously inform people in the private channel that a raid is running and give a link to join. Let's start an APF raid:

![!raid start example](img/raid-start.png)

In that link, you can also see whether the raid is open (meaning: people can join with `!raid join`) or locked (only a raid leader can add them) as well as if and how points are given for this raid. You can not configure anything but the description when starting the raid. All other parameters are pulled from the default settings which you can see with [`!config RAID_MODULE`](#settings)

### `!raid desc <description>`

In order to change the raid's *current* description, use `!raid desc S35 -> S28 -> S13 @ 18:30 UTC`.

### `!raid lock` / `!raid unlock`

To prevent people from joining your raid on their own, you should lock the raid before stepping.
This way, people can only "join" if a raid leader `!raid add`s them to the raid manually.

You do this to prevent people from receiving raid rewards without actually being there.

When the raid is locked, the raid announcement changes to
![Nadybot: Raid is running: Testraid :: raid is locked.](img/raid-lock.png)

If you want people to join the raid on their own again, use `!raid unlock` to open it up again.

### `!raid spp <second>`

If you want the members of your raid to receive points for sole participation (e.g. to compensate for waiting or during tower wars), you can enable the [Give raid points based on duration of participation](#give-raid-points-based-on-duration-of-participation) option.

If you want to only use this way of giving points on several occasions, you can use w.g. `!raid spp 90` to give 1 raid point every 90 seconds.

### `!raid announcement <seconds>|off`

To change how often the bot announces the raid on the private chat, use `!raid announce 30` for real spam, or `raid announce off` to turn it off.

### `!raid notin`

This sends a warning to everyone in the bot's private channel who is not in the raid, or has left the raid.

Usually, you run this before locking the raid, so people who forgot to join get a warning and can then `!raid join`.

![`!raid notin` example](img/raid-notin.png)

### `!raid add <player>`

Use this to add someone to the raid who forgot to join or who you kicked, because they were not eligible to receive points given with `!raid reward`.

### `!raid kick <player>`

Use this to remove someone from the raid. Usually people get removed from the raid, because they are afk, died or simply aren't there when a mob was killed and the raiders should get points for the kill.

You then `!raid kick` them, `!raid reward` the raidforce and `!raid add` them once they are back.

## Settings

![All RAID_MODULE settings](img/raid-settings.png)

### Add raid initiator to the raid

If set, the person who started the raid will automatically join the raid.

### Allow auctions only for people in the raid

If this is set, auctions are only available when a raid is running and only people who joined the raid will be allowed to bid. This does not affect the `!raffle` or `!loot` command!

### Announce the raid periodically

If this is enabled, the the bot will periodically announce a message like this:
![Raid is running: APFs @ 18:00 UTC :: click to join](img/raid-announcement-msg.jpg)

### Announcement interval

If the [Announce the raid periodically](#announce-the-raid-periodically) option is enabled, this specifies the interval between 2 consecutive raid announcements.

**Note**: The bot will never announce the raid if there hasn't been any messages on the private chat since the last announcement in order to prevent spam.

### Bidding grace period

When bidding, timing is essential. To prevent someone from "sniping" a high order a second before the end and leaving people without time to react, this setting specifies the minimum time that is always available after someone raised the current bid.

**Example**: If this setting is at 10s, then, if someone raised the offer 5s before the end, the auction is extended, so it will end after 10s instead of 5s.

### Duration for auctions

This is the default duration after which auctions will end unless they are extended by the [Bidding grace period](#bidding-grace-period).

### Give raid points based on duration of participation

If this is enabled, then newly created raids will automatically have a raid point ticker enabled that will give everyone who joined raid points.
The interval between giving 1 point is configured with the [Point rate, in seconds](#point-rate-in-seconds) setting.

### How many raiders to show in top list

The `!points top` command shows the top 25 people point-wise by default. Use this setting if you want to show more or less than 25 people.

### Name of the raid admin/leader rank X

This allows you to configure the names of the 6 new access levels the module brings.
This is only relevant as it's shown in the `!online` list, it doesn't change anything rights-wise.

### Point rate, in seconds

If the setting [Give raid points based on duration of participation](#give-raid-points-based-on-duration-of-participation) is enabled, this configures how often people in the raid will get 1 point. If the point rate is set to 90s, then all raiders will get 1 raid point each 90 seconds.

### Refund tax in percent

When giving back points after an auction with the `!bid refund` command (usually used, because someone accidentally bid on something or figured they already had it after the auction was over), by default, 10% of the spent points (rounded up) won't be reimbursed. This setting let's you configure how high the tax percentage should be.

### Share raid points across all alts

Enable this if you want all alts and the main of an account to have combined raid points to bid with. Disable this if you want all alts to keep their separate raid points and bid with their own ones.

**Note**: Changing this setting will *not* affect the current state of raid points. It will *not* automatically combine or split the raid points, so only set this once and then never touch it again.

### Show the name of the top bidder during the auction

If this is enabled, then the name of the person with the highest bid will be shown for everyone to see. Turning this off will only show how high the current top bid is, not the name of the bidder.
The only reason you want to turn this off is to prevent people from deliberately bidding against a person  they don't like. Not knowing who the current top bidder is makes this impossible. An example auction looks like this:

![Example anonymous auction](img/anonymous-auction.png)

**Note**: When this setting is disabled, the top bidder will receive a tell that their bid is the highest and also when someone else placed a higher bid.

### Show the names of the rival bidders

Usually, when someone is bidding more in an auction than the current bid, but less than what the top bidder placed as their maximum bid, you only see that the bid goes up, but not who made it go up.

Enabling this option will show the name of the person who raised the current bid.

![Example anonymous auction](img/open-rival-auction.png)

The only reason you want to turn this on is to prevent people from deliberately bidding against a person  they don't like without actually needing the item. It will expose them at the cost of anonymity.
