<!-- TOC Start -->
# Contents

- [Intro](#intro)
- [Traditional Callbacks](#traditional-callbacks)
  - [Example](#example)
- [Signal Callbacks](#signal-callbacks)
  - [Connecting](#connecting)
    - [Example](#example-1)
  - [Yielding (Async)](#yielding-async)
    - [Example](#example-2)
- [Ordering](#ordering)

<!-- TOC End -->
# Intro

If a method returns multiple values (for example an error result, and a user object) it will return these items via **callbacks**.

A callback is a function **you define**, which the SDK "calls back" when it is done processing a method.

There are multiple ways you can manage these callbacks, which can be used for difference use-cases.

# Traditional Callbacks

All methods that return via callback will have two optional parameters:

- Callback Target: This is the object which contains the callback function.

- Callback Name: This is the name of the callback function on the callback target.

- The callback function signature will also be listed with these parameters.

The syntax of this will be similar to that of `Object.connect`, taking the target object and the target function name.

When the method is done processing (this may take multiple frames, or may be instant depending on the method used), the callback function will be called, and the results will be passed to the callback as parameters.

**It is recommended that you stick to this method unless you understand the signal-based approach properly.**

## Example

```gdscript
var discord: Discord.Core = Discord.Core.new()
var users: Discord.UserManager


func _ready() -> void:
    discord.create(APP_ID, Discord.CreateFlags.DEFAULT)
    users = discord.get_user_manager()

    users.get_user(425340416531890178, self, "_get_user_callback")
    # You can put other code here and, depending on the function used,
    # it may be called before or after the callback is run.
    print("In this case, this will print before the callback.")


func _get_user_callback(result: int, user: Discord.User) -> void:
    if result != Discord.Result.OK:
        print("Failed to fetch the user: ", result)
    else:
        print("Fetched user: @", user.username, "#", user.discriminator)


func _process(_delta: float) -> void:
    # It is important that `run_callbacks` is run every frame.
    var result: int = discord.run_callbacks()
    if result != Discord.Result.OK:
        print("Callbacks failed: ", result)
```

Output:

```txt
In this case, this will print before the callback.
Fetched user: @LennyPhoenix#0001
```

# Signal Callbacks

In addition to having optional target & name parameters, every method that returns via callback also has a corresponding signal that is emitted in addition to the callback function, for example:

The [`get_user`](Users#get-user) method returns via callback, but also has a corresponding [`get_user_callback`](Users#get-user-callback) signal, which can be used instead of the target & name parameters.

These signals work identically to the traditional callbacks, however they will always wait for at least one frame to emit the signal, this is to allow for `yield`ing after the function is called.

There are two typical ways that these signal based callbacks can be user:

## Connecting

These callbacks signals can be connected to another object like any other signal, and will direct all callbacks to the connected function.

### Example

```gdscript
var discord: Discord.Core = Discord.Core.new()
var users: Discord.UserManager


func _ready() -> void:
    discord.create(APP_ID, Discord.CreateFlags.DEFAULT)
    users = discord.get_user_manager()
    users.connect("get_user_callback", self, "_on_get_user_callback")
    # Note that ALL get_user callbacks will now be directed to
    # _on_get_user_callback, meaning it will be difficult 
    # to differentiate where they have come from.

    users.get_user(425340416531890178)
    # This following code will ALWAYS be called before the callback is run,
    # regardless of the function that has been called.
    print("This will always print before the callback.")


func _on_get_user_callback(result: int, user: Discord.User) -> void:
    if result != Discord.Result.OK:
        print("Failed to fetch the user: ", result)
    else:
        print("Fetched user: @", user.username, "#", user.discriminator)


func _process(_delta: float) -> void:
    # It is important that `run_callbacks` is run every frame.
    var result: int = discord.run_callbacks()
    if result != Discord.Result.OK:
        print("Callbacks failed: ", result)
```

Output:

```txt
This will always print before the callback.
Fetched user: @LennyPhoenix#0001
```

## Yielding (Async)

Because these callbacks use signals, it is possible to use the `yield` statement to wait for the signal to be emitted and capture the parameters that are passed.

This method is asynchronous, and will halt the current function until the signal is emitted, however it does not require another function to be created, making it easier to use if you have multiple instructions that need to be run in order.

### Example

```gdscript
var discord: Discord.Core = Discord.Core.new()
var users: Discord.UserManager


func _ready() -> void:
    discord.create(807697044516372541, Discord.CreateFlags.DEFAULT)
    users = discord.get_user_manager()

    # Note that we must yield in the same frame that we called the method
    # in, or the yield will not catch the signal in time.
    users.get_user(425340416531890178)

    print("This will print before the callback.")

    # This will wait until the callback is emitted:
    var ret: Array = yield(users, "get_user_callback")

    print("Callback emitted...")

    # Because the signal has multiple parameters, we capture them
    # as an array.
    var result: int = ret[0]
    var user: Discord.User = ret[1]

    # We can now process the callback data normally.
    if result != Discord.Result.OK:
        print("Failed to fetch the user: ", result)
    else:
        print("Fetched user: @", user.username, "#", user.discriminator)


func _process(_delta: float) -> void:
    # It is important that `run_callbacks` is run every frame.
    var result: int = discord.run_callbacks()
    if result != Discord.Result.OK:
        print("Callbacks failed: ", result)
```

Output:

```txt
This will print before the callback.
Callback emitted...
Fetched user: @LennyPhoenix#0001
```

# Ordering

Generally, these callback methods should all be executed within the same two-frame period, with the traditional callback being first and signals following up to a frame after.

```gdscript
var discord: Discord.Core = Discord.Core.new()
var users: Discord.UserManager


func _ready() -> void:
    discord.create(807697044516372541, Discord.CreateFlags.DEFAULT)
    users = discord.get_user_manager()
    users.connect("get_user_callback", self, "_connected_signal_callback")
    
    print("Start: ", OS.get_ticks_msec())

    users.get_user(425340416531890178, self, "_get_user_callback")

    var _ret: Array = yield(users, "get_user_callback")

    print("Yielded Signal Callback: ", OS.get_ticks_msec())


func _connected_signal_callback(_result: int, _user: Discord.User) -> void:
    print("Connected Signal Callback: ", OS.get_ticks_msec())


func _traditional_callback(_result: int, _user: Discord.User) -> void:
    print("Traditional Callback: ", OS.get_ticks_msec())


func _process(_delta: float) -> void:
    # It is important that `run_callbacks` is run every frame.
    var result: int = discord.run_callbacks()
    if result != Discord.Result.OK:
        print("Callbacks failed: ", result)
```

Output:

```txt
Start: 492
Traditional Callback: 728
Connected Signal Callback: 730
Yielded Signal Callback: 731
```

As you can see from this output, the traditional callback is first, with the connected and yielded callbacks in second and third place.

Like stated before, the signal-based callbacks can be up to a frame behind the traditional callback depending on the called method.
