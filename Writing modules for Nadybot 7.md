# Writing your own module for Nadybot 7

Writing your own modules for Nadybot is still a bit like how it was for Budabot, but a lot of things have changed regarding how parameters are passed, commands declared, etc. I'm not going into detail what has changed, but rather start from ground zero.

## File system structure

Your own modules should always go into the `extras/` directory and never into `src/Modules/`. Otherwise, the bot won't be able to update properly and your changes could block important changes.

That said, everything your module represents should be in its own directory tree under `extras/YOUR_MODULE/` and any subdirectory therein.

For consistency reasons, you should put your database migrations into `extras/YOUR_MODULE/Migrations/`. Database migrations are the scripts that create or change your database structure, so as soon as your module needs its own database table, you will also need migrations. If your module needs a migration, it needs to declare this with an attribute. More about this later.

Also for consistency reasons, you should name all files that provide commands `<something>Controller.php`, e.g. `RaffleController.php`. Generally, you must name all your files `.php` if they are PHP.

## Namespace

User modules in `extras/` must be in the `Nadybot\User\Modules\YOUR_MODULE` namespace. Don't make any exceptions, it's only going to cause problems.

## Instances vs. the rest

Every class in your module can be defined as an instance. If you do that (with `#[Nadybot\Core\Attribute\Instance]` before your class), other modules are able to reference your module and it's ensured that there's always only 1 instance around.

If your class wants to subscribe to Events, you will **have to** define it as an instance, because internally, the name of the instance is how the events know what to call.

Generally speaking, your controllers are usually instances, the rest isn't. But that doesn't have to mean  it **has** to be like this, it's just a rule of thumb.

## Your first class

```php
<?php declare(strict_types=1);

namespace Nadybot\User\Modules\MY_MODULE;

use Nadybot\Core\Attributes as NCA;
use Nadybot\Core\DB;
use Nadybot\Core\ModuleInstance;

#[
    NCA\Instance,
    NCA\DefineCommand(
        command:     'foo',
        accessLevel: 'all',
        description: 'Do something',
    )
]
class FooController extends ModuleInstance {
    #[NCA\Inject]
    private DB $db;

    #[NCA\Setup]
    public function setup(): void {
        // Define settings
        // Add aliases
    }
}
```

This is what a basic controller would look like that defines a command `foo` with the **default** access level of all.

Let's go over some of these lines in detail, so they are more clear:

```php
<?php declare(strict_types=1);

namespace Nadybot\User\Modules\MY_MODULE;

use Nadybot\Core\DB;
```

Make sure to always use strict types, otherwise you might be missing some type errors. Everything in Nadybot is typed as much and as precise as possible.

The namespace was discussed above already

The use statement ensures that when referencing the DB class, PHP knows where to find it. Make sure to always use all the classes you reference.

```php
#[
    NCA\Instance,
    NCA\DefineCommand(
        command:     'foo',
        accessLevel: 'all',
        description: 'Do something',
    )
]
```

The simple `#[NCA\Instance]` is required, because we define commands. It registers your class instance in the registry class `Nadybot\Core\Registry` which is used to inject dependencies. The name with which it's registered, is always your class name in lowercase, unless you tell it otherwise with `#[NCA\Instance("foo")]`. You can also tell the registry to overwrite an existing instance if you wish to do that, e.g. because you want to only add some functionality. This is done with `#[NCA\Instance(name="foo", overwrite=true)]`. More about that later.

The `#[NCA\DefineCommand]` attribute defines the command `foo`, gives it a default accesslevel of `all`, and a description of `Do something`. The documentation for this command will be generated automatically.

Every command that you want your controller to handle, must be defined like this, before you can setup handlers.

```php
class FooController extends ModuleInstance {
```

The ModuleInstance is a class that adds required functionality for knowing which module it belongs to

```php
    #[NCA\Inject]
    DB $db;
```

This declares a property `$db` of the class `DB` that should be injected with the instance with the name `db` from the registry. Note, that this is based on the name of the class, so `DB $database` would also work, that's up to you.

The `#[NCA\Inject]` ensures that this dependency gets injected automatically after your instance is created.

```php
#[NCA\Setup]
public function setup(): void {
    // Define settings
    // Add aliases
}
```

The setup event is called directly after your instance is created and the dependencies were injected. At this stage, the bot is not connected to Funcom servers and you should not try to send any packets. For this, you should use the `connect` event.

In the setup function, it's generally a good idea to register your settings and also define alias, unless you've already done done so with the `#[DefineCommand]` attribute.

### Defining commands

For a command to be defined, you need 2 things:

1. A `#[DefineCommand]` attribute right before your class
2. A function with a `#[HandlesCommand]` attribute.

We already did the `#[DefineCommand]`, so here's what a typical handler would look like:

```php
/** Do something exciting */
#[NCA\HandlesCommand("foo")]
public function fooCommand(CmdContext $context): void {
    // Do things
}
```

Every time, someone typed `!foo`, would now call your command handler `fooCommand`. But whenever someone adds parameters, they would see an error. So `!foo bar` would not work, because your handler did not define any parameters.

### Defining parameters for your commands

Usually, your commands take parameters. Let's say we want the `!foo` command to also have a form where we are allowed to say `!foo bar`, we could do it like this:

```php
/** Do something even more exciting */
#[NCA\HandlesCommand("foo")]
public function fooBarCommand(
    CmdContext $context,
    #[NCA\Str("bar")] string $action
): void {
    // Do things
}
```

It is perfectly okay to have multiple command handlers for the same command. It is, in fact, most of the time like this.

In this example, we're defining the `!foo` command to allow a form where it accepts a string argument. And because we added the `#[NCA\Str("bar")]` before the `string $action`, that string must be the literal value `bar`. If we now type `!foo bar`, our function gets called. Not if we typed `!foo bar baz` or just `!foo baz`, though. If you want to accept `bar` and `baz`, use `#[NCA\Str("bar", "baz")]`. If things are more complicated, you can also use `#[NCA\Regexp("bar|baz")]`

If we say

```php
/** Do something OMG */
#[NCA\HandlesCommand("foo")]
public function fooCommand(CmdContext $context, int $count): void {
    // Do things
}
```

our `!foo` command would now accept any number, so `!foo 17` or `!foo 8888888`, not `!foo 8 a`. You can use `string`, `bool`, `int` and `float` parameters and the bot will match them, if possible. This is already enough to build the weirdest commands, because you can also use variadics:

```php
/** Another weird command */
#[NCA\HandlesCommand("foo")]
public function fooCommand(CmdContext $context, int ...$count): void {
    // Do things
}
```

This will match `!foo`, followed by any number of numbers.

If you need more complex paprameters, like items, character names, tower fields, look into `Nadybot/src/Core/ParamClass`. Everything that is derived from `PBase` can be used as a parameter type:

```php
/** Another weird command */
#[NCA\HandlesCommand("foo")]
public function fooCommand(CmdContext $context, PCharacter $char): void {
    // Do things
}
```

This will match `!foo` followed by a semantically correct character name. You still have to check if it exists, though. Since this is a string, the string representation is available by invoking the class: `$char()`. This will always be the lowercased name, with the first character in uppercase. No need to worry about it.

You should always try to use parameters as strict as possible, because otherwise, you might allow calls that you never thought would or should be possible.

You can, of course, also define your own Parameter classes, by inheriting from the `PBase` class. Look at the already existing classes for inspiration.

> Note: Parameter classes can also be used as variadics:

```php
/** Yet another weird command */
#[NCA\HandlesCommand("foo")]
public function fooCommand(CmdContext $context, PCharacter ...$chars): void {
    // Do things
}
```

> *Variadics require the parameter to be given at least once, unless you mark them as optional:*
>
> ```php
> /** And another one */
> #[NCA\HandlesCommand("foo")]
> public function fooCommand(CmdContext $context, ?PCharacter ...$chars): void {}
> ```
>
> This will now match 0 or more instead of 1 or more.

> *Commands require at least one space between each argument. If you want to change that, you can use the `#[NCA\SpaceOptional]` attribute. This also works for variadics:*
>
> ```php
> /** I am the helptext of this command */
> #[NCA\HandlesCommand("foo")]
> public function fooCommand(
>     CmdContext $context,
>     #[NCA\SpaceOptional] ?PItem ...$items
> ): void {}
> ```

### The order of command handlers

The bot tries to match the user input against the defined command handlers in the same order they were defined (from the beginning to the end of the file). Keep that in mind when defining handlers, because you should always start with the most specific one and end with the least specific one.

In this example:

```php
#[NCA\HandlesCommand("foo")]
public function fooCommandOne(CmdContext $context, string $char): void {
    // Do things
}

#[NCA\HandlesCommand("foo")]
public function fooCommandTwo(CmdContext $context, #[NCA\WordStr] string  $char): void {
    // Do things
}
```

`fooCommandTwo()` will never get executed, because `string $char` will already match any string, no matter how long and what it consists of.

### Optional parameters

```php
#[NCA\HandlesCommand("foo")]
public function fooCommandOne(CmdContext $context, PCharacter $char, ?int $level): void {
    // Do things
}
```

By simply allowing null, the parameter is marked as optional. This will now match `!foo Nady 70` as well as just `!foo nady`. Optional parameters can appear anywhere in your argument list, but if they are after a greedy parameter like `string`, they will probably never match. You can counter this with the attribute `#[NonGreedy]` to the string.

### The CmdContext object

Every command gets a CmdContext instance which defines, among other things, the following:

```php
/** The raw command as entered by the player */
public string $message;
/** The source (aotell, aopriv, aoorg) where the command was given */
public ?string $source;
/** Person who issued the command */
public Character $char;

/** Send a message to the channel of the command */
public function reply($msg): void;
/** Is this a direct, private message (tell)? */
public function isDM(): bool;
```

The most common ones are probably `$context->char->name` for the name of the person who issued the command and `$context->reply()` to send a message into the same channel where the command was issued.

### Defining and using settings

Starting with Nadybot 6, settings should be declared as an attribute of a class property. All settings are derived from `NCA\DefineSetting`:

```php
/** This is the description of the setting */
#[NCA\DefineSetting(
    type: "boolean",
    name: "keep_head_up",
    mode: "edit",
    options: [],
    accessLevel: "admin"
)]
public bool $keepHeadUp = true;
```

Since that's getting hard to read, there are sane defaults for all of these, plus a derived attribute class for nearly all types. In 95% of all cases, defining settings can be shortened to this:

```php
/** Hi, I describe what this is doing */
#[NCA\Setting\Boolean]
public bool $keepHeadUp = true;

/** I present a choice */
#[NCA\Setting\Options(options: [
    "Private channel" => 1,
    "Org channel" => 2,
    "Both" => 3,
])]
public int $panicChannel = 3;

/** Filter for something. Free-form with pre-defined options to chose from */
#[NCA\Setting\Text(options: ["Off", "*", ".*"])]
public string $filterThingy = "Off";
```

The name of the setting is simply derived from the property's name converted to snake_case. In our case, that's simply `keep_head_up`, `panic_channel` and `filter_thingy`. If you give your properties and variables snake_case names anyway, there's nothing to keep in mind - it will work automatically. The initial value of your property will be used as the initial value for the setting - simple as that.

If something changes the setting's value, then the property will be updated automatically (but not the other way around). So make sure to always read your setting by reading from the property. You can still call `SettingManager::getBool(<setting>)` and the likes, but try to avoid it, because static analysis can detect if you are trying to access an undeclared property.

As mentioned before, changing a setting still needs to be done via a call to `SettingManager::save(<setting>, <value>)`, so don't ever change your setting-linked property unless you want it to diverge from the saved value.

### A word about help files

Budabot and Nadybot 5 used to require help files in order to get help for a command. Starting with Nadybot 6, this is a thing from the past. The syntax help is generated from your function definition and the help description comes from your phpdoc block before the function. So this:

```php
/** Hi, I am a help text */
#[NCA\HandlesCommand("foo")]
public function fooCommandOne(
    CmdContext $context,
    PCharacter $char,
    ?int $level
): void {
    // Do things
}
```

will have the following help for `!help foo`:

```text
Hi, I am a help text
    !foo <char> [<level>]
```

There are lots of ways to add more documentation and examples, so let me introduce you to a more complex example:

```php
/** Configure the tag-colors, based on the channel and the tradebot */
#[NCA\HandlesCommand("tradecolor")]
#[NCA\Help\Example("<symbol>tradecolor set Darknet lootrights #FFFFFF")]
#[NCA\Help\Example("<symbol>tradecolor set Darknet pv? #0000FF")]
#[NCA\Help\Example("<symbol>tradecolor set Darknet * #9900FF")]
#[NCA\Help\Epilogue(
    "<header2>Wildcards<end>\n\n".
    "<highlight>&lt;tag&gt;<end> can use the following placeholders:\n".
    "<tab><highlight>*<end> (any number of any character)\n".
    "<tab><highlight>?<end> (any single character).\n\n".
    "<header2>Settings<end>\n\n".
    "To be able to define your own colors, you first have to ".
    "<a href='chatcmd:///tell <myname> settings save tradebot_custom_colors 1'>enable custom colors</a>.\n".
    "To configure the main text color, ".
    "<a href='chatcmd:///tell <myname> settings change tradebot_text_color'>change this setting</a>"
)]
public function addTradecolorCommand(
    CmdContext $context,
    #[NCA\Str("set", "add")] string $action,
    PCharacter $tradeBot,
    string $tag,
    PColor $color
): void {
}
```

this renders into

```ansi
 Configure the tag-colors, based on the channel and the tradebot
     !tradecolor set <trade bot> <tag> <color>
     -> !tradecolor set Darknet lootrights #FFFFFF
     -> !tradecolor set Darknet pv? #0000FF
     -> !tradecolor set Darknet * #9900FF

 Wildcards

 <tag> can use the following placeholders:
     * (any number of any character)
     ? (any single character).

 Settings

 To be able to define your own colors, you first have to enable custom colors.
 To configure the main text color, change this setting
```

If you need more examples, just look at existing commands. If something is missing, just let me know.

### Command polymorphism

If multiple commands' command and help text is identical, Nadybot will automatically group them, and display them as multiple ways to call the same command:

```php
/** I am the command */
#[NCA\HandlesCommand("foo")]
public function fooCommandOne(
    CmdContext $context,
    PCharacter $char,
    int $level
): void { }

/** I am the command */
#[NCA\HandlesCommand("foo")]
public function fooCommandTwo(
    CmdContext $context,
    int $level,
    PCharacter $char,
): void { }
```

This will render to:

```text
I am the command
    !foo <char> <level>
or
    !foo <level> <char>
```

### Parameter attributes

#### `#[Str("string")]`

Matches the literal string `string` (case insensitive())

#### `#[Str("string1", "string2", "string3", …)]`

Matches any of the given strings case insensitive, but the help page will only show the first one

#### `#[StrChoice("string1", "string2", "string3")]`

Same as the latter, just the help page will list every option, not just the first. In this case `string1|string2|string3`.

#### `#[Regexp("c[cmops]|c?ss", example: "cc|cm|co|cp|cs|css|ss")]`

Match the given regular expression case insensitive. If `example` is given, use this to describe the parameter in the help page

#### `#[WordStr]`

The given string must be a word and not contain any whitespace

#### `#[NumberStr]`

The given string must only consist of digits. Usually used together with another option, otherwise, just use a plain `int` type.

#### `#[FilenameStr]`

Used to match characters that are allowed for filenames, not paths!

#### `#[NonGreedy]`

Turn a greedy string match into a non-greedy one. Usually a plain `string` will try to match as much as possible, so you cannot add an optional argument, because it would never match. To prevent this, use non-greedy matches.

#### `#[Quantity]`

Match a number, followed by an optional `x` or `*`.

#### `#[NonNumberStr]` and `#[NonNumberWord]`

Match either a string consisting of anything, but only numbers, or a single word consisting of anything but only numbers.

#### `#[DurationStr]`

The given string must match a budatime string

#### `#[DurationStr] #[Str("off")]`

The given string must match either a budatime string, or the literal string `off`. The help page renders this properly as `<variable name>|off`

#### `#[ClusterGradeStr]`, `#[ImplantSlotStr]`

Matches the regexp of the corresponding enums, so that they can later be converter into an enum via `ClusterGrade::from()` or `ImplantSlot::from()`. Usually used together with another `#[Str()]`, so it's either the enum or a given string.

### Enums

You can also use enums as parameters to commands, but only if the implement `EnumParameterInterface`, which the most important ones do:

* Faction
* Ability
* ImplantSlot
* Profession
* ClusterGrade

Example:

```php
    /** Do something  */
    #[NCA\HandlesCommand('mycommand')]
    #[NCA\Help\Example('<symbol>mycommand 120 enf')]
    public function myCommand(
        CmdContext $context,
        int $level,
        Profession $prof
    ): void {
        // Do things
    }
```

## Async requests

Starting with Nadybot 7, we're now using Amp3 for everything file system and network. This means: if you want to access the filesystem, you *should* use the `Nadybot\Core\Filesystem` class instance, and if you wano to make calls to HTTP servers, you *should* use the `Amp\Http\Client\HttpClientBuilder` for requests. You can use anything else, of course, but it *will* slow down the bot, because it's not going to work with the bot's EventLoop and block execution.

### File system call

If possible, use the `Nadybot\Core\Filesystem` instance to access the filesystem. On systems supporting it, all filesystem calls will be async, and play together nicely.

```php
use Amp\File\FilesystemException;
use Nadybot\Core\Filesystem;

class XXX {
    #[NCA\Inject]
    private Filesystem $fs;

    public function xxx() {
        try {
            if (!$this->fs->exists('filename')) {
                return;
            }
            $content = $this->fs->read('filename');
        } catch (FilesystemException $e) {
            // Do things
        }
    }
```

If something is missing in the filessystem class, there is no async counterpart for it. That simple.

### HTTP requests

Here's what a minimal async HTTP query looks like. The async bits are the `$client->request()`-, as well as the `->buffer()`-call. During these, the bot can process other commands, and retrieve other websites.

```php
use Amp\Http\Client\{HttpClientBuilder, Request};

class XXX {
    #[NCA\Inject]
    private HttpClientBuilder $builder;

    public function xxx() {
        $client = $this->builder->build();

        $response = $client->request(new Request('http://my.url'));
        if ($response->getStatus() !== 200) {
            // HTTP code in $response->getStatus(),
        }
        $body = $response->getBody()->buffer();
        // Body can still be empty, but not null
    }
}
```

### Timeouts

All async Amphp-calls can be made to time out after a given time. You do that by passing a so called `CancellationToken` to async functions, one of them being `TimeoutCancellation`.
If the cancellation criteria is met (in our case, a timeout is reached), the function will throw a `CancelledException`, and have the original exception that cancelled the operation available via `->getPevious()` (in our case a `TimeoutException`)

```php
    use Amp\{TimeoutCancellation, TimeoutException};
    use Amp\Http\Client\{HttpClientBuilder, Request};

    // ...

    $client = $this->builder->build();
    try {
        $response = $client->request(
            new Request('http://my.url'),
            new TimeoutCancellation(10)
        );
    } catch (CancelledException $e) {
        if ($e->getPrevious() instanceof TimeoutException) {
            // Timeout after 10s
        } else {
            // Other cancellation exception
        }
    }
```

Of course, if the only cancellation token passed is your timeout, you can just skip the second check.

### Async loops

A very common thing is also looping over a connection, reading all packages, parsing them, reacting to them, and so on.
Assuming you have a main loop that looks like this:

```php
public function loop(ConnectionInterface $connection): void {
    while (null !== ($package = $connection->receive())) {
        // Handle the package
    }
    $this->logger->notice("Connection to XXX closed.");
}
```

When you just call this from within your setup function (Don't! Ever!), your setup function will not finish before your loop has finished. Your bot will continue to work, and accept further commands, but what you really want is to push this processing out of the current processing layer.
Amphp3 allows you to do that via `EventLoop::queue($this->loop(...), $param1)`. This will instantly continue execution, and only run the function the next time the event loop has a little break.

### Parallelism

You can also run mutiple things "in parallel" (I'm putting that in quotation marks, because they are not run in parallel, Amphp3 doesn't use threads or multiple processes, just a clever event loop) by either using `Amp\Pipeline` or plain `async()`-wrapper.

#### Using `Amp\Pipeline`

```php
$data = Pipeline::fromIterable($listOfURLs)
    ->concurrent(5)
    ->map($this->downloadUrl(...))
    ->toArray();
```

This will call `$this->downloadUrl()` for all URLs in `$listOfURLs` and store the result into `$data`, maintaining the order, so `$data[2]` contains the content of `$listOfURLs[2]`. It's running up to 5 jobs in parallel. This is probably the easiest way to achieve controlled parallelism.

#### Using `async()`

Coming back to the above example, you can do:

```php
$procs = [];
foreach ($listOfUrls as $url) {
    $procs []= async($this->downloadUrl(...), $url);
}
$data = await($procs);
```

While this might look simpler, it's a lot less controlled, because it will run as many "jobs" in parallel as there are items in `$listOfURLs`. The result will be an array of `$url => function result`, which is handy though.

If you need to react to exceptions, please read the real documentation about it, this is just to give a rough overview.
