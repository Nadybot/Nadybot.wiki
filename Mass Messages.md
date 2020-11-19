# Sending Mass Messages and Mass Invites

Nadybot 5.0 added a new "mass messages" feature, allowing players with the necessary right to send messages and/or invites to all online members currently not in the private channel.

This is mainly used for raid bots to announce a raid, a PvP offense/defense or simply to inform everyone about something.

## How it works

The bot will simply send a "spam" tell to everyone on its member list not in the private channel and report back who got the message, who blocked it and who read it on the private channel.

Because AO has a very strict rate-limit on sending tells, this doesn't work well if you only use a single bot account. If you want to send *real* mass messages, you will have to use an [AOChatProxy](AOChatProxy.md) and enable `spamBotSupport`.