# Contents

- [Contents](#contents)
- [Activity Timestamps](#activity-timestamps)
  - [Description](#description)
  - [Properties](#properties)
    - [Start](#start)
    - [End](#end)
- [Activity Assets](#activity-assets)
  - [Description](#description-1)
  - [Properties](#properties-1)
    - [Large Image](#large-image)
    - [Large Text](#large-text)
    - [Small Image](#small-image)
    - [Small Text](#small-text)
- [Party Size](#party-size)
  - [Description](#description-2)
  - [Properties](#properties-2)
    - [Current Size](#current-size)
    - [Max Size](#max-size)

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

# Activity Assets

> `Discord.ActivityAssets`

Extends `Resource`.

## Description

Stores asset info for an activity.

## Properties

### Large Image

> `large_image: String`

The keyname of the large asset of an activity, limited to 127 characters.

Default: `""`

### Large Text

> `large_text: String`

The hover text for the large image of an activity, limited to 127 characters.

Default: `""`

### Small Image

> `small_image: String`

The keyname of the small asset of an activity, limited to 127 characters.

Default: `""`

### Small Text

> `small_text: String`

The hover text for the small image of an activity, limited to 127 characters.

Default: `""`

# Party Size

> `Discord.PartySize`

Extends `Resource`.

## Description

Stores info about the size of a party.

## Properties

### Current Size

> `current_size: int`

The current size of the party, a 32-bit integer.

Default: `0`

### Max Size

> `max_size: int`

The maximum size of the party, a 32-bit integer.

Default: `0`
