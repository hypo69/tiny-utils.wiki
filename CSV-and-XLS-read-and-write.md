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

# `xls` Module

## `xls_to_json()`

The `xls_to_json` function converts an Excel file to JSON format. 

### How the function works:

1. **Read Excel File**: Utilizes `pandas` to read the Excel file into a DataFrame.
2. **Convert to JSON**: Converts the DataFrame to JSON format.
3. **Save JSON**: Optionally saves the JSON data to a file.
4. **Error Handling**: Logs errors if file operations or conversions fail.

### Args:
- **xls_file (str | Path)**: Path to the input Excel file.
- **json_file (str | Path, optional)**: Path to the output JSON file. If not provided, JSON data is not saved to a file.
- **sheet_name (str, optional)**: The sheet name to be converted. If not provided, converts all sheets.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **SimpleNamespace | List[SimpleNamespace] | bool**: Returns `SimpleNamespace` or a list of `SimpleNamespace` if successful, `None` if the list is empty, or `False` if an error occurred.

### Raises:
- **FileNotFoundError**: If the Excel file does not exist.
- **Exception**: Logs error if file reading, conversion, or saving fails.

### Examples:

```python
>>> result = xls_to_json('input.xlsx', 'output.json')
>>> print(result)
[{'column1': 'value1', 'column2': 'value2'}, ...]

>>> result = xls_to_json('input.xlsx', sheet_name='Sheet1')
>>> print(result)
[{'column1': 'value1', 'column2': 'value2'}, ...]

>>> result = xls_to_json('input.xlsx')
>>> print(result)
[{'column1': 'value1', 'column2': 'value2'}, ...]
```

## `xls_to_json_all_sheets()`

The `xls_to_json_all_sheets` function converts all sheets in an Excel file to JSON format and saves them to a file.

### How the function works:

1. **Read All Sheets**: Utilizes `pandas` to read all sheets from the Excel file.
2. **Convert to JSON**: Converts each sheet to JSON format.
3. **Save JSON**: Saves the JSON data to a file.
4. **Error Handling**: Logs errors if file operations or conversions fail.

### Args:
- **xls_file (str | Path)**: Path to the input Excel file.
- **json_file (str | Path)**: Path to the output JSON file.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **bool**: `True` if successful, else `False`.

### Raises:
- **FileNotFoundError**: If the Excel file does not exist.
- **Exception**: Logs error if file reading, conversion, or saving fails.

### Examples:

```python
>>> success = xls_to_json_all_sheets('input.xlsx', 'output_all_sheets.json')
>>> print(success)
True
```

## `json_to_xls()`

The `json_to_xls` function converts JSON data to an Excel file.

### How the function works:

1. **Data Conversion**: Converts JSON data to a DataFrame using `pandas`.
2. **Save Excel**: Saves the DataFrame to an Excel file.
3. **Error Handling**: Logs errors if JSON conversion or file saving fails.

### Args:
- **json_data (List[Dict[str, str]])**: The JSON data to be converted to Excel.
- **xls_file_path (str | Path)**: Path to the output Excel file.
- **exc_info (bool, optional)**: If `True`, includes traceback information in the log. Defaults to `True`.

### Returns:
- **bool**: `True` if successful, else `False`.

### Examples:

```python
>>> json_data = [{'column1': 'value1', 'column2': 'value2'}]
>>> success = json_to_xls(json_data, 'output.xlsx')
>>> print(success)
True
```
