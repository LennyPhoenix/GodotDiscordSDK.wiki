> `Discord.Core`

Extends `Reference`.

## Description

The core of the SDK, controls all callbacks and managers.

## Methods

### Create

> `create(app_id: int, create_flags: Discord.CreateFlags) -> Discord.Result`

Initialises the Core.

`app_id: int` - The Discord application ID.

`create_flags: Discord.CreateFlags` - The flags to create with:

- `Discord.CreateFlags.DEFAULT` - Makes sure that Discord is currently running, and if not it will close the app, start Discord then reopen the application.

- `Discord.CreateFlags.NO_REQUIRE_DISCORD` - Will return `Discord.Result.INTERNAL_ERROR`.

Returns success via `Discord.Result`.

### Run Callbacks

> `run_callbacks() -> Discord.Result`

Runs any callbacks, it is recommended to put this in `_process`.

Returns success via `Discord.Result`, will always return `INVALID_COMMAND` if `Create` has not yet been called.

### Get User Manager

> `get_user_manager() -> [Discord.UserManager](https://github.com/LennyPhoenix/Godot-Discord-SDK/wiki/Users#user-manager) | Discord.Result`

Returns the User Manager for this Discord instance, will always return `Discord.Result.INVALID_COMMAND` if `Create` has not yet been called.

### Get Image Manager

> `get_image_manager() -> Discord.ImageManager | Discord.Result`

Returns the Image Manager for this Discord instance, will always return `Discord.Result.INVALID_COMMAND` if `Create` has not yet been called.
