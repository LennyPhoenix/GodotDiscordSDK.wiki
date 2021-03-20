This module (and its [corresponding manager](#image-manager)) helps you fetch data for images in Discord, mainly user's avatars.

<!-- TOC Start -->
# Contents

- [Image Type (Enum)](#image-type-enum)
  - [Description](#description)
  - [Items](#items)
- [Image Dimensions](#image-dimensions)
  - [Description](#description-1)
  - [Properties](#properties)
    - [Width](#width)
    - [Height](#height)
- [Image Handle](#image-handle)
  - [Description](#description-2)
  - [Properties](#properties-1)
    - [Type](#type)
    - [ID](#id)
    - [Size](#size)
- [Image Manager](#image-manager)
  - [Description](#description-3)
  - [Methods](#methods)
    - [Fetch](#fetch)
    - [Get Dimensions](#get-dimensions)
    - [Get Data](#get-data)
  - [Signals](#signals)
    - [Fetch (Callback)](#fetch-callback)
    - [Get Dimensions (Callback)](#get-dimensions-callback)
    - [Get Data (Callback)](#get-data-callback)

<!-- TOC End -->
# Image Type (Enum)

> `Discord.ImageType`

## Description

Enum for the different types of Discord images.

## Items

- `0: USER`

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

## Description

Contains methods related to images.

## Methods

### Fetch

> `fetch(handle: Discord.ImageHandle, refresh: bool, [callback_target: Object, callback_method: String]) -> void`

Prepares an image to later fetch data about it.
Has a corresponding signal [`fetch_callback`](#fetch-callback) that can be used instead of the optional target & method args.

#### Arguments

- `handle: Discord.ImageHandle` - The image data-handle, must contain the desired user ID and image size.

- `refresh: bool` - Whether to use the cached data or to fetch anew.

#### Optional Args

- `callback_target: Object` - The callback target.

  `callback_method: String` - The callback method's name.

  `fetch_callback(result: Discord.Result, handle: Discord.ImageHandle)`
  
#### Example

```gdscript
var discord: Discord.Core
var images: Discord.ImageManager


func _ready() -> void:
	# ...

	var handle: = Discord.ImageHandle.new()
	handle.id = 425340416531890178
	handle.size = 256
	images.fetch(handle, true, self, "_fetch_callback")


func _fetch_callback(result: int, handle: Discord.ImageHandle) -> void:
	if result != Discord.Result.OK:
		print("Failed to fetch user image: ", result)
		return

	print("Fetched image successfully!")

```

### Get Dimensions

> `get_dimensions(handle: Discord.ImageHandle, [callback_target: Object, callback_method: String]) -> void`

Get's the **original** dimensions for the given image, these will not necessarily match the image handle's `size` property in the case that the source image for the avatar is smaller than the requested size.
Has a corresponding signal [`get_dimensions_callback`](#get-dimensions-callback) that can be used instead of the optional target & method args.

#### Arguments

- `handle: Discord.ImageHandle` - The image data-handle.

#### Optional Args

- `callback_target: Object` - The callback target.

  `callback_method: String` - The callback method's name.

  `get_dimensions_callback(result: Discord.Result, dimensions: Discord.ImageDimensions)`

#### Example

```gdscript
var discord: Discord.Core
var images: Discord.ImageManager


func _ready() -> void:
	# ...

	var handle: = Discord.ImageHandle.new()
	handle.id = 425340416531890178
	handle.size = 256
	images.fetch(handle, true, self, "_fetch_callback")


func _fetch_callback(result: int, handle: Discord.ImageHandle) -> void:
	if result != Discord.Result.OK:
		print("Failed to fetch user image: ", result)
		return

	images.get_dimensions(handle, self, "_get_dimensions_callback")


func _get_dimensions_callback(result: int, dimensions: Discord.ImageDimensions) -> void:
	if result != Discord.Result.OK:
		print("Failed to get image dimensions: ", result)
		return

	print("Got image dimensions!")
	print("Width: ", dimensions.width)
	print("Height: ", dimensions.height)

```

### Get Data

> `get_data(handle: Discord.ImageHandle, [callback_target: Object, callback_method: String]) -> void`

Get's the image's byte-data in the format `Image.FORMAT_RGBA8`.
Has a corresponding signal [`get_data_callback`](#get-data-callback) that can be used instead of the optional target & method args.

#### Arguments

- `handle: Discord.ImageHandle` - The image data-handle.

#### Optional Args

- `callback_target: Object` - The callback target.

  `callback_method: String` - The callback method's name.
  
  `get_data_callback(result: Discord.Result, data: PoolByteArray)`
  
#### Example

```gdscript
var discord: Discord.Core
var images: Discord.ImageManager


func _ready() -> void:
	# ...

	var handle: = Discord.ImageHandle.new()
	handle.id = 425340416531890178
	handle.size = 256
	images.fetch(handle, true, self, "_fetch_callback")


func _fetch_callback(result: int, handle: Discord.ImageHandle) -> void:
	if result != Discord.Result.OK:
		print("Failed to fetch user image: ", result)
		return

	# Get the image's dimensions, we need these for later.
	images.get_dimensions(handle)
	var ret: Array = yield(images, "get_dimensions_callback")
	var result: int = ret[0]
	var dimensions: Discord.ImageDimensions = ret[1]

	if result != Discord.Result.OK:
		print("Failed to get image dimensions: ", result)
		return

	# Get the image's byte data.
	images.get_data(handle)
	ret = yield(images, "get_data_callback")
	result = ret[0]
	var data: PoolByteArray = ret[1]

	if result != Discord.Result.OK:
		print("Failed to get image data: ", result)
		return

	var image: = Image.new()
	image.create_from_data(
		dimensions.width, dimensions.height,
		false, Image.FORMAT_RGBA8, # Make sure to use RGBA8 image format.
		data
	)
	image.unlock()

	print("Created image from data: ", image)

```

## Signals

### Fetch (Callback)

> `fetch_callback(result: Discord.Result, handle: Discord.ImageHandle)`

Alternative to the object & method args of [`fetch`](#fetch).

#### Arguments

- `result: Discord.Result` - The result of the command.

- `handle: Discord.ImageHandle` - The resulting fetched image handle.

### Get Dimensions (Callback)

> `get_dimensions_callback(result: Discord.Result, dimensions: Discord.ImageDimensions)`

Alternative to the object & method args of [`get_dimensions`](#get-dimensions).

#### Arguments

- `result: Discord.Result` - The result of the command.

- `dimensions: Discord.ImageDimensions` - The source image's dimensions.

### Get Data (Callback)

> `get_data_callback(result: Discord.Result, data: PoolByteArray)`

Alternative to the object & method args of [`get_data`](#get-data).

#### Arguments

- `result: Discord.Result` - The result of the command.

- `data: PoolByteArray` - The raw byte data of the image, in the format `Image.FORMAT_RGBA8`.
