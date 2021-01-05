# Contents

- [User](#user)
- [User Manager](#user-manager)

# User

> `Discord.User`

Extends `Resource`.

## Description

Contains information about a User.

## Properties

### ID

> `id: int`

The ID of the user.

Default: `0`

### Username

> `username: String`

The username of the user, limited to 255 characters.

Default: `""`

### Discriminator

> `discriminator: String`

The user's unique tag, limited to 7 characters, but should only ever be 4 characters.

Default: `""`

### Avatar

> `avatar: String`

The hash of the user's avatar, limited to 127 characters.

Default: `""`

### Bot

> `bot: bool`

Whether the user is a bot user or not.

Default: `false`

# User Manager

> `Discord.UserManager`

Extends `Reference`.

## Description

Contains methods and events related to users.

## Methods

### Get Current User

> `get_current_user(callback_target: Object, callback_method: String) -> void`

Gets the current user, and returns it via a callback function:

`callback(result: Discord.Result, user: Discord.User) -> void`

Should only be called after the `current_user_update` signal is released.

### Get User

> `get_user(user_id: int, callback_target: Object, callback_method: String) -> void`

Gets the user of a given ID, and returns it via a callback function:

`callback(result: Discord.Result, user: Discord.User) -> void`

### Get Current User Premium Type

> `get_current_user_premium_type(callback_target: Object, callback_method: String) -> void`

Gets the current user's premium type, and returns it via a callback function:

`callback(result: Discord.Result, premium_type: Discord.PremiumType) -> void`

Should only be called after the `current_user_update` signal is released.

### Current User Has Flag

> `current_user_has_flag(user_flag: Discord.UserFlag) -> bool | Discord.Result`

Checks if the current user has the flag given, and returns a boolean.
If this fails, it will instead return the result.

Should only be called after the `current_user_update` signal is released.

## Signals

### Current User Update

> `current_user_update()`

Called when the user has updated their information, or when the user is first fetched.
