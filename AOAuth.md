# AOAuth

## What is it?

AOAuth is a protocol and a service that allows you to authenticate yourself against Non-AnarchyOnline services with an Anarchy Online account.

In short: you can create an account on [https://aoauth.org](https://aoauth.org) with a username and password of your choice and then link Anarchy Online characters to this account. This is verified by sending these characters a message in-game that needs to be confirmed. From then on, the AOAuth server knows your character is connected to your account and, when asked to authenticate one of these characters, will grant permission.

This allows you to authenticate against web services as an Anarchy Online character.

## What's the use of this?

Formerly, the only way to authenticate against the web interface of your Nadybot was your charactername and a short-lived password that you had to regenerate every hour. And your password was different on each of the bots you managed.

With AOAuth, the server creates a signed cookie that authenticates you for a whole month. So when you switch your Nadybot to use AOAuth, you will be redirected to the AOAuth server and asked to login. Once logged in, you have to choose the character you want to authenticate with. After that's done, you will be redirected to your bot, fully authenticated as that character for 30 days.

Since AOAuth passwords don't change unles you change them manually, you can now use a password manager, store your password and never have to worry about manually creating tokens with `!webauth` again.

## A word about security

Although this sounds probably very sweet, I am sure some people would like to say

> But that means that Nady controls the server and can decide who's who and even pretend to be someone else, effectively allowing him to log into any bot

That is correct. I could do that if I was a mean person and therefore, you can run your own AOAuth server easily and only authenticate against it. This way, you don't have to fear that I might be taking over your bot.

If you can run your own instance, I encourage you to do so. Please see the [AOAuth GitHub page](https://github.com/Nadybot/aoauth) for a detailed description how to run your own server.

## Enabling AOAuth in your Nadybot

Authentication is configured in the `WEBSERVER_MODULE`, so `!config WEBSERVER_MODULE` and check all the settings. Make sure you enable all the events, so the bot can download the public key to validate the cookie  signature.

To switch from username and password to AOAuth:

```text
!settings save webserver_auth aoauth
```

This will instantly make it use my public AOAuth server and should work out of the box for most people.

You might also need to tell the bot where AOAuth should redirect to after you're logged in. That's the URL you type into your browser when connecting to your bot. You only need to change this **if your bot runs behind a proxy** of some sort usually:

```text
!settings save webserver_auth https://my.bot.com/
```

is the correct value if you connect to your bot via this URL.

**If you are running your own AOAuth server**, you need to tell the bot where to reach it:

```text
!settings save webserver_aoauth_url https://aoauth.org
```

is the public server that I provide, so your URL will be different.

## Creating a new account

Go to [AOAuth](https://aoauth.org/signup) and enter username and password of your choice. It doesn't have to be related to anything Anarchy Online:

![Signup](img/aoauth-signup.png)

Next, click on "Manage Account" on the top and then the "Verify a new character" link:

![Signup](img/aoauth-verify.png)

Log into Anarchy Online on the character you want to add to your list and send the tell as given. Repeat for all characters you want to be able to authenticate as:

![Signup](img/aoauth-charlist.png)

Then, when you switch your authentication to AOAuth, the WebUI login to your bot looks like this:

You are redirected to AOAuth:

![Signup](img/aoauth-login.png)

You are asked for the character to authenticate as:

![Signup](img/aoauth-choose-char.png)

Pick your char and you're logged in.
