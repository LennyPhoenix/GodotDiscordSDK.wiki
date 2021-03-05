# Contents

- [Contents](#contents)
- [Presence](#presence)
  - [Description](#description)
  - [Properties](#properties)
    - [Status](#status)
    - [Activity](#activity)

# Presence

> `Discord.Presence`

Extends `Resource`.

## Description

Contains information about a user's presence.

## Properties

### Status

> `status: Discord.Status`

The user's current online status.

Default: `Discord.Status.OFFLINE`

### Activity

> `activity: Discord.Activity`

The user's current activity.

Default: `new Discord.Activity`
*(Will appear as `[empty]` in the editor due to current limitations.)*
