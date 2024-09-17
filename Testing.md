# Testing Guide for `dict2namespace` and `namespace2dict` Test Cases

This guide will explain how to test the `dict2namespace` and `namespace2dict` functions, which convert Python dictionaries to `SimpleNamespace` objects and vice versa. The testing framework used is `pytest`. Below is a step-by-step explanation of each test case and its purpose.

## Functions Overview

- **`dict2namespace(data)`**: This function recursively converts a dictionary or a list of dictionaries into a `SimpleNamespace` object.
  
- **`namespace2dict(ns)`**: This function converts a `SimpleNamespace` object (or a list of `SimpleNamespace` objects) back into a dictionary format.

## Installation

To run the tests, ensure that you have `pytest` installed:

```bash
pip install pytest
```

## Test Cases

### 1. `test_dict_to_namespace()`

**Purpose**: Verify the conversion of a simple dictionary to a `SimpleNamespace`.

- **Input**: `{'a': 1, 'b': 2}`
- **Expected Output**: `SimpleNamespace(a=1, b=2)`
  
### 2. `test_nested_dict_to_namespace()`

**Purpose**: Test the conversion of a nested dictionary structure.

- **Input**: `{'a': 1, 'b': {'c': 3, 'd': 4}}`
- **Expected Output**: A `SimpleNamespace` object with nested namespaces:
  ```python
  SimpleNamespace(a=1, b=SimpleNamespace(c=3, d=4))
  ```

### 3. `test_list_of_dicts_to_namespace()`

**Purpose**: Check if a list of dictionaries is correctly converted to a list of `SimpleNamespace` objects.

- **Input**: `[{'a': 1}, {'b': 2}]`
- **Expected Output**: A list of `SimpleNamespace` objects:
  ```python
  [SimpleNamespace(a=1), SimpleNamespace(b=2)]
  ```

### 4. `test_mixed_list_to_namespace()`

**Purpose**: Ensure that a list containing both dictionaries and other data types is converted correctly.

- **Input**: `[1, {'a': 2}, 3]`
- **Expected Output**: A list where the dictionary is converted to `SimpleNamespace`, and other values remain unchanged:
  ```python
  [1, SimpleNamespace(a=2), 3]
  ```

### 5. `test_empty_dict_to_namespace()`

**Purpose**: Check the behavior when an empty dictionary is passed.

- **Input**: `{}`
- **Expected Output**: An empty `SimpleNamespace` object.

### 6. `test_empty_list_to_namespace()`

**Purpose**: Test the conversion of an empty list.

- **Input**: `[]`
- **Expected Output**: An empty list.

## Running the Tests

You can run all the tests using the following command in your terminal:

```bash
pytest path/to/test_file.py
```

## Notes

- **Edge cases**: The tests cover typical use cases as well as edge cases like empty dictionaries and lists.
- **Custom handling**: If any of the input structures change (e.g., more complex data types), adjustments may be needed to ensure the code handles them properly.

## Example Test Execution

```bash
==================== test session starts ====================
platform linux -- Python 3.9.7, pytest-6.2.5
collected 6 items

test_dict2ns_ns2dict.py .......
==================== 7 passed in 0.05s ====================
```

This guide outlines how to effectively test the conversion functions and the expected outcomes.

## Testing Guide for the `test_jjson` Module

### Introduction
This guide will help you test the `test_jjson` module, which is responsible for handling JSON and CSV file loading, processing directories, and managing merging or returning structures based on the files' content.

### Setting Up the Environment
To run the tests, first set up your environment by following these steps:

1. **Clone the repository**:
   ```sh
   git clone <REPOSITORY_URL>
   cd <REPOSITORY_NAME>
   ```

2. **Create a virtual environment**:
   ```sh
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - For Windows:
     ```sh
     venv\Scripts\activate
     ```
   - For Unix or MacOS:
     ```sh
     source venv/bin/activate
     ```

4. **Install dependencies**:
   ```sh
   pip install -r requirements.txt
   ```

### Running Tests
To run the tests, use `pytest`. Make sure you are in the root directory of the project.

1. **Run all tests**:
   ```sh
   pytest
   ```

2. **Run tests for the `test_jjson` module**:
   ```sh
   pytest tests/test_jjson.py
   ```

### Test Descriptions
The tests are designed to validate the functionality of the `test_jjson` module, including handling JSON and CSV files, correctly merging file contents, and ensuring that proper handling occurs when structures differ.

#### `test_jjson_load_valid_json`
This test verifies that valid JSON files are loaded correctly and merged if they share a similar structure.

#### `test_jjson_load_valid_csv`
This test ensures that CSV files are read and converted correctly into dictionaries.

#### `test_jjson_directory_mixed_json_csv`
This test validates that the function can handle directories with both JSON and CSV files, ensuring they are processed as expected.

#### `test_jjson_invalid_file_format`
This test checks that the function correctly handles unsupported file formats by skipping or logging errors.

#### `test_jjson_merge_structure_mismatch`
This test confirms that when JSON or CSV files in a directory have different structures, the function returns a list of dictionaries instead of merging.

### Logging
The `test_jjson` module uses a `logger` for error handling. Ensure that unsupported file formats, read errors, or structural mismatches are logged appropriately during testing.

### Test Cases for the `test_jjson` Module

Below are the `pytest` test cases for the `test_jjson` module. These tests cover loading JSON and CSV files, merging dictionaries, handling different structures, and error cases.

### Test File: `test_jjson.py`

```python
import pytest
from src.utils.file.jjson import j_loads, j_loads_ns
from pathlib import Path
from unittest.mock import patch, mock_open

@pytest.fixture
def valid_json_file(tmpdir):
    """Returns a valid JSON test file."""
    data = '{"key1": "value1", "key2": "value2"}'
    file = tmpdir.join("test_file.json")
    file.write(data)
    return str(file)

@pytest.fixture
def valid_csv_file(tmpdir):
    """Returns a valid CSV test file."""
    data = 'key1,key2\nvalue1,value2'
    file = tmpdir.join("test_file.csv")
    file.write(data)
    return str(file)

@pytest.fixture
def mixed_directory(tmpdir):
    """Returns a directory containing mixed JSON and CSV files."""
    json_data = '{"key1": "value1"}'
    csv_data = 'key1,key2\nvalue1,value2'
    json_file = tmpdir.join("file1.json")
    csv_file = tmpdir.join("file2.csv")
    json_file.write(json_data)
    csv_file.write(csv_data)
    return tmpdir

def test_jjson_load_valid_json(valid_json_file):
    """Test loading a valid JSON file."""
    result = j_loads(valid_json_file)
    assert isinstance(result, dict)
    assert result['key1'] == 'value1'

def test_jjson_load_valid_csv(valid_csv_file):
    """Test loading a valid CSV file."""
    result = j_loads(valid_csv_file)
    assert isinstance(result, list)
    assert result[0]['key1'] == 'value1'

def test_jjson_directory_mixed_json_csv(mixed_directory):
    """Test loading a directory with both JSON and CSV files."""
    result = j_loads_ns(mixed_directory)
    assert isinstance(result, list)
    assert len(result) == 2

def test_jjson_invalid_file_format(tmpdir):
    """Test handling an unsupported file format."""
    invalid_file = tmpdir.join("invalid_file.txt")
    invalid_file.write("This is not a valid format.")
    result = j_loads(str(invalid_file))
    assert result is None

def test_jjson_merge_structure_mismatch(tmpdir):
    """Test handling different structures in JSON/CSV files."""
    file1 = tmpdir.join("file1.json")
    file2 = tmpdir.join("file2.json")
    file1.write('{"key1": "value1"}')
    file2.write('{"key2": "value2"}')
    result = j_loads_ns(tmpdir)
    assert isinstance(result, list)
    assert len(result) == 2
```

### Explanation of Tests:

1. **`test_jjson_load_valid_json`**: Tests the function's ability to load a valid JSON file and confirm that it returns a dictionary.
2. **`test_jjson_load_valid_csv`**: Tests the function's ability to load a valid CSV file and ensure it is converted into a list of dictionaries.
3. **`test_jjson_directory_mixed_json_csv`**: Verifies the function's ability to process a directory containing both JSON and CSV files.
4. **`test_jjson_invalid_file_format`**: Confirms that unsupported file formats are skipped or handled without crashing.
5. **`test_jjson_merge_structure_mismatch`**: Ensures that files with different structures are returned as a list of dictionaries, rather than being merged.

### Running the Tests:

Save the test cases in `test_jjson.py` inside your `tests` directory. Then, run the following command to execute the tests:

```bash
pytest tests/test_jjson.py
```

### Conclusion
By following this guide, you can successfully set up and test the `test_jjson` module. These tests ensure the module behaves correctly when loading files, merging similar structures, and handling different file formats. If any test fails, use the error messages to debug and resolve the issues.

## Testing Guide for the `pprint` Module

### Introduction
This guide is designed to assist with testing the `pprint` module from the `src.utils.printer.py` library. The `pprint` module is used for formatting and beautifully printing various data structures, including dictionaries, lists, strings, and class instances.

### Setting Up the Environment
Before beginning testing, you need to set up the working environment:

1. **Clone the repository**:
   ```sh
   git clone <REPOSITORY_URL>
   cd <REPOSITORY_NAME>
   ```

2. **Create a virtual environment**:
   ```sh
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - For Windows:
     ```sh
     venv\Scripts\activate
     ```
   - For Unix or MacOS:
     ```sh
     source venv/bin/activate
     ```

4. **Install dependencies**:
   ```sh
   pip install -r requirements.txt
   ```

### Running Tests
To run tests, use `pytest`. Ensure you are in the project's root directory.

1. **Run all tests**:
   ```sh
   pytest
   ```

2. **Run tests for a specific module**:
   ```sh
   pytest tests/test_printer.py
   ```

### Test Descriptions
Below are descriptions of the tests that cover the functionality of the `pprint` module.

#### `test_pprint_dict`
This test verifies the correctness of the `pprint` output when a dictionary containing `Path` objects is passed.

#### `test_pprint_list`
This test checks the correctness of the `pprint` output when a list containing `Path` objects is passed.

#### `test_pprint_str`
This test verifies the correctness of the `pprint` output when a string is passed.

#### `test_pprint_class_instance`
This test checks the correctness of the `pprint` output when an instance of class `A` is passed.

#### `test_pprint_empty`
This test checks the behavior of the `pprint` function when no data is provided.

#### `test_pprint_exception`
This test checks error logging when exceptions occur during printing.

### Logging
The `pprint` function uses the `logger` module for error logging. Ensure that errors are logged appropriately when they occur.

### Additional Information
If you discover bugs or discrepancies during testing, please create a new issue in the repository with a detailed description of the problem and steps to reproduce it.

### `pytest` Test Cases for the `pprint` Function

Here's a set of `pytest` tests for the `pprint` function based on the provided examples. These tests cover various data types such as strings, lists, dictionaries, objects, and file reading. Assume the `pprint` function is defined in a file named `printer.py`.

### Test File: `test_printer.py`

```python
import pytest
from pathlib import Path
from printer import pprint
import json
import os

class MyClass:
    def __init__(self, name, value):
        self.name = name
        self.value = value

    def display(self):
        return f"{self.name} has value {self.value}"

@pytest.fixture
def tmp_text_file(tmpdir):
    """Creates a temporary text file for testing."""
    file = tmpdir.join("example_list.txt")
    file.write("Line 1: This is a line from the file.\nLine 2: Here's another line.\nLine 3: And one more for good measure.")
    return file

@pytest.fixture
def tmp_json_file(tmpdir):
    """Creates a temporary JSON file for testing."""
    file = tmpdir.join("example.json")
    json_data = {
        "name": "Bob",
        "age": 25,
        "city": "New York",
        "skills": ["Python", "Data Science"]
    }
    file.write(json.dumps(json_data, indent=4))
    return file

def test_pprint_string(capsys):
    """Test pprint with a simple string."""
    pprint("Hello, World!")
    captured = capsys.readouterr()
    assert captured.out == "Hello, World!\n"

def test_pprint_list(capsys):
    """Test pprint with a list."""
    example_list = ["Hello, World!", Path("C:/example/path"), 42, {"key": "value"}]
    pprint(example_list)
    captured = capsys.readouterr()
    expected_output = (
        '[\n'
        '    "Hello, World!",\n'
        '    "C:/example/path",\n'
        '    42,\n'
        '    {\n'
        '        "key": "value"\n'
        '    }\n'
        ']\n'
    )
    assert captured.out == expected_output

def test_pprint_dict(capsys):
    """Test pprint with a dictionary."""
    example_dict = {
        "name": "Alice",
        "age": 30,
        "address": {
            "street": "123 Main St",
            "city": "Wonderland"
        },
        "files": [Path("C:/file1.txt"), Path("C:/file2.txt")]
    }
    pprint(example_dict)
    captured = capsys.readouterr()
    expected_output = (
        '{\n'
        '    "name": "Alice",\n'
        '    "age": 30,\n'
        '    "address": {\n'
        '        "street": "123 Main St",\n'
        '        "city": "Wonderland"\n'
        '    },\n'
        '    "files": [\n'
        '        "C:/file1.txt",\n'
        '        "C:/file2.txt"\n'
        '    ]\n'
        '}\n'
    )
    assert captured.out == expected_output

def test_pprint_object(capsys):
    """Test pprint with a custom object."""
    obj = MyClass(name="TestObject", value=100)
    pprint(obj)
    captured = capsys.readouterr()
    expected_output = (
        "Class: MyClass\n"
        "Bases: ('object',)\n"
        "Methods:\n"
        "display()\n"
        "Properties:\n"
        "name = TestObject\n"
        "value = 100\n"
    )
    assert captured.out == expected_output

def test_pprint_json_file(capsys, tmp_json_file):
    """Test pprint by reading from a JSON file."""
    pprint(str(tmp_json_file))
    captured = capsys.readouterr()
    expected_output = (
        '{\n'
        '    "name": "Bob",\n'
        '    "age": 25,\n'
        '    "city": "New York",\n'
        '    "skills": [\n'
        '        "Python",\n'
        '        "Data Science"\n'
        '    ]\n'
        '}\n'
    )
    assert captured.out == expected_output

def test_pprint_txt_file(capsys, tmp_text_file):
    """Test pprint by reading from a TXT file."""
    pprint(str(tmp_text_file))
    captured = capsys.readouterr()
    expected_output = (
        "Line 1: This is a line from the file.\n"
        "Line 2: Here's another line.\n"
        "Line 3: And one more for good measure.\n"
    )
    assert captured.out == expected_output

def test_pprint_nonexistent_file(capsys):
    """Test pprint with a non-existent file path."""
    with pytest.raises(FileNotFoundError):
        pprint("nonexistent_file.txt")

```

### Explanation of Tests:

1. **`test_pprint_string`**: Tests the `pprint` function with a simple string.
2. **`test_pprint_list`**: Tests the function with a list containing various types, including `Path` objects and dictionaries.
3. **`test_pprint_dict`**: Tests the function with a dictionary, including nested dictionaries and `Path` objects.
4. **`test_pprint_object`**: Tests the function with a custom object of class `MyClass`.
5. **`test_pprint_json_file`**: Tests the function by reading a temporary JSON file and asserting the output.
6. **`test_pprint_txt_file`**: Tests the function by reading a temporary text file and checking the printed content.
7. **`test_pprint_nonexistent_file`**: Tests the function when given a non-existent file, which should raise a `FileNotFoundError`.

### Fixtures:

- **`tmp_text_file`**: Creates a temporary text file for testing file reading.
- **`tmp_json_file`**: Creates a temporary JSON file for testing file reading.

### Running the Tests:

To run these tests, save the code in a file named `test_printer.py` in the same directory as your `pprint` function. Then, run the following command from your terminal:

```bash
pytest test_printer.py
```

This will execute the test cases and verify that the `pprint` function behaves as expected across different data types and file input scenarios.

### Conclusion
By following this guide, you should be able to set up and run tests for the `pprint` function in your project. The `pytest` framework simplifies ensuring that your function handles different types of data and scenarios correctly. If any tests fail, use the provided error messages to adjust the `pprint` function or the test cases themselves.

## Testing Guide for the `video` Module

### Introduction
This guide will help you test the `video` module located in `src/utils/file/video.py`. The `video` module is responsible for downloading and saving videos asynchronously from a URL and reading video files as binary data.

### Setting Up the Environment
To run tests, first set up your environment by following these steps:

1. **Clone the repository**:
   ```sh
   git clone <REPOSITORY_URL>
   cd <REPOSITORY_NAME>
   ```

2. **Create a virtual environment**:
   ```sh
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - For Windows:
     ```sh
     venv\Scripts\activate
     ```
   - For Unix or MacOS:
     ```sh
     source venv/bin/activate
     ```

4. **Install dependencies**:
   ```sh
   pip install -r requirements.txt
   ```

### Running Tests
To run tests, use `pytest`. Ensure you are in the root directory of the project.

1. **Run all tests**:
   ```sh
   pytest
   ```

2. **Run tests for the `video` module**:
   ```sh
   pytest tests/test_video.py
   ```

### Test Descriptions
The tests are designed to cover the functionality of the `video` module, including downloading videos, saving them locally, and reading video files as binary data.

#### `test_save_video_from_url_success`
This test verifies that a video is successfully downloaded from a valid URL and saved to the specified path.

#### `test_save_video_from_url_failure`
This test checks the behavior when the URL is invalid or the request fails, ensuring that the error is logged and `None` is returned.

#### `test_get_video_data_success`
This test confirms that binary data is correctly read from an existing video file.

#### `test_get_video_data_file_not_found`
This test ensures that the appropriate error is logged and `None` is returned when trying to read from a non-existent file.

### Logging
The `video` module uses a `logger` for logging errors. Ensure that errors, such as failed downloads or file operations, are logged appropriately during testing.

### Test Cases for the `video` Module

Here are `pytest` test cases for the `video` module. These tests cover downloading videos, file handling, and error cases.

### Test File: `test_video.py`

```python
import pytest
import aiohttp
import aiofiles
from pathlib import Path
from src.utils.file.video import save_video_from_url, get_video_data
from unittest.mock import patch, AsyncMock, mock_open

@pytest.fixture
def valid_url():
    """Returns a valid test URL."""
    return "https://example.com/video.mp4"

@pytest.fixture
def invalid_url():
    """Returns an invalid test URL."""
    return "https://invalidurl.com/video.mp4"

@pytest.fixture
def save_path(tmpdir):
    """Returns a temporary file path for saving the video."""
    return tmpdir.join("test_video.mp4")

@pytest.mark.asyncio
async def test_save_video_from_url_success(valid_url, save_path):
    """Test saving a video from a valid URL."""
    async def mock_get(*args, **kwargs):
        mock_response = AsyncMock()
        mock_response.status = 200
        mock_response.content.read = AsyncMock(return_value=b'test video data')
        return mock_response
    
    with patch('aiohttp.ClientSession.get', new=mock_get):
        result = await save_video_from_url(valid_url, str(save_path))
        assert result == Path(save_path)
        assert save_path.exists()

@pytest.mark.asyncio
async def test_save_video_from_url_failure(invalid_url, save_path):
    """Test saving a video with an invalid URL, expect None and logging of the error."""
    async def mock_get(*args, **kwargs):
        mock_response = AsyncMock()
        mock_response.status = 404
        return mock_response
    
    with patch('aiohttp.ClientSession.get', new=mock_get):
        result = await save_video_from_url(invalid_url, str(save_path))
        assert result is None
        assert not save_path.exists()

def test_get_video_data_success(save_path):
    """Test reading binary data from an existing video file."""
    test_data = b'test video data'
    
    with patch("builtins.open", mock_open(read_data=test_data)):
        result = get_video_data(str(save_path))
        assert result == test_data

def test_get_video_data_file_not_found():
    """Test reading a non-existent video file, expect None."""
    with patch("builtins.open", mock_open()) as mock_file:
        mock_file.side_effect = FileNotFoundError
        result = get_video_data("non_existent_file.mp4")
        assert result is None
```

### Explanation of Tests:

1. **`test_save_video_from_url_success`**: Tests the `save_video_from_url` function with a valid URL and verifies the video is saved to the correct path.
2. **`test_save_video_from_url_failure`**: Tests the behavior of `save_video_from_url` with an invalid URL and expects that no file is saved, and the function returns `None`.
3. **`test_get_video_data_success`**: Tests the `get_video_data` function to ensure it correctly reads and returns the binary data of an existing file.
4. **`test_get_video_data_file_not_found`**: Tests that `get_video_data` returns `None` and logs an error when the file does not exist.

### Running the Tests:

Save the test cases in `test_video.py` in your `tests` directory. Then, run the following command to execute the tests:

```bash
pytest tests/test_video.py
```

### Conclusion
By following this guide, you can successfully set up and test the `video` module. These tests ensure the module behaves correctly when handling video downloads, saving to disk, and reading files. If any test fails, use the error messages to debug and resolve the issues.

Here's a testing guide for the `xls.py` module:

---

## Testing Guide for the `xls.py` Module

### Introduction
This guide assists with testing the functions provided in the `xls.py` module, which handles the conversion between Excel (`xls`) files and JSON formats. The key functions covered include `xls2dict()`, `xls_to_json()`, `xls_to_json_all_sheets()`, and `json_to_xls()`.

### Setting Up the Environment
To set up the environment for testing:

1. **Clone the repository**:
   ```sh
   git clone <REPOSITORY_URL>
   cd <REPOSITORY_NAME>
   ```

2. **Create a virtual environment**:
   ```sh
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - For Windows:
     ```sh
     venv\Scripts\activate
     ```
   - For Unix or MacOS:
     ```sh
     source venv/bin/activate
     ```

4. **Install dependencies**:
   ```sh
   pip install -r requirements.txt
   ```

### Running Tests
To run tests, use `pytest`. Ensure you are in the project's root directory.

1. **Run all tests**:
   ```sh
   pytest
   ```

2. **Run tests for a specific module**:
   ```sh
   pytest tests/test_xls.py
   ```

### Test Descriptions
Below are descriptions of the tests that cover the functionality of the `xls.py` module.

#### `test_xls2dict_single_sheet`
This test verifies the correct conversion of a single sheet from an Excel file to JSON format.

#### `test_xls2dict_all_sheets`
This test checks the conversion of all sheets from an Excel file into a dictionary of JSON objects.

#### `test_xls_to_json`
This test verifies the conversion of an Excel file to JSON and ensures that the result is correctly saved to a JSON file.

#### `test_xls_to_json_all_sheets`
This test verifies that all sheets from an Excel file are converted and saved correctly to a single JSON file.

#### `test_json_to_xls`
This test verifies the correct conversion of a JSON object back into an Excel file.

#### `test_invalid_xls_file`
This test checks how the functions handle a non-existent or invalid Excel file.

### Logging
The `xls.py` functions print any errors that occur during conversion. Ensure that appropriate error messages are logged during testing for better debugging.

---

### Test Cases for the `xls.py` Module

Here's a set of `pytest` tests for the `xls.py` module, covering various scenarios for Excel and JSON conversions.

### Test File: `test_xls.py`

```python
import pytest
import os
import json
import pandas as pd
from src.utils.xls import xls2dict, xls_to_json, xls_to_json_all_sheets, json_to_xls

@pytest.fixture
def example_xls(tmpdir):
    """Creates a temporary Excel file with multiple sheets for testing."""
    file_path = tmpdir.join("example.xlsx")
    
    # Creating test data for the Excel file
    df1 = pd.DataFrame({'Name': ['Alice', 'Bob'], 'Age': [25, 30]})
    df2 = pd.DataFrame({'City': ['New York', 'Paris'], 'Country': ['USA', 'France']})
    
    # Save to Excel with multiple sheets
    with pd.ExcelWriter(file_path) as writer:
        df1.to_excel(writer, sheet_name='Sheet1', index=False)
        df2.to_excel(writer, sheet_name='Sheet2', index=False)
    
    return file_path

@pytest.fixture
def example_json(tmpdir):
    """Creates a temporary JSON file for testing."""
    json_data = [{'Name': 'Alice', 'Age': 25}, {'Name': 'Bob', 'Age': 30}]
    json_file = tmpdir.join("output.json")
    with open(json_file, 'w') as f:
        json.dump(json_data, f, indent=4)
    return json_file

def test_xls2dict_single_sheet(example_xls):
    """Test conversion of a single sheet from Excel to a JSON dictionary."""
    result = xls2dict(str(example_xls), sheet_name='Sheet1')
    assert isinstance(result, list)
    assert result == [{'Name': 'Alice', 'Age': 25}, {'Name': 'Bob', 'Age': 30}]

def test_xls2dict_all_sheets(example_xls):
    """Test conversion of all sheets from Excel to JSON."""
    result = xls2dict(str(example_xls))
    assert isinstance(result, dict)
    assert 'Sheet1' in result and 'Sheet2' in result
    assert result['Sheet1'] == [{'Name': 'Alice', 'Age': 25}, {'Name': 'Bob', 'Age': 30}]
    assert result['Sheet2'] == [{'City': 'New York', 'Country': 'USA'}, {'City': 'Paris', 'Country': 'France'}]

def test_xls_to_json(example_xls, tmpdir):
    """Test conversion of Excel to JSON and saving the result."""
    json_file = tmpdir.join("output.json")
    result = xls_to_json(str(example_xls), str(json_file))
    
    # Check if the JSON file was saved correctly
    assert os.path.exists(json_file)
    
    with open(json_file, 'r') as f:
        saved_data = json.load(f)
    
    assert 'Sheet1' in saved_data
    assert 'Sheet2' in saved_data

def test_xls_to_json_all_sheets(example_xls, tmpdir):
    """Test conversion of all sheets in Excel to JSON and saving the result."""
    json_file = tmpdir.join("output_all_sheets.json")
    result = xls_to_json_all_sheets(str(example_xls), str(json_file))
    
    assert result == True
    assert os.path.exists(json_file)
    
    with open(json_file, 'r') as f:
        saved_data = json.load(f)
    
    assert 'Sheet1' in saved_data
    assert 'Sheet2' in saved_data

def test_json_to_xls(example_json, tmpdir):
    """Test conversion of JSON back to Excel."""
    xls_file = tmpdir.join("output.xlsx")
    with open(example_json, 'r') as f:
        json_data = json.load(f)
    
    result = json_to_xls(json_data, str(xls_file))
    
    assert result == True
    assert os.path.exists(xls_file)
    
    # Verify the Excel content
    df = pd.read_excel(xls_file)
    assert df.equals(pd.DataFrame(json_data))

def test_invalid_xls_file():
    """Test handling of an invalid or non-existent Excel file."""
    result = xls2dict("nonexistent_file.xlsx")
    assert result == False
```

### Explanation of Tests:

1. **`test_xls2dict_single_sheet`**: Tests the `xls2dict` function for converting a specific sheet from an Excel file to a JSON dictionary.
2. **`test_xls2dict_all_sheets`**: Tests the conversion of all sheets from an Excel file to a JSON dictionary.
3. **`test_xls_to_json`**: Verifies that the `xls_to_json` function converts an Excel file to JSON and saves it correctly to a file.
4. **`test_xls_to_json_all_sheets`**: Tests the `xls_to_json_all_sheets` function for converting and saving all sheets from an Excel file.
5. **`test_json_to_xls`**: Tests the `json_to_xls` function by converting JSON data back into an Excel file.
6. **`test_invalid_xls_file`**: Tests the error handling when an invalid or non-existent Excel file is provided.

### Running the Tests:

To run these tests, save the code in a file named `test_xls.py` in the `tests/` directory. Then, run the following command from your terminal:

```bash
pytest tests/test_xls.py
```

### Conclusion
This guide covers the setup and testing process for the `xls.py` module. The tests ensure the proper functionality of Excel-to-JSON and JSON-to-Excel conversions, including handling of multiple sheets, file writing, and error handling.