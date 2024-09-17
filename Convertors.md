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
