# Contents

- [Contents](#contents)
- [Presence](#presence)
  - [Description](#description)
  - [Properties](#properties)
    - [Status](#status)
    - [Activity](#activity)
- [Relationship](#relationship)
  - [Description](#description-1)
  - [Properties](#properties-1)
    - [Type](#type)
    - [User](#user)
    - [Presence](#presence-1)
- [RelationshipManager](#relationshipmanager)
  - [Description](#description-2)
  - [Methods](#methods)
    - [Filter](#filter)
  - [Signals](#signals)
    - [Refresh](#refresh)
    - [Relationship Update](#relationship-update)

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

# Relationship

> `Discord.Relationship`

Extends `Resource`.

## Description

Contains information about a relationship with a user.

## Properties

### Type

> `type: Discord.RelationshipType`

What kind of relationship it is.

Default: `Discord.RelationshipType.NONE`

### User

> `user: Discord.User`

The user the relationship is for.

Default: `new Discord.User`
*(Will appear as `[empty]` in the editor due to current limitations.)*

### Presence

> `presence: Discord.Presence`

The user's current presence.

Default: `new Discord.Presence`
*(Will appear as `[empty]` in the editor due to current limitations.)*

# RelationshipManager

> `Discord.RelationshipManager`

Extends `Reference`.

## Description

Contains methods and events related to relationships.

## Methods

### Filter

> `filter(filter_target: Object, filter_method: String)`

Sets the filter for any future relationship commands. Filter should return a boolean.
Because signals cannot return a value, this method does not have a corresponding signal callback.

**WILL NOT WORK BEFORE `refresh` IS EMITTED.**

#### Arguments

- `filter_target: Object` - The filter target.

  `filter_method: String` - The filter method's name.

  `filter(relationship: Discord.Relationship) -> bool`

#### Example

```gdscript
var discord: Discord.Core
var relationships: Discord.RelationshipManager

func _ready() -> void:
    relationship = discord.get_relationship_manager()

    yield(relationships, "refresh") # Wait for refresh
    relationships.filter(self, "_filter")


func _filter(relationship: Discord.Relationship) -> bool:
    return relationship.type == Discord.RelationshipType.FRIEND  # Only return `true` if they are a friend.

```

## Signals

### Refresh

> `refresh()`

Fires at initialization when Discord has cached a snapshot of the current status of all your relationships. Wait for this to fire before calling `filter` within its callback.

### Relationship Update

> `relationship_update(relationship: Discord.Relationship)`

Fires when a relationship in the filtered list changes, like an updated presence or user attribute.

#### Arguments

- `relationship: Discord.Relationship` - The relationship that changed.
