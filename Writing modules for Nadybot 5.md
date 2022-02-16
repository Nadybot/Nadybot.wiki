# Writing your own module for Nadybot 5

Writing your own modules for Nadybot is still very similar to how it was for Budabot. There are some slight changes, but if you are familiar with the old ways of doing it, you shouldn't have problems with the new ones.

## File system structure

Your own modules should always go into the `extras/` directory and never into `src/Modules/`. Otherwise, the bot won't be able to update properly and your changes could block important changes.

That said, everything your module represents should be in its own directory tree under `extras/YOUR_MODULE/` and any subdirectory therein.

For consistency reasons, you should put your database migrations into `extras/YOUR_MODULE/Migrations/`. Database migrations are the scripts that create or change your database structure, so as soon as your module needs its own database table, you will also need migrations.

Also for consistency reasons, you should name all files that provide commands `<something>Controller.php`, e.g. `RaffleController.php`. Generally, you must name all your files `.php` if they are PHP.

## Namespace

User modules in `extras/` must be in the `Nadybot\User\Modules\YOUR_MODULE` namespace. Don't make any exceptions, it's only going to cause problems.

## Instances vs. the rest

Every class in your module can be defined as an instance. If you do that (with `@Instance` in the class docblock), other modules are able to reference your module and it's ensured that there's always only 1 instance around.

If your class wants to subscribe to Events, you will also have to define it as an instance, because internally, the name of the instance is how the events know what to call.

Generally speaking, your controllers are usually instances, the rest isn't. But that doesn't have to mean  it **has** to be like this, it's just a rule of thumb.

## Your first class

```php
<?php declare(strict_types=1);

namespace Nadybot\User\Modules\MY_MODULE;

use Nadybot\Core\DB;

/**
 * @Instance
 *
 * @DefineCommand(
 *         command     = 'foo',
 *         accessLevel = 'all',
 *         description = 'Do something',
 *         help        = 'foo.txt'
 * )
 */
class FooController {
    /** Name of the module */
    public string $moduleName;
    
    /** @Inject */
    DB $db;

    /** @Setup */
    public function setup(): void {
        // Load migrations
        // Define commands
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
/**
 * @Instance
 *
 * @DefineCommand(
 *         command     = 'foo',
 *         accessLevel = 'all',
 *         description = 'Do something',
 *         help        = 'foo.txt'
 * )
 */
```

The simple `@Instance` is required, because we define commands. It registers your class instance in the registry class `Nadybot\Core\Registry` which is used to inject dependencies. The name with which it's registered, is always your class name in lowercase, unless you tell it otherwise with `@Instance("foo")`. You can also tell the registry to overwrite an existing instance if you wish to do that, e.g. because you want to only add some functionality. This is done with `@Instance(value="foo", overwrite=true)`. More about that later.

The `@DefineCommand` annotation defines the command `foo`, gives it a default accesslevel of `all`, a description of `Do something` and furthermore declares that there is a file `foo.txt` **in the same directory as your controller** that should be displayed, whenever someone types `!help foo`

Every command that you want your controller to handle, must be defined like this, before you can setup handlers.

```php
class FooController {
    /** Name of the module */
    public string $moduleName;
```

This variable is automatically set by the instance registry and is your class name in lowercase (in this case `foocontroller`).

```php
    /** @Inject */
    DB $db;
```

This declares a property `$db` of the class `DB` that should be injected with the instance with the name `db` from the registry. Note, that this  is based on the name of the property, so `DB $database` would try to inject the instance `database`, not `db`.

The `/** @Inject */` ensures that this dependency gets injected automatically after your instance is created.

```php
    /** @Setup */
    public function setup(): void {
        // Load migrations
        // Define settings
        // Add aliases
    }
}
```

The setup event is called directly after your instance is created and the dependencies were injected. At this stage, the bot is not connected to Funcom servers and you should not try to send any packets. For this, you should use the `connect` event.

In the setup function, it's generally a good idea to register your commands, load database migrations and also define alias, unless you've already done done so with the `@DefineCommand` annotation.

### Defining commands

For a command to be defined, you need 2 things:

1. A `@DefineCommand` annotation at the beginning of your class docbloc
2. A function with a `@HandlesCommand` annotation.

We already did the `DefineCommand`, so here's what a typical handler would look like:

```php
/** @HandlesCommand("foo") */
public function fooCommand(CmdContext $context): void {
    // Do things
}
```

Every time, someone typed `!foo`, would now call your command handler `fooCommand`. But whenever someone adds parameters, they would see an error. So `!foo bar` would not work, because your handler did not define any parameters.

### Definiting parameters for your commands

Usually, your commands take parameters. Let's say we want the `!foo` command to also have a form where we are allowed to say `!foo bar`, we could do it like this:

```php
/**
 * @HandlesCommand("foo")
 * @Mask $bar bar
 */
public function fooBarCommand(CmdContext $context, string $bar): void {
    // Do things
}
```

It is perfectly okay to have multiple command handlers for the same command. It is, in fact, most of the time like this.

In this example, we're defining the `!foo` command to allow a form where it accepts a string argument. And because we said `@Mask $bar bar`, that string must be the literal value `bar`. If we now type `!foo bar`, our function gets called. Not if we typed `!foo bar baz` or just `!foo baz`, though. If we say

```php
/** @HandlesCommand("foo") */
public function fooCommand(CmdContext $context, int $count): void {
    // Do things
}
```

our `!foo` command would now accept any number, so `!foo 17` or `!foo 8888888`, not `!foo 8 a`. You can use `string`, `bool`, `int` and `float` parameters and the bot will match them, if possible. This is already enough to build the weirdest commands, because you can also use variadics:

```php
/** @HandlesCommand("foo") */
public function fooCommand(CmdContext $context, int ...$count): void {
    // Do things
}
```

This will match `!foo`, followed by any number of numbers.

If you need more complex paprameters, like items, playfields, character names, look into `Nadybot/src/Core/ParamClass`. Everything that is derived from `PBase` can be used as a parameter type:

```php
/** @HandlesCommand("foo") */
public function fooCommand(CmdContext $context, PCharacter $char): void {
    // Do things
}
```

This will match `!foo` followed by a semantically correct character name. You still have to check if it exists, though. Since this is a string, the string representation is available by invoking the class: `$char()`. This will always be the lowercased name, with the first character in uppercase. No need to worry about it.

You should always try to use parameters as strict as possible, because otherwise, you might allow calls that you never thought would or should be possible.

You can, of course, also define your own Parameter classes, by inheriting from the `PBase` class. Look at the already existing classes for inspiration.

Note: Parameter classes can also be used as variadics:

```php
/** @HandlesCommand("foo") */
public function fooCommand(CmdContext $context, PCharacter ...$chars): void {
    // Do things
}
```

> *Variadics require the parameter to be given at least once, unless you mark them as optional:*
>
> ```php
> /** @HandlesCommand("foo") */
> public function fooCommand(CmdContext $context, ?PCharacter ...$chars): void {}
> ```
>
> This will now match 0 or more instead of 1 or more.

> *Commands require at least one space between each argument. If you want to change that, you can use the `@SpaceOptional` annotation. This also works for variadics:*
>
> ```php
> /**
>  * @HandlesCommand("foo")
>  * @SpaceOptional $items
>  */
> public function fooCommand(CmdContext $context, ?PItem ...$items): void {}
> ```

### The order of command handlers

The bot tries to match the user input against the defined command handlers in the same order they were defined (from the beginning to the end of the file). Keep that in mind when defining handlers, because you should always start with the most specific one and end with the least specific one.

In this example:

```php
/** @HandlesCommand("foo") */
public function fooCommandOne(CmdContext $context, string $char): void {
    // Do things
}

/** @HandlesCommand("foo") */
public function fooCommandTwo(CmdContext $context, PWord $char): void {
    // Do things
}
```

`fooCommandTwo()` will never get executed, because `string $char` will already match any string, no matter how long and what it consists of.

### Optional parameters

```php
/** @HandlesCommand("foo") */
public function fooCommandOne(CmdContext $context, PCharacter $char, ?int $level): void {
    // Do things
}
```

By simply allowing null, the parameter is marked as optional. This will now match `!foo Nady 70` as well as just `!foo nady`. Optional parameters can appear anywhere in your argument list, but if they are after a greedy parameter like `string`, they will probably never match.

### The CmdContext object

Every command gets a CmdContext instance which defines, among other things, the following:

```php
/** The raw command as entered by the player */
public string $message;
/** Channel (tell, priv, guild) where the command was given */
public string $channel;
/** Person who issued the command */
public Character $char;

/** Send a message to the channel of the command */
public function reply($msg): void;
/** Is this a direct, private message (tell)? */
public function isDM(): bool;
```

The most common ones are probably `$context->char->name` for the name of the person who issued the command and `$context->reply()` to send a message into the same channel where the command was issued.
