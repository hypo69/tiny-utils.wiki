# `base64_to_tmpfile` Module

## `base64_to_tmpfile()`

The `base64_to_tmpfile` function decodes Base64 encoded content and writes it to a temporary file with the same extension as the provided file name. It returns the path to the temporary file.

### How the function works:

1. **Extension Extraction**: Extracts the file extension from the provided file name.
2. **Temporary File Creation**: Creates a temporary file with the extracted extension.
3. **Content Decoding and Writing**: Decodes the Base64 content and writes it to the temporary file.
4. **Path Retrieval**: Returns the path to the created temporary file.

### Args:
- **content (str)**: Base64 encoded content to be decoded and written to the file.
- **file_name (str)**: Name of the file used to determine the extension of the temporary file.

### Returns:
- **str**: The path to the created temporary file.

### Raises:
- **Exception**: Logs errors if Base64 decoding or file operations fail.

### Examples:

```python
>>> base64_content = "SGVsbG8gd29ybGQh"  # Base64 encoded content of "Hello world!"
>>> file_name = "example.txt"
>>> tmp_file_path = base64_to_tmpfile(base64_content, file_name)
>>> print(f"Temporary file created at: {tmp_file_path}")
Temporary file created at: /tmp/tmpabcdef.txt
```
# `csv2json_csv2dict` Module

## `csv2dict()`

The `csv2dict` function converts CSV data to JSON format, returning the data as a list of dictionaries or a list of values, depending on the CSV structure.

### How the function works:

1. **File Reading**: Opens and reads the CSV file.
2. **Data Parsing**: Determines if the CSV has one or multiple columns and parses the data accordingly.
3. **Data Conversion**: Converts the CSV rows into a dictionary format or a list of values.
4. **Error Handling**: Logs errors if CSV reading or data conversion fails.

### Args:
- **csv_file (str | Path)**: Path to the CSV file to read.

### Returns:
- **dict | bool**: A dictionary containing the data from CSV converted to JSON format, or `False` if conversion failed.

### Raises:
- **Exception**: Logs error if unable to read CSV.

### Examples:

```python
>>> csv_file = 'data.csv'
>>> data = csv2dict(csv_file)
>>> print(data)
{'data': [{'name': 'John', 'age': '30', 'city': 'New York'}, {'name': 'Alice', 'age': '25', 'city': 'Los Angeles'}]}
```

## `csv2json()`

The `csv2json` function converts CSV data to JSON format and saves it to a JSON file.

### How the function works:

1. **CSV to Dictionary**: Uses `csv2dict` to convert CSV data into a dictionary format.
2. **JSON Writing**: Writes the converted data to a JSON file.
3. **Error Handling**: Logs errors if CSV reading or JSON writing fails.

### Args:
- **csv_file (str | Path)**: Path to the CSV file to read.
- **json_file (str | Path)**: Path to the JSON file to write.

### Returns:
- **dict**: A dictionary containing the data from CSV converted to JSON format, or an error message if conversion or writing failed.

### Raises:
- **Exception**: Logs error if unable to read CSV or write JSON.

### Examples:

```python
>>> csv_file = 'data.csv'
>>> json_file = 'data.json'
>>> data = csv2json(csv_file, json_file)
>>> print(data)
{'data': [{'name': 'John', 'age': '30', 'city': 'New York'}, {'name': 'Alice', 'age': '25', 'city': 'Los Angeles'}]}
```
# `json2csv_dict2csv` Module

## `json2csv()`

The `json2csv` function converts JSON data or a JSON file to CSV format with a comma delimiter and writes it to a specified CSV file.

### How the function works:

1. **Data Loading**: Determines the type of `json_data` and loads it accordingly.
2. **Header Extraction**: Extracts column headers from the first dictionary in the JSON data.
3. **CSV Writing**: Writes the JSON data to a CSV file using the extracted headers.

### Args:
- **json_data (str | list | dict | Path)**: JSON data as a string, list of dictionaries, a dictionary, or file path to a JSON file.
- **csv_file (str | Path)**: Path to the CSV file to write.

### Raises:
- **Exception**: If unable to parse JSON or write CSV, an error is logged and raised.

### Examples:

```python
>>> json_data_list = [{"name": "John", "age": 30, "city": "New York"}, {"name": "Alice", "age": 25, "city": "Los Angeles"}]
>>> json2csv(json_data_list, 'data.csv')
```

## `dict2csv()`

The `dict2csv` function saves a list of dictionaries to a CSV file.

### How the function works:

1. **Fieldnames Determination**: Identifies unique fieldnames across all dictionaries in the data list.
2. **CSV Writing**: Writes the list of dictionaries to a CSV file, including the fieldnames as headers.

### Args:
- **data (list[dict] | SimpleNamespace)**: List of dictionaries where each dictionary represents a row in the CSV.
- **csv_file (str | Path)**: Path to the CSV file where the data will be saved.

### Raises:
- **ValueError**: If the data list is empty.
- **Exception**: Logs any exceptions that occur during the CSV writing process.

### Examples:

```python
>>> sample_data = [
>>>     {'role': 'user', 'content': 'How can I save this dictionary to CSV?'},
>>>     {'role': 'assistant', 'content': 'You can use the csv module in Python.', 'sentiment': 'neutral'},
>>>     {'role': 'user', 'content': 'What if some fields are missing?'}
>>> ]
>>> dict2csv(sample_data, 'output.csv')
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
# `dicst2ns_ns2dict` Module

## `dict2ns()`

The `dict2ns` function recursively converts dictionaries to `SimpleNamespace` objects. It can handle nested dictionaries and lists of dictionaries, converting all of them into `SimpleNamespace` objects.

### How the function works:

1. **Dictionary Handling**: Recursively converts dictionaries to `SimpleNamespace` objects.
2. **List Handling**: Converts lists of dictionaries to lists of `SimpleNamespace` objects.
3. **Non-Dict Data**: Returns other data types unchanged.

### Args:
- **data (dict | list | any)**: The data to convert. This can be a dictionary, a list of dictionaries, or any other data type.

### Returns:
- **SimpleNamespace | list[SimpleNamespace] | any**: Converted data as a `SimpleNamespace` object or a list of `SimpleNamespace` objects, or the original data if it is not a dictionary or list.

### Example:

```python
>>> data_dict = {
...     "name": "Alice",
...     "age": 30,
...     "address": {
...         "street": "123 Main St",
...         "city": "Wonderland"
...     }
... }
>>> ns_obj = dict2ns(data_dict)
>>> print(ns_obj.name)
Alice
>>> print(ns_obj.address.street)
123 Main St
```

## `ns2dict()`

The `ns2dict` function recursively converts `SimpleNamespace` objects back into dictionaries. It can handle nested `SimpleNamespace` objects and lists of `SimpleNamespace` objects, converting all of them into dictionaries.

### How the function works:

1. **SimpleNamespace Handling**: Converts `SimpleNamespace` objects to dictionaries by iterating through their attributes.
2. **List Handling**: Converts lists of `SimpleNamespace` objects to lists of dictionaries.
3. **Non-SimpleNamespace Data**: Returns other data types unchanged.

### Args:
- **data (Any)**: The data to convert. This can be a `SimpleNamespace` object, a list of `SimpleNamespace` objects, or any other data type.

### Returns:
- **Union[Dict[str, Any], List[Any]]**: Converted data as a dictionary or a list of dictionaries, or the original data if it is not a `SimpleNamespace` object or list.

### Example:

```python
>>> from types import SimpleNamespace
>>> ns_obj = SimpleNamespace(
...     name="Alice",
...     age=30,
...     address=SimpleNamespace(
...         street="123 Main St",
...         city="Wonderland"
...     )
... )
>>> data_dict = ns2dict(ns_obj)
>>> print(data_dict)
{'name': 'Alice', 'age': 30, 'address': {'street': '123 Main St', 'city': 'Wonderland'}}
