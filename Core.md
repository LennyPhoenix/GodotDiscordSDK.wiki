This module is the starting point for your Discord SDK application, and contains the [Core](#core) class which is required to access the other modules.

# Contents

- [Contents](#contents)
- [Core](#core)
  - [Description](#description)
  - [Methods](#methods)
    - [Create](#create)
    - [Set Log Hook](#set-log-hook)
    - [Run Callbacks](#run-callbacks)
    - [Get User Manager](#get-user-manager)
    - [Get Image Manager](#get-image-manager)
    - [Get Activity Manager](#get-activity-manager)
    - [Get Relationship Manager](#get-relationship-manager)
  - [Signals](#signals)
    - [Log Hook](#log-hook)

# Core

> `Discord.Core`

Extends `Reference`.

## Description

The core of the SDK, controls all callbacks and managers.

## Methods

### Create

> `create(app_id: int, create_flags: Discord.CreateFlags, [instance_id: int]) -> Discord.Result`

Initialises the Core.

#### Arguments

- `app_id: int` - The Discord application ID.

- `create_flags: Discord.CreateFlags` - The flags to create with:

  - `Discord.CreateFlags.DEFAULT` - Makes sure that Discord is currently running, and if not it will close the app, start Discord then reopen the application.

  - `Discord.CreateFlags.NO_REQUIRE_DISCORD` - Will return `Discord.Result.INTERNAL_ERROR` if Discord is not running.

#### Optional Args

- `instance_id: int` - The Discord client instance to use. Useful for [testing with multiple clients](https://discord.com/developers/docs/game-sdk/sdk-starter-guide#testing-locally-with-two-clients).

  Default: `None`

#### Returns

`Discord.Result` - The result from the command.

### Set Log Hook

> `set_hook_log(min_level: Discord.LogLevel, [hook_target: Object, hook_method: String]) -> Discord.Result`

Registers a logging callback method with the minimum level of message to receive.
Has a corresponding signal [`log_hook`](#log-hook) that can be used instead of the optional target & method args.
**This function must be run for the signal to work!**

#### Arguments

- `min_level: Discord.LogLevel` - The minimum logging level to output.

#### Optional Args

- `hook_target: Object` - The hook target.

  `hook_method: String` - The hook method's name.

  `log_hook(level: Discord.LogLevel, message: String)`

#### Returns

`Discord.Result` - The result of the command, will always return `INVALID_COMMAND` if `Create` has not yet been called.

### Run Callbacks

> `run_callbacks() -> Discord.Result`

Runs any callbacks, it is recommended to put this in `_process`.

#### Returns

`Discord.Result` - The result of the command, will always return `INVALID_COMMAND` if `Create` has not yet been called.

### Get User Manager

> `get_user_manager() -> Discord.UserManager`

Gets the User Manager for this Discord instance.

#### Returns

`Discord.UserManager` - The corresponding User Manager.

### Get Image Manager

> `get_image_manager() -> Discord.ImageManager`

Gets the Image Manager for this Discord instance.

#### Returns

`Discord.ImageManager` - The corresponding Image Manager.

### Get Activity Manager

> `get_activity_manager() -> Discord.ActivityManager`

Gets the Activity Manager for this Discord instance.

#### Returns

`Discord.ActivityManager` - The corresponding Activity Manager.

### Get Relationship Manager

> `get_relationship_manager() -> Discord.RelationshipManager`

Gets the Relationship Manager for this Discord instance.

#### Returns

`Discord.RelationshipManager` - The corresponding Relationship Manager.

## Signals

### Log Hook

> `log_hook(level: Discord.Result, message: String)`

Alternative to the object & method args of [`set_log_hook`](#set-log-hook).

#### Arguments

- `level: Discord.LogLevel` - The level of the log event.

- `message: String` - The log message.
