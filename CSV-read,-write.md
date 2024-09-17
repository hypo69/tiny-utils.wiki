# `csv` Module

## `save_csv_file()`

The `save_csv_file` function saves a list of dictionaries to a CSV file.

### How the function works:

1. **File Path Handling**: Checks if the file exists and creates any necessary directories.
2. **File Writing**: Writes the data to the file, handling both appending and overwriting.
3. **Error Handling**: Logs errors if file operations fail.

### Args:
- **data (List[Dict[str, str]])**: List of dictionaries to be written to the CSV file.
- **file_path (str | Path)**: Path to the CSV file.
- **mode (str, optional)**: File open mode (`'a'` for append, `'w'` for write). Defaults to `'a'`.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **bool**: `True` if successful, else `False`.

### Raises:
- **Exception**: Logs error if file operations fail.

### Examples:

```python
>>> data = [{'role': 'user', 'content': 'Hello'}]
>>> success = save_csv_file(data=data, file_path='dialogue_log.csv')
>>> print(success)
True

>>> data = [{'role': 'user', 'content': 'Hello'}, {'role': 'assistant', 'content': 'Hi there!'}]
>>> success = save_csv_file(data=data, file_path='dialogue_log.csv', mode='w')
>>> print(success)
True
```

## `read_csv_file()`

The `read_csv_file` function reads the content of a CSV file and returns it as a list of dictionaries.

### How the function works:

1. **File Reading**: Opens and reads the CSV file.
2. **Data Conversion**: Converts the rows of the CSV file into dictionaries.
3. **Error Handling**: Logs errors if file operations or CSV reading fails.

### Args:
- **file_path (str | Path)**: Path to the CSV file.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **List[Dict[str, str]] | None**: The CSV file content as a list of dictionaries, or `None` if an error occurred.

### Raises:
- **FileNotFoundError**: If the file does not exist.
- **Exception**: Logs error if file reading fails.

### Examples:

```python
>>> data = read_csv_file(file_path='dialogue_log.csv')
>>> print(data)
[{'role': 'user', 'content': 'Hello'}, {'role': 'assistant', 'content': 'Hi there!'}]

>>> data = read_csv_file(file_path='nonexistent_file.csv')
>>> print(data)
None
```

## `json_to_csv()`

The `json_to_csv` function converts a list of dictionaries from JSON format to a CSV file.

### How the function works:

1. **Data Conversion**: Utilizes `save_csv_file` to write JSON data to a CSV file.
2. **Error Handling**: Logs errors if JSON data conversion or file writing fails.

### Args:
- **json_data (List[Dict[str, str]])**: The JSON data to be converted to CSV.
- **csv_file_path (str | Path)**: Path to the CSV file.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **bool**: `True` if successful, else `False`.

### Examples:

```python
>>> json_data = [{'role': 'user', 'content': 'Hello'}]
>>> success = json_to_csv(json_data, 'dialogue_log.csv')
>>> print(success)
True
```

## `csv_to_json()`

The `csv_to_json` function converts CSV data to JSON format and saves it to a JSON file.

### How the function works:

1. **Data Loading**: Uses `read_csv_file` to load CSV data.
2. **Data Conversion**: Converts CSV data to JSON format and writes it to a JSON file.
3. **Error Handling**: Logs errors if CSV reading or JSON writing fails.

### Args:
- **csv_file_path (str | Path)**: Path to the CSV file to read.
- **json_file_path (str | Path)**: Path to the JSON file to write.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **List[Dict[str, str]] | None**: The CSV data as a list of dictionaries, or `None` if an error occurred.

### Examples:

```python
>>> data = csv_to_json('dialogue_log.csv', 'dialogue_log.json')
>>> print(data)
[{'role': 'user', 'content': 'Hello'}, {'role': 'assistant', 'content': 'Hi there!'}]
```
