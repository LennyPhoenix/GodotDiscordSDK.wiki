# Contents

- [Image Dimensions](#image-dimensions)
- [Image Handle](#image-handle)
- [Image Manager](#image-manager)

# Image Dimensions

> `Discord.ImageDimensions`

Extends `Resource`.

## Description

Stores the dimensions of an image.

## Properties

### Width

> `width: int`

The width of the image, an unsigned 32-bit integer.

Default: `0`

### Height

> `height: int`

The height of the image, an unsigned 32-bit integer.

Default: `0`

# Image Handle

> `Discord.ImageHandle`

Extends `Resource`.

## Description

Contains image data.

## Properties

### Type

> `type: Discord.ImageType`

The type of the image.

Default: `Discord.ImageType.USER`

### ID

> `id: int`

The ID of the image, or the User ID of the user's avatar if `type` is `USER`.

Default: `0`

### Size

> `size: int`

The size of the image, an unsigned 32-bit integer.

Default: `0`

# Image Manager

> `Discord.ImageManager`

Extends `Reference`.

## Descriptions

Contains methods related to images.