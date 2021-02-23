# The `RAID_MODULE`

- [Basic concepts](#basic-concepts)
- [The new ranks](#the-new-ranks)
- [Managing the raid](#managing-the-raid)
- [Giving and taking points](#giving-and-taking-points)
- [Pre-defined raid rewards](#pre-defined-raid-rewards)
- [Logging](#logging)
- [Auctions](#auctions)
- [Punishment by blocking](#punishment-by-blocking)
- [Settings](#settings)

Starting with Nadybot 5.0, the old `RAID_MODULE` was renamed `LOOT_MODULE`, because there were actually no commands to manage a raid, but rather to flatroll loot and loot lists to add loot from. The new `RAID_MODULE` is modelled after what we use at Hodorraid but also borrowed some ideas from tnet and external input from raid-leader's wishlists.

## Basic concepts

The raid module revolves around a large group of people (henceforth called `raid`) that does stuff together. Everyone who wants to join the group must `!raid join` on the bot, so the raid leader/admin can then check if everyone is with them.

Raid Leaders and Raid Admins will then award points for kills and/or raid participation which the raiders can then use to bid on auctioned loot.

If you want to use this feature, the module also provides you with everything needed to auction items to the raid force: rewarding people with points, manipulating them, etc.

The module provides you with 6 new ranks (3 raid leader ranks and 3 raid admin ranks) to assign rights tot he different raid commands. The basic idea is that the raid leaders have all the rights to manage raids and admins have additional rights to directly manipulate a raider's raid points. Also, each raid rank allows that person to promote other people to one rank below them. But, of course, you are free to not use the ranks at all or to use them for something else.

**Note**: The `RAID_MODULE` is designed to be used purely in the private channel of the bot due to the rate limits which are enforced on the org channel via tell.

## The new ranks

As already said before, enabling the `RAID_MODULE` gives you 6 new ranks to assign rights to, so you should have plenty of freedom to adjust the bot to your needs.

You may find 6 ranks to be overkill, but keep in mind that you don't have to use them or all or them. If you only want 1 Leader and 1 Admin rank, just rename the ranks accordingly and don't promote anyone to the other ranks. As simple as that.

Raid ranks will be shown in the whois, so players know who they need to nag in order to get a raid running.

![raid rank example](img/raidrank-online-example.png)

You are completely free to change the names of all 6 ranks as explained in the setting [Name of the raid/admin leader rank X](#name-of-the-raid-adminleader-rank-x)

So if you want your Raid Leader 1 rank to be called "Raid organizer" or "Noob L33t", then you can do just that and the system will play along and display the rank everywhere.

### `!raidleader add <player> [<rank>]`

Use this to promote &lt;player&gt; to raid leader. If you add the optional &lt;rank&gt;, you can directly promote or demote someone to one of the sub-ranks (1 to 3).

![raid rank example](img/raidrank-example-1.png)

Instead of "add", you can also use "promote", but it might confuse things a bit, because you can also use this command to demote someone:

![!raid rank example 2](img/raidrank-example-2.png)

**Note**: You can only manipulate a player's rank if theirs is lower than your own and only up until, but excluding your own rank. So a Raid Leader 2 can promote someone up to Raid Leader 1.

### `!raidleader rem <player>`

To remove someone from the Raid Leader position (any of the 3), just use this.

### `!raidadmin add <player> [<rank>]`

This is the same as [!raidleader add &lt;player&gt;](#raidleader-add-player-rank), just for Raid Admin ranks.

### `!raidadmin rem <player>`

To remove someone from the Raid Admin position (any of the 3), just use this.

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

### `!raid comments`

If there are any raid notes/comments about a player in the raid, this command will list them.

Did player X use AoE damage on seekers? Did player Y not do a good job at calling? Comment on that with `!raid comment add <player> <note>`, so every raid leader can then see that when they run `!raid comments`.

## Giving and taking Points

The loot gods giveth and the loot gods taketh. So treat your raid leaders with respect ;o)

Points are either given to the whole raidforce with `raid reward` or to individual players with `points add`. The latter command is usually reserved for raid admins to prevent misuse.

### `!raid reward <points>`

If you want to reward everyone currently in the raid with raid points, use `raid reward 25` to give 25 points to all raiders.

How much points each kill gives is usually decided by the people running the raid bot. 25 seems few to some and a lot to others.

### `!raid reward <name>`

If you created [pre-defined raid rewards](#pre-defined-raid-points), you can use them instead of the points directly.

If you've created a pre-defined reward called "zod" for Pandemonium zodiacs, just use `!raid reward zod` and everyone will get the pre-defined points and log message.

### `!raid punish <points>`

If you want to remove points from all raiders (for example, because you accidentally `!raid reward` twice), you can use `!raid punish 25` to remove 25 points from all raiders.

### `!points add <player> <amount> <reason>`

This is considered an admin command. You can use it to directly manipulate the amount of points a player has by adding or removing points to their account. Keep in mind that *everything* is logged when it comes to points. There's literally no way you can mess with someone's points without someone being able to find out.

Having said that, here's what it looks like:

![`!points add` example](img/points-add-example.png)

If you cannot remember the order of the arguments: it doesn't matter if you pass points or name of the target player first, both works.

### `!points rem <player> <amount> <reason>`

This command is identical to the [`!points add`](#points-add-player-amount-reason) command, just that it removes points from someone's account instead of adding them.

### `!bid refund <player>`

Last but not least, there is a separate command to refund a player the points spend on their last auction, minus a configurable [Refund Tax](#refund-tax-in-percent).

It only works for the last auction of a player and can be given its own access rights in case you want to allow this to more people than you'd like to grant access to the [!points add](#points-add-player-amount-reason)-command.

![Example refund](img/auction-reimburse-example.png)

This command is known as "reimburse", "refund" or "payback" and can be used interchangeably.

## Pre-defined raid rewards

In order to make it easier to remember the points and also have better default log messages for raid rewards, you can also define raid rewards with names using this:

### `!reward`

List all pre-defined raid rewards, the points they give and the log message that's attached to them

### `!reward add <name> <points> <log message>`

Create a new pre-defined raid reward which can then later be used with `!raid reward <name>`

Let's say you want to define that killing the beast should give 80 raid points: `!reward add beast 80 Helped killing The Beast`

### `!reward rem <name>`

This removes a pre-defined raid point definition.

### `!reward change <name> <points> <log message>`

Same as `!reward add`, but allows changing instead of creating a new one.

## Logging

Nadybot's raid module logs just about everything there is to log. Every state of the raid that changes, every point taken or given is logged with the information who and when.

The module also provides some commands to look at this data, but since it should be considered sensitive, you want to limit it to only raid leaders or admins - whatever you prefer.

### `!raid history`

This will give you a list of the last 50 raids with the information how many participants there were and how many points on average each participant received:

![2020-10-25 08:44:00 - 1 raider with avg. 20 points (details)](img/raid-history-example.png)

The details link will then explain in more detail who received how many points

### `!raid history <number>`

This is the more detailed version that you get when you click on the [!raid history](#raid-history) details-button:

![!raid history &lt;number&gt; example](img/raid-history-details-example.png)

It will show you how many points each raider received **with !raid reward, !raid punish and points ticker**. It won't take into account points spent on auctions or given via `!points add`/`!points rem`. For this, you should always use the [!raid history &lt;number&gt; &lt;player&gt;](#raid-history-number-player) or [!points log &lt;player&gt;](#points-log-player) commands.

### `!raid history <number> <player>`

This is the most detailed information you can get about the points a single player has received during a raid.

It will show all points received, taken or spent during the raid (and also who gave or took them), so it doesn't necessarily add up to the sum shown with the [!raid history &lt;number&gt;](#raid-history-number) command.

### `!points`

This will simply show you how many raid points you have. If the [Share raid points across all alts](#share-raid-points-across-all-alts) option is set, this will be the shared amount of points for the account, else the raid points that this character has.

Because the information is considered sensitive, it's only available via tell. Using it anywhere else will just give an error message:

![The !points command only works in tells.](img/points-error-example.png)

### `!points <player>`

This command does the same as the [!points](#points) command, but it shows you the points of another player. Needless to say that this command should be reserved for raid leaders or even admins.

### `!points log <player>`

Use this to get a complete log of the latest 50 point deltas for a player, including raid rewards, raid ticker points, points add/rem and also won auctions:

![!points log example](img/points-log-example.png)

## Auctions

The whole concept of raid points would be worthless if there was nothing to spend them on. Which is where loot auctions come into play.

Auctions work the same as on eBay: you specify how much you want to bid at most and the bot will go along the other bids as long as it doesn't have to spend more than that to take the lead.

### `!bid start <item>`

This will start the auction for the item pasted, automatically adding the QL if adding information. By default, only raid leaders or admins can start auctions.

The auction will run for [Duration for auctions](#duration-for-auctions) seconds and the winner will be announced in the private channel.

### `!bid <maximum amount>`

This will instruct the bot to bid up to **&lt;amount&gt;** of your raid points for the item that's currently being auctioned. The bot will only spend as many points as necessary to win the auction, very much like eBay.

If 2 people placed the same offer, the person who placed first will win.

Thus gradually increasing your offer can cost you raid points.

You can also raise your own maximum offer by just bidding against yourself, this won't change the current bid, just the maximum points you want to spend.

**Note**: Bids can only placed via tells to keep them secret.

### `!bid end`

As an admin, you also have the ability to prematurely end an auction. This will instantly announce the winner. Use this only if it's very obvious that no one else is going to bid higher than the current offer.

### `!bid cancel`

Raid leaders have the ability to cancel the currently running auction with this command. Use this if you accidentally auctioned a wrong item, or someone bid on it who wasn't supposed to.

### `!bid history`

List the last 25 auctions: when, what and who won it.

### `!bid history <search>`

Search through the last auctions for the term **&lt;search&gt;** and display the last 40 auction results for it as well as some statistics for the item(s).

**Note**: Some common abbreviations such as *boc*, *acdc*, *vlrd* or *belt* are automatically looked up up as the corresponding item:

![bid history acdc](img/bh-result-example.png)

## Punishment by blocking

Blocking someone is meant as a softer form of punishment than a full (temporary) `!ban`, because it allows people to redeem and explain themselves.

As all raid command, this is also logged and stored for eternity, even when a block has expired.

### `!raidblock <join|bid|points> <player> [<duration>] <reason>`

In order to block someone from

- Joining the raid (`join`)
- Bidding on loot (`bid`)
- Getting points (`points`)

you can use this command to either setup a temporary or permanent block (permanent meaning: until someone lifts the block). Use `!raidblock bid nady 1w Mislooted one time too often` to give Nady (and all their alts) a one-week-ban during which they are forbidden to use the `!bid`-command. Doing so will always give them a message, so everyone knows what's going on:

![!raidblock points example](img/raidblock-points-example.png)

Blocking someone from receiving points will clearly mark this in the pop-up after a `!raid reward`, so people aren't suspecting that a bug prevents these people from getting raid points.

Other examples:

- `!raidblock join Lerible 1w Constant bickering about how much the ridleaders suck`
- `!raidblock points Nadya Not getting any points until we found out who messed around with this account`

**Note**: If you leave out the **&lt;duration&gt;**, the block will be permanent.

### `!raidblock rem <player> [join|bid|points]`

To prematurely remove a block from a player, because they have either redeemed themselves or bribed you into doing so, use this command to remove either single blocks or all blocks from them.

### `!raidblock`

Shows you all your current blocks and when they will expire.

![!raidblock example](img/raidblock-example.png)

### `!raidblock <player>`

Shows you all the current blocks of another player, when they will expire and who set them and why. Obviously leader/admin-only.

![!raidblock other example](img/raidblock-other-example.png)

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

When giving back points after an auction with the [!bid refund](#bid-refund-player) command (usually used, because someone accidentally bid on something or figured they already had it after the auction was over), by default, 10% of the spent points (rounded up) won't be reimbursed. This setting let's you configure how high the tax percentage should be.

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
