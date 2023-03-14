# The PVP_MODULE

The tower- und pvp-modules in general have always received insufficient attention, because I've never been much into PvP, and the game mechanics are rather strange. It also didn't help that Funcom changed them at some point during one of the breaks.

I decided to leave the old `TOWER_MODULE` as is, and write a completely new `PVP_MODULE` that can be used alongside, because some people might not like the way some things are done there.

## Excursion: Game mechanics

This is a brief description of the game mechanics of PvP and why it's important to understand them before writing or using the PvP-module.

### Gas

There are 5 levels of gas:

* 100%: No fighting possible at all
* 75%: You can fight wildlife and wildlife can fight you, but PvP is impossible
* 25%: You can fight wildlife, plus anyone from a different faction
* 5%: You can fight anyone, except people from your own org
* 0%: You can fight anyone

### Tower gas

Tower sites only have 75%, 25% and 5% gas. They are always at 75% for 18h, then at 25% for 5h and finally at 5% for 1h, before going back to 75%.
If a tower field is at 75%, it's "closed" or "cold", if it's at 25% or 5%, it's "open" or "hot".

Depending on the playfield, the tower sites will have different gas timings. The one thing they have in common, is that the time a field closes (goes cold) or opens (goes hot) depends on the time it was planted. There are currently 3 gas timings:

#### EU

Tower sites go to 75% between 20:00 UTC and 21:00 UTC. The exact time depends on the minute and second the site was planted. If the site as planted at `XX:15:25`, then it will go to 75% at `20:15:25`, to 25% at `14:15:25` and to 5% at `19:15:25` every day.

#### US

Tower sites go to 75% between 04:00 UTC and 05:00 UTC. The exact time depends on the minute and second the site was planted. If the site was planted at `XX:15:25`, then it will go to 75% at `04:15:25`, to 25% at `22:15:15` and to 5% at `03:15:25` every day.

#### Legacy aka. Dynamic

Tower sites will go to 75% at the hour, minute and second they were planted every day. If the site was planted at `18:25:15`, it will go to 75% at `18:25:15`, to 25% at `12:25:15`, and to 5% at `17:25:15` every day.

### Exception

All your org's Tower sites also get hot, whenever you attack another tower site. The duration is once again depending on your sites' plant time.
Your sites will be hot between 1h and 2h and the temporary gas-change will stop at the minute and second your site was planted. If a tower site is currently hot, because of an attack you made, it's said to be "in penalty".

> **Example:** Your sites were planted at `18:15:25` and `07:52:11`. You are attacking another site at `20:20:20`. Both of your sites will go hot immediately. The first one until `22:15:25` and the second one until `21:52:11`, as weird as it sounds.

Things to note:

After the site penalty has ended, it will go back to the gas it would usually have at this time. If that happens to be 25%, it will simply stay at 25%.

Your site will always have the lower gas value of your penalty (25%) and its regular gas. So if, during the 1h-2h penalty, your site would go to 5%, it *will* go to 5% for 1h. If you hot your own site, and it was already at 5% gas, it will stay at 5% until it should go back to 75%, in which case it's either really back to 75% (when your penalty is over), or back to 25%, because your site is still in penalty.

Every time you attack another tower, that timer will reset.

> **Example:** Your sites were planted at `18:15:25` and `07:52:11`. You are attacking another site at `20:20:20`. Both of your sites will go hot immediately. The first one until `22:15:25` and the second one until `21:52:11`. You don't stop at this one tower, though, and kill the whole site. At `20:53:17`, you kill the CT. If you don't attack anything else form then on, your sites will be in penalty until `22:15:25` and `22:52:11`.

---

The new `PVP_MODULE` uses only a single command for now: `!nw` (which stands for Notum Wars, of course). Every command, people might be used to, are sub-commands on `!nw`, so the old `!lc`-command is now `!nw lc`. This allows the module to be used alongside any other Tower-Module the bot has ever used. Keep in mind, that you can also create aliases if you want to, so `!alias add lc nw lc` is a perfectly valid scenario.

## The PVP API/Streams

The new PvP-module uses 3 APIs, plus a constant data stream from the Highway-server that's also used to stream in events like boss timers and Gauntlet buffs. We have

1. An API to get a list of all tower sites including their current state, planted towers and whatnot.
2. An API to get a list of all attacks since a given date and time
3. An API to get a list of all tower outcomes since a given date and time
4. A data stream that gives info about
   1. Gas-changes on a tower site
   1. Tower-changes on a tower site
   1. Attacks on a tower site
   1. Victories on a tower site
   1. Fields being abandoned

This allows the bot at every time to know exactly, which field is at what gas, who owns it, what QL is the CT and also which field is currently under a penalty. The APIs are only queried when the bot starts, all the updates are being streamed in near-realtime. All the calculations, which field is hot for how long, is purely done on the bot. So even if the API or the stream is down for some time, the bot will continue to work.

## Commands

### `!nw lc`

The lc-command (land control) is used to list sites in a playfield or just a single site. It's the most detailed information the bot will give you about a single site:

![Example `!nw lc pw 12`](img/lc-site.png)

You can get a list of all playfields with sites (`!nw lc`) of all sites in a playfield (`!nw lc PW`) or information about a specific site (`!nw lc pw 12`).

### `!nw hot`

The successor of the ordinary `!hot`-command always shows which sites are currently planted and at 25% or 5% gas. Since this can be a lot (since all EU- and US-timing sites will be hot roughly at the same time), there are ways for you to filter down sites that you are not interested in:

* Add `clan`, `omni` or `neutral` to only show sites owned by these factions.
* Add `penalty` to only show sites which are currently in penalty.
* Add `pw` or any other playfield to only show sites in this playfield. Works only once.
* Add a number, e.g. `60`, to show only sites that a level 60 character can attack.
* Add a number range, e.g. `99-110` to show only sites where the CT has  a QL between 99 and 110.
* Add `soon` if you don't want to see which sites are hot right now, but those that will become hot in the next 1h.

You can combine these in any way you like, so `!nw hot clan 35-50` works as good as any other combination. The output will always look like this:

![Example `!nw hot`-output](img/hot.png)

### `!nw attacks`

This will give a list similar to the old `!attack`-command, but tries to group it tower sites and attack waves. It looks like this:

![`nw attacks` 1](img/nw-attacks1.png)

and groups like this:

![`nw attacks` 2](img/nw-attacks2.png)

If you don't want attack grouping and use the old layout, use `!settings save group_tower_attacks 0`.

> **Note:** The bot will currently not try and parse attacks from the corresponding AO-channels, as it used to before. Instead, we provide streams, and an API to download a list of attacks which is synced with the bot on startup. Even if your bot is down for several hours, you won't be missing any attacks and always have a full history back to March 2023. This means, the bot no longer needs to have a specific org rank to see the attacks. In fact, it doesn't even need to be in any org at all.

You can also refine your search for attacks with

* `!nw attacks <tower site>`, e.g. `!nw attacks efp 5` to only show attacks on a specific tower site
* with `!nw attacks org <org name>`, e.g. `!nw attacks org troet` or `!nw attacks org komo*` to only show attacks by or sites owned by an org or org search phrase
* `!nw attacks char <name>` / `!nw attacks char <pattern>` like `!nw attacks char nady` or `!nw attacks char nad*` to only show attacks made by a certain character.

### `!nw victory`

This will give a list of all tower attack victories, as well as orgs abandoning their sites:

![`nw victory`-output](img/nw-victory.png)

> **Note:** The bot will currently not try and parse victories from the corresponding AO-channels, as it used to before. Instead, we stream them, and also provide an API to download a list of outcomes which is synced with the bot on startup. Even if your bot is down for several hours, you won't be missing any tower outcomes and always have a full history back to March 2023.

You can also refine your search for victories with

* `!nw victory <tower site>`, e.g. `!nw victories efp 5` to only show victories for a specific tower site
* with `!nw victory org <org name>`, e.g. `!nw victory org troet` or `!nw victory devil*` to only show attacks involving a certain org or org pattern.

### `!nw free`

Show a list of site which currently don't have a CT planted. It will also show, how long until someone can plant a new CT.

### `!nw stats [<duration>]`

Get some statistics about number of attacks/victories per faction. By default, the statistics cover the last 24h, but using a `<duration>` of `1w` or something else, you can get statistics about the last week, and so on.

### `!nw sites [<org>]`

You can get a list of all sites of a given org (or yours, if `<org>` is not given) by using this command:

![`nw sites nadybot testers`](img/nw-sites.png)

### `!nw top`

This gives you the 20 orgs with the highest amount of points to spend on contracts:

![`!nw top`](img/nw-top.png)

## Events

The event system for the `PVP_MODULE` has been revamped from the ground up. Every event that I could think of, now produces messages coming from the `pvp()`-channel:

* `pvp(gas-change-clan)` (gas change for a clan-site)
* `pvp(gas-change-neutral)` (gas-change for a neutral site)
* `pvp(gas-change-omni)` (gas-change for an omni-site)
* `pvp(site-cold-clan)` (A clan site goes cold)
* `pvp(site-cold-neutral)` (A neutral site goes cold)
* `pvp(site-cold-omni)` (An omni site goes cold)
* `pvp(site-destroyed-clan)` (A clan site is destroyed/abandoned)
* `pvp(site-destroyed-neutral)` (A neutral site is destroyed/abandoned)
* `pvp(site-destroyed-omni)` (An omni site is destroyed/abandoned)
* `pvp(site-hot-clan)` (A clan site goes hot)
* `pvp(site-hot-neutral)` (A neutral site goes hot)
* `pvp(site-hot-omni)` (A omni site goes cold)
* `pvp(site-planted-clan)` (A clan CT is planted)
* `pvp(site-planted-neutral)` (A neutral CT is planted)
* `pvp(site-planted-omni)` (An omni CT is planted)
* `pvp(tower-attack)` (Someone attacks a tower site)
* `pvp(tower-attack-own)` (Someone attacks you org's tower site)
* `pvp(tower-destroyed-clan)` (A non-ct tower is destroyed/terminated on a clan tower field)
* `pvp(tower-destroyed-neutral)` (A non-ct tower is destroyed/terminated on a neutral tower field)
* `pvp(tower-destroyed-omni)` (A non-ct tower is destroyed/terminated on an omni tower field)
* `pvp(tower-outcome)` (A tower site got destroyed/abandoned. Contains information about the attackers)
* `pvp(tower-outcome-own)` (One of your org's sites got destroyed or abandoned)
* `pvp(tower-planted-clan)` (A non-ct tower is planted on a clan tower field)
* `pvp(tower-planted-neutral)` (A non-ct tower in planted on a neutral tower field)
* `pvp(tower-planted-omni)` (A non-ct tower is planted on an omni tower field)
* `pvp(unplanted-sites)` Sends a message every hour with a list of unplanted tower sites

All messages sent from `pvp(*)`, except for `pvp(unplanted-site)` can be customized via `!config PVP_MODULE`. All of them should have reasonable defaults, but your mileage may vary of course. You are free to use the template variables in any way you see fit, all of them have proper documentation.

> **Note:** By default, no routes exist from `pvp(*)` to anywhere, so you will not see any PvP-messages unless you `!route add pvp(event) -> target` them!

Useful defaults:

* `!route add pvp(unplanted-sites) -> aoorg`
* `!route add pvp(tower-attack) -> aoorg` or `!route add pvp(tower-attack) -> aopriv`
* `!route add pvp(tower-outcome) -> aoorg` or `!route add pvp(tower-outcome) -> aopriv`
* `!route add pvp(unplanted-sites) -> aoorg`


## Tower tracking

Tower tracking works like this:

* You can create any number of trackers.
* Each tracker can track sites by certain criteria like controlling org, faction, number of towers, etc. `!nw track add side=clan max_towers=1` tracks all clan-sites with only a CT on them.
* Each tracker can subscribe to any amount of events (`!nw track events` for the list) from the following list by adding them, separated with space after the filters: `!nw track add side=clan max_towers=1 site-hot site-cold`
  * `gas-change`
  * `site-cold`
  * `site-destroyed`
  * `site-hot`
  * `site-planted`
  * `tower-attack`
  * `tower-destroyed`
  * `tower-outcome`
  * `tower-planted`
* By default, all trackers subscribe to all events
* Every time a tracker matches the given site *and* event, it will generate a message in the `site-tracker(<id>)`-channel, which can then be routed anywhere you want. So your first tracker will create messages in `site-tracker(1)`, and so on.
* Use `!nw track` to get a list of the currently installed trackers. You will also get the ability to list all currently matching sites, see where each tracker is routed to, and also see a warning if a tracker isn't routed at all:

![nw tracker list](img/nw-track-list.png)

Example-event for a gas-change:

![nw tracker example](img/nw-gas-change-2.png)

Sounds complicated? It's not. Let me give you an example:

### Example 1

We want to track all clan sites going hot/cold, that only have the CT on them - nothing more. Furthermore, we have a level 41 twink, so we want to be able to attack that CT:

`!nw track add faction=clan max_towers=1 ql=32-52 site-hot site-cold`

![](img/nw-track-add.png)

If you now do a `!route add site-tracker(3) -> aopriv`, you'll be notified in the private channel, whenever one of these sites goes hot.

If you want to see which 76 are matching, use `!nw track show 3`:

![](img/nw-track-show.png)
