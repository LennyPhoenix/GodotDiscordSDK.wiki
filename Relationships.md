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

## Signals

### Refresh

> `refresh()`

Fires at initialization when Discord has cached a snapshot of the current status of all your relationships. Wait for this to fire before calling `filter` within its callback.

### Relationship Update

> `relationship_update(relationship: Discord.Relationship)`

Fires when a relationship in the filtered list changes, like an updated presence or user attribute.

#### Arguments

- `relationship: Discord.Relationship` - The relationship that changed.
