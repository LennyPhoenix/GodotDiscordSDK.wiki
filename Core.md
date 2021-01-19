# Contents

- [Contents](#contents)
- [Core](#core)
  - [Description](#description)
  - [Methods](#methods)
    - [Create](#create)
      - [Arguments](#arguments)
      - [Returns](#returns)
    - [Run Callbacks](#run-callbacks)
      - [Returns](#returns-1)
    - [Get User Manager](#get-user-manager)
      - [Returns](#returns-2)
    - [Get Image Manager](#get-image-manager)
      - [Returns](#returns-3)

# Core

> `Discord.Core`

Extends `Reference`.

## Description

The core of the SDK, controls all callbacks and managers.

## Methods

### Create

> `create(app_id: int, create_flags: Discord.CreateFlags) -> Discord.Result`

Initialises the Core.

#### Arguments

- `app_id: int` - The Discord application ID.

- `create_flags: Discord.CreateFlags` - The flags to create with:

  - `Discord.CreateFlags.DEFAULT` - Makes sure that Discord is currently running, and if not it will close the app, start Discord then reopen the application.

  - `Discord.CreateFlags.NO_REQUIRE_DISCORD` - Will return `Discord.Result.INTERNAL_ERROR`.

#### Returns

`Discord.Result` - The result from the command.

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
