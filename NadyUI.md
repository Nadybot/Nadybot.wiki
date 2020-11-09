# NadyUI (Web-frontend for Nadybot)

Nadybot 5 comes with a new internal feature that allows it to provide a webserver and exposes an API. NadyUI is the official web-frontend for NadyUI leveraging exactly these features to provide an online dashboard, member list and full configuration access.

## Installation

Installation of NadyUI is faily straightforward depending on your setup. Type the following commands either in tells to the bot or use the interactive console upon startup.

You can choose between two release channels: `unstable` and `stable`. Stable will always be compatible with the latest available Nadybot version, while unstable might require a development version of Nadybot, but provide more features. Choose what suits your needs.

```
!config mod WEBSERVER_MODULE enable all
!settings save api 1
!settings save webserver 1
!config mod WEBSOCKET_MODULE enable all
!settings save websocket 1
!settings save nadyui_channel [stable/unstable]
```

## Accessing NadyUI

The default port the webserver will run on is 8080. If you want to change that, do `!settings save webserver_port 80` (or any other port number).

If you followed the steps above and are not running Nadybot locally, additional configuration on your operating system might be required, for example, allowing traffic to the port in your firewall.

Assuming you got all that figured, you can now access NadyUI by opening http://your-ip:8080 in your browser. It will ask you for a username and password, which you will have to acquire every time you access it. Get them by running `!webauth` and enter your AO name and password the bot gave you.

## Enabling SSL

todo

## Using NadyUI

todo