# `image` Module

## `save_png_from_url()`

The `save_png_from_url` function downloads an image from a URL and saves it locally asynchronously.

### How the function works:

1. **Image Download**: Uses `aiohttp` to fetch the image data from the URL.
2. **Error Handling**: Logs errors if the download fails.
3. **File Saving**: Calls `save_png` to save the image data to a file.

### Args:
- **image_url (str)**: The URL to download the image from.
- **filename (str | Path)**: The name of the file to save the image to.

### Returns:
- **str | None**: The path to the saved file or `None` if the operation failed.

### Raises:
- **Exception**: Logs errors if the image download fails.

### Examples:

```python
>>> asyncio.run(save_png_from_url("https://example.com/image.png", "local_image.png"))
'local_image.png'

>>> asyncio.run(save_png_from_url("https://example.com/image.png", Path("local_image.png")))
'local_image.png'
```

## `save_png()`

The `save_png` function saves image data in PNG format asynchronously.

### How the function works:

1. **Directory Creation**: Ensures that any necessary directories exist.
2. **File Writing**: Writes the binary image data to a file.
3. **Image Saving**: Opens the image with PIL and saves it in PNG format.
4. **Error Handling**: Logs errors if file operations or image saving fails.

### Args:
- **image_data (bytes)**: The binary image data.
- **file_name (str | Path)**: The name of the file to save the image to.

### Returns:
- **str | None**: The path to the saved file or `None` if the operation failed.

### Raises:
- **Exception**: Logs errors if file operations or image saving fails.

### Examples:

```python
>>> with open("example_image.png", "rb") as f:
...     image_data = f.read()
>>> asyncio.run(save_png(image_data, "saved_image.png"))
'saved_image.png'

>>> with open("example_image.png", "rb") as f:
...     image_data = f.read()
>>> asyncio.run(save_png(image_data, Path("saved_image.png")))
'saved_image.png'
```

## `get_image_data()`

The `get_image_data` function retrieves the binary data of a file if it exists.

### How the function works:

1. **File Existence Check**: Verifies if the file exists.
2. **File Reading**: Opens the file and reads its binary data.
3. **Error Handling**: Logs errors if file reading fails.

### Args:
- **file_name (str | Path)**: The name of the file to read.

### Returns:
- **bytes | None**: The binary data of the file if it exists, or `None` if the file is not found or an error occurred.

### Raises:
- **FileNotFoundError**: Logs an error if the file does not exist.
- **Exception**: Logs errors if file reading fails.

### Examples:

```python
>>> get_image_data("saved_image.png")
b'\x89PNG\r\n...'

>>> get_image_data("nonexistent_image.png")
None
```
# `video` Module

## `save_video_from_url()`

The `save_video_from_url` function downloads a video from a URL and saves it locally asynchronously.

### How the function works:

1. **Video Download**: Uses `aiohttp` to fetch the video data from the URL.
2. **Directory Creation**: Ensures that necessary directories are created.
3. **File Writing**: Writes the video data to a file in chunks.
4. **Error Handling**: Logs errors if download or file operations fail.

### Args:
- **url (str)**: The URL to download the video from.
- **save_path (str)**: The path to save the video file.

### Returns:
- **Optional[Path]**: The path to the saved file or `None` if the operation failed.

### Raises:
- **Exception**: Logs errors if the video download or file saving fails.

### Examples:

```python
>>> asyncio.run(save_video_from_url("https://example.com/video.mp4", "local_video.mp4"))
PosixPath('local_video.mp4')

>>> asyncio.run(save_video_from_url("https://example.com/video.mp4", Path("local_video.mp4")))
PosixPath('local_video.mp4')
```

## `get_video_data()`

The `get_video_data` function retrieves the binary data of a video file if it exists.

### How the function works:

1. **File Existence Check**: Verifies if the file exists.
2. **File Reading**: Opens the file and reads its binary data.
3. **Error Handling**: Logs errors if file reading fails.

### Args:
- **file_name (str)**: The path to the video file to read.

### Returns:
- **Optional[bytes]**: The binary data of the file if it exists, or `None` if the file is not found or an error occurred.

### Raises:
- **FileNotFoundError**: Logs an error if the file does not exist.
- **Exception**: Logs errors if file reading fails.

### Examples:

```python
>>> get_video_data("local_video.mp4")
b'\x00\x00\x00...'

>>> get_video_data("nonexistent_video.mp4")
None
```

## `main()`

The `main` function is a sample entry point to demonstrate how `save_video_from_url` can be used.

### How the function works:

1. **Setup**: Defines the URL and path for saving the video.
2. **Download**: Calls `save_video_from_url` to download and save the video.

### Example:

```python
>>> main()  # Downloads the video from the given URL and saves it locally.
```
# `text2png` Module

## `TextToImageGenerator` Class

The `TextToImageGenerator` class generates PNG images of text lines using the Pillow library. It offers various configuration options for customizing the appearance of the generated images.

### `__init__()`

Initializes the `TextToImageGenerator` class with default settings.

#### Attributes:
- **default_output_dir**: Default directory for output images (`./output`).
- **default_canvas_size**: Default size of the canvas (1024x1024 pixels).
- **default_padding**: Default padding percentage (10%).
- **default_background**: Default background color (`white`).
- **default_text_color**: Default text color (`black`).
- **default_log_level**: Default logging level (`WARNING`).

### `generate_images()`

Generates PNG images for a list of text lines.

#### Args:
- **lines (List[str])**: A list of text lines to convert to images.
- **output_dir (str | Path, optional)**: Directory to save the images. Defaults to `./output`.
- **font (str | ImageFont.ImageFont, optional)**: Font for the text. Defaults to `"sans-serif"`.
- **canvas_size (Tuple[int, int], optional)**: Size of the canvas in pixels. Defaults to (1024, 1024).
- **padding (float, optional)**: Percentage of canvas size to use as padding. Defaults to 0.10.
- **background_color (str, optional)**: Background color of the images. Defaults to `"white"`.
- **text_color (str, optional)**: Color of the text. Defaults to `"black"`.
- **log_level (int | str | bool, optional)**: Logging level. Defaults to `logging.WARNING`.
- **clobber (bool, optional)**: If `True`, overwrites existing files. Defaults to `False`.

#### Returns:
- **List[Path]**: List of paths to the generated images.

#### Raises:
- **Exception**: If unable to parse parameters or generate images.

### `setup_logging()`

Configures the logging settings.

#### Args:
- **level (int | str | bool, optional)**: Logging level. Defaults to `logging.WARNING`.

### `assign_path()`

Determines the path for saving the output image.

#### Args:
- **text (str)**: Text for which the path is assigned.
- **output_dir (str | Path)**: Directory to save the images.

#### Returns:
- **Path**: Path to the output image file.

#### Raises:
- **FileExistsError**: If the path is not a directory.
- **Exception**: If a filesystem error occurs.

### `center_text_position()`

Calculates the position to center the text on the canvas.

#### Args:
- **text_size (Tuple[int, int])**: Size of the text.
- **canvas_size (Tuple[int, int])**: Size of the canvas.
- **padding (float)**: Padding around the text.

#### Returns:
- **Tuple[int, int]**: Coordinates (x, y) to position the text.

#### Raises:
- **ValueError**: If the text is too large for the canvas.

### `generate_png()`

Creates a PNG image with the given text.

#### Args:
- **text (str)**: The text to render in the image.
- **font (str | ImageFont.ImageFont)**: Font for the text.
- **canvas_size (Tuple[int, int])**: Size of the canvas.
- **padding (float)**: Padding around the text.
- **background_color (str)**: Background color of the image.
- **text_color (str)**: Color of the text.

#### Returns:
- **Image**: A PIL `Image` object representing the generated PNG image.

#### Raises:
- **Exception**: If unable to generate the image.

### Example Usage

```python
async def main():
    generator = TextToImageGenerator()
    lines = ["Text 1", "Text 2", "Text 3"]
    output_dir = "./output"
    images = await generator.generate_images(lines, output_dir=output_dir)
    print(images)

await main()
```

```python
if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```
