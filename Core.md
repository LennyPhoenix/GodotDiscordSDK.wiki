# Contents

- [Contents](#contents)
- [Core](#core)
  - [Description](#description)
  - [Methods](#methods)
    - [Create](#create)
      - [Arguments](#arguments)
      - [Optional Args](#optional-args)
      - [Returns](#returns)
    - [Set Log Hook](#set-log-hook)
      - [Arguments](#arguments-1)
      - [Returns](#returns-1)
    - [Run Callbacks](#run-callbacks)
      - [Returns](#returns-2)
    - [Get User Manager](#get-user-manager)
      - [Returns](#returns-3)
    - [Get Image Manager](#get-image-manager)
      - [Returns](#returns-4)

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

> `set_hook_log(min_level: Discord.LogLevel, hook_target: Object, hook_method: String) -> Discord.Result`

Registers a logging callback method with the minimum level of message to receive.

#### Arguments

- `min_level: Discord.LogLevel` - The minimum logging level to output.

- `hook_target: Object` - The hook target.

  `hook_method: String` - The hook method's name.

  `hook(level: int, message: String)`

#### Returns

`Discord.Result` - The result of the command, will always return `INVALID_COMMAND` if `Create` has not yet been called.

### Run Callbacks

> `run_callbacks() -> Discord.Result`

Runs any callbacks, it is recommended to put this in `_process`.

#### Returns

`Discord.Result` - The result of the command, will always return `INVALID_COMMAND` if `Create` has not yet been called.

### Get User Manager

> `get_user_manager() -> Discord.UserManager | Discord.Result`

Gets the User Manager for this Discord instance.

#### Returns

`Discord.UserManager` - The corresponding User Manager for this Discord instance.

**or**

`Discord.Result` - Will always return `Discord.Result.INVALID_COMMAND` if `Create` has not yet been called.

### Get Image Manager

> `get_image_manager() -> Discord.ImageManager | Discord.Result`

Gets the Image Manager for this Discord instance.

#### Returns

`Discord.ImageManager` - The corresponding Image Manager for this Discord instance.

**or**

`Discord.Result` - Will always return `Discord.Result.INVALID_COMMAND` if `Create` has not yet been called.
