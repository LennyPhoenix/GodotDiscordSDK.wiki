# Contents

- [Contents](#contents)
- [Activity Timestamps](#activity-timestamps)
  - [Description](#description)
  - [Properties](#properties)
    - [Start](#start)
    - [End](#end)

# Activity Timestamps

> `Discord.ActivityTimestamps`

Extends `Resource`.

## Description

Stores timestamp info for an activity.

## Properties

### Start

> `start: int`

The starting unix timestamp of the activity. Set to have an "elapsed" timer.

Default: `0`

### End

> `end: int`

The ending unix timestamp of the activity. Set to have a "remaining" timer.

Default: `0`
