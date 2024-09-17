
# `jjson` Module

## `j_dumps()`

The `j_dumps` function serializes JSON or `SimpleNamespace` objects into JSON format and writes them to a file or returns the JSON data as a dictionary.

### How the function works:

1. **Data Conversion**: Converts `SimpleNamespace` objects into dictionaries recursively.
2. **File Handling**: Handles different file modes (`w`, `a`, `a+`) for writing JSON data.
3. **Error Handling**: Logs errors if file operations or JSON dumping fails.

### Args:
- **data (Dict | SimpleNamespace | List[Dict] | List[SimpleNamespace])**: JSON objects or `SimpleNamespace` objects to be dumped.
- **file_path (Optional[Path], optional)**: Path to the output file. If `None`, returns the JSON data as a dictionary. Defaults to `None`.
- **ensure_ascii (bool, optional)**: If `True`, escape non-ASCII characters in the JSON output. Defaults to `False`.
- **mode (str, optional)**: File open mode (`'w'` for overwrite, `'a'` for append, `'a+'` for prepend). Defaults to `'w'`.
- **exc_info (bool, optional)**: If `True`, log exceptions with traceback. Defaults to `True`.

### Returns:
- **Optional[Dict]**: The JSON data as a dictionary if successful, or `None` if an error occurred.

### Raises:
- **ValueError**: If the file mode is not supported.

### Examples:

```python
>>> j_dumps({"key": "value"}, "output.json")
# Writes {"key": "value"} to 'output.json'

>>> j_dumps([{"key1": "value1"}, {"key2": "value2"}], "output.json")
# Writes combined JSON data to 'output.json': [{"key1": "value1"}, {"key2": "value2"}]

>>> j_dumps({"key": "value"}, None)
{'key': 'value'}
# Returns the JSON data as a dictionary

>>> j_dumps({"key": "value"}, "output.json", mode="a")
# Appends {"key": "value"} to 'output.json'

>>> j_dumps({"key": "value"}, "output.json", ensure_ascii=True)
# Writes {"key": "value"} to 'output.json', ensuring ASCII encoding

>>> j_dumps({"key": "value"}, "output.json", mode="a+", ensure_ascii=True)
# Appends {"key": "value"} to 'output.json' and ensures ASCII encoding
```

## `j_loads()`

The `j_loads` function loads JSON or CSV data from a file, directory, or string and converts it into dictionaries or lists of dictionaries.

### How the function works:

1. **Data Loading**: Reads JSON or CSV data from the specified path and returns it as a dictionary or list of dictionaries.
2. **Directory Handling**: Handles directories by reading all JSON and CSV files within and combining their data.
3. **Error Handling**: Logs errors if files cannot be read or JSON data cannot be parsed.

### Args:
- **jjson (Path | Dict | str)**: Path to a file, directory, or JSON data as a string, or JSON object.
- **ordered (bool, optional)**: If `True`, returns `OrderedDict` instead of a regular dict to preserve element order. Defaults to `False`.
- **exc_info (bool, optional)**: If `True`, logs exceptions with traceback. Defaults to `True`.

### Returns:
- **Dict | List[Dict] | bool | None**: Returns a dictionary or list of dictionaries if successfully loaded. Returns `False` if an error occurred. Returns `None` if `jjson` is not found or cannot be read.

### Raises:
- **FileNotFoundError**: If the specified file is not found.
- **json.JSONDecodeError**: If JSON data could not be parsed.

### Examples:

```python
>>> j_loads('data.json')
{'key': 'value'}
# Loads JSON data from 'data.json'

>>> j_loads(Path('/path/to/directory'))
[{'key1': 'value1'}, {'key2': 'value2'}]
# Loads and combines JSON data from all files in the directory

>>> j_loads('{"key": "value"}')
{'key': 'value'}
# Loads JSON data from a string

>>> j_loads(Path('/path/to/file.csv'))
[{'column1': 'value1', 'column2': 'value2'}]
# Loads CSV data from 'file.csv'

>>> j_loads(Path('/path/to/nonexistent_file.json'))
False
# Returns False if the file does not exist

>>> j_loads(Path('/path/to/bad_json.json'))
False
# Returns False if the JSON data is invalid
```

## `j_loads_ns()`

The `j_loads_ns` function loads JSON or CSV data from a file, directory, or string and converts it into `SimpleNamespace` objects.

### How the function works:

1. **Data Loading**: Utilizes `j_loads` to load data.
2. **Conversion**: Converts dictionaries to `SimpleNamespace` objects.

### Args:
- **jjson (Path | SimpleNamespace | Dict | str)**: Path to a file, directory, or JSON data as a string, or JSON object.
- **ordered (bool, optional)**: If `True`, returns `OrderedDict` instead of a regular dict to preserve element order. Defaults to `False`.
- **exc_info (bool, optional)**: If `True`, logs exceptions with traceback. Defaults to `True`.

### Returns:
- **Optional[SimpleNamespace | List[SimpleNamespace]]**: Returns `SimpleNamespace` or a list of `SimpleNamespace` objects if successful. Returns `None` if `jjson` is not found or cannot be read.

### Examples:

```python
>>> j_loads_ns('data.json')
SimpleNamespace(key='value')
# Loads JSON data from 'data.json' and converts it to SimpleNamespace

>>> j_loads_ns(Path('/path/to/directory'))
[SimpleNamespace(key1='value1'), SimpleNamespace(key2='value2')]
# Loads and converts JSON data from all files in the directory to SimpleNamespace

>>> j_loads_ns('{"key": "value"}')
SimpleNamespace(key='value')
# Loads JSON data from a string and converts it to SimpleNamespace

>>> j_loads_ns(Path('/path/to/file.csv'))
[SimpleNamespace(column1='value1', column2='value2')]
# Loads CSV data from 'file.csv' and converts it to SimpleNamespace

>>> j_loads_ns(Path('/path/to/nonexistent_file.json'))
None
# Returns None if the file does not exist

>>> j_loads_ns(Path('/path/to/bad_json.json'))
None
# Returns None if the JSON data is invalid
```

## `merge_dicts()`

The `merge_dicts` function merges a list of dictionaries into a single dictionary if they have the same structure.

### How the function works:

1. **Recursive Merging**: Merges dictionaries recursively, handling nested dictionaries and lists.

### Args:
- **dict_list (List[dict])**: List of dictionaries to be merged.

### Returns:
- **dict**: A single merged dictionary.

### Examples:

```python
>>> merge_dicts([{'a': 1}, {'a': 2}])
{'a': 2}
# Merges dictionaries with the same key

>>> merge_dicts([{'a': {'b': 1}}, {'a': {'b': 2}}])
{'a': {'b': 2}}
# Merges nested dictionaries

>>> merge_dicts([{'a': [1]}, {'a': [2]}])
{'a': [2]}
# Merges lists within dictionaries

>>> merge_dicts([{'a': 1, 'b': 2}, {'a': 3, 'b': 4}])
{'a': 3, 'b': 4}
# Merges dictionaries with multiple keys
```

## `convert_to_namespace()`

The `convert_to_namespace` function converts a dictionary to a `SimpleNamespace` object.

### How the function works:

1. **Conversion**: Uses `dict2namespace` to convert a dictionary to a `SimpleNamespace`.

### Args:
- **data (dict)**: Dictionary to be converted.

### Returns:
- **SimpleNamespace**: Converted `SimpleNamespace` object.

### Examples:

```python
>>> convert_to_namespace({'key': 'value'})
SimpleNamespace(key='value')
# Converts a dictionary to SimpleNamespace

>>> convert_to_namespace({'a': 1, 'b': 2})
SimpleNamespace(a=1, b=2)
# Converts a dictionary with multiple keys

>>> convert_to_namespace({'nested': {'key': 'value'}})
SimpleNamespace(nested=SimpleNamespace(key='value'))
# Converts nested dictionaries to SimpleNamespace
```

## `load_json_file()`

The `load_json_file` function loads JSON data from a file.

### How the function works:

1. **File Reading**: Reads JSON data from the specified file.

### Args:
- **path (Path)**: Path to the JSON file.

### Returns:
- **dict**: JSON data as a dictionary.

### Examples:

```python
>>> load_json_file(Path('data.json'))
{'key': 'value'}
# Loads JSON data from 'data.json'

>>> load_json_file(Path('empty.json'))
{}
# Loads an empty JSON file

>>> load_json_file(Path('nonexistent_file.json'))
Traceback (most

 recent call last):
    ...
FileNotFoundError: [Errno 2] No such file or directory: 'nonexistent_file.json'
# Raises FileNotFoundError if the file does not exist
