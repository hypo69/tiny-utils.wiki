# Modules Overview

This module provides a collection of utilities for handling various data formats, including text, JSON, CSV, and Excel files, as well as image and video processing. Each section includes functions and classes designed to simplify data manipulation, file operations, and media handling.

## Navigation

- **Printing**
  - [`pprint()`](https://github.com/hypo69/tiny-utils/wiki/Printing#pprint-function)  
    A versatile function that handles various data types and structures such as strings, dictionaries, lists, and objects. It supports file reading when a file path is provided as a string.

- **Files and Directories**
  - [`save_text_file()`](https://github.com/hypo69/tiny-utils/wiki/Files-and-Directories#save_text_file)  
    Saves the provided data to a specified file.
  - [`read_text_file()`](https://github.com/hypo69/tiny-utils/wiki/Files-and-Directories#read_text_file)  
    Reads and returns the content of a text file.
  - [`get_filenames()`](https://github.com/hypo69/tiny-utils/wiki/Files-and-Directories#get_filenames)  
    Retrieves all filenames from a specified directory, with support for filtering by file extension and graceful error handling.
  - [`get_directory_names()`](https://github.com/hypo69/tiny-utils/wiki/Files-and-Directories#get_directory_names)  
    Retrieves all directory names from a specified directory, with support for filtering by directory name and graceful error handling.

- **JSON Read and Write**
  - [`j_dumps()`](https://github.com/hypo69/tiny-utils/wiki/JSON-read-and-write#j_dumps)  
    Serializes JSON or `SimpleNamespace` objects into JSON format and writes them to a file or returns the JSON data as a dictionary.
  - [`j_loads()`](https://github.com/hypo69/tiny-utils/wiki/JSON-read-and-write#j_loads)  
    Loads JSON or CSV data from a file, directory, or string.
  - [`j_loads_ns()`](https://github.com/hypo69/tiny-utils/wiki/JSON-read-and-write#j_loads_ns)  
    Loads JSON or CSV data from a file, directory, or string and converts it into `SimpleNamespace` objects.
  - [`merge_dicts()`](https://github.com/hypo69/tiny-utils/wiki/JSON-read-and-write#merge_dicts)  
    Merges a list of dictionaries into a single dictionary if they have the same structure.
  - [`convert_to_namespace()`](https://github.com/hypo69/tiny-utils/wiki/JSON-read-and-write#convert_to_namespace)  
    Converts a dictionary to a `SimpleNamespace` object.

- **CSV and XLS Read and Write**
  - [`read_csv_file()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#read_csv_file)  
    Reads the content of a CSV file and returns it as a list of dictionaries.
  - [`save_csv_file()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#save_csv_file)  
    Saves a list of dictionaries to a CSV file.
  - [`json_to_csv()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#json_to_csv)  
    Converts a list of dictionaries from JSON format to a CSV file.
  - [`csv_to_json()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#csv_to_json)  
    Converts CSV data to JSON format and saves it to a JSON file.
  - [`xls_to_json()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#xls_to_json)  
    Converts an Excel file to JSON format.
  - [`xls_to_json_all_sheets()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#xls_to_json)  
    Converts all sheets in an Excel file to JSON format and saves them to a file.
  - [`json_to_xls()`](https://github.com/hypo69/tiny-utils/wiki/CSV-and-XLS-read-and-write#xls_to_json)  
    Converts JSON data to an Excel file.

- **Image and Video**
  - [`save_png_from_url()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#save_png_from_url)  
    Saves a PNG image from a given URL.
  - [`save_png()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#save_png)  
    Saves a PNG image from raw data.
  - [`get_image_data()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#get_image_data)  
    Retrieves image data from a file or URL.
  - [`save_video_from_url()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#save_video_from_url)  
    Saves a video from a given URL.
  - [`get_video_data()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#get_video_data)  
    Retrieves video data from a file or URL.
  - [`TextToImageGenerator`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#texttoimagegenerator-class)  
    Generates PNG images of text lines using the Pillow library. Offers various configuration options for customizing the appearance of the generated images.
    - [`generate_images()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#generate_images)  
      Generates PNG images for a list of text lines.
    - [`assign_path()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#assign_path)  
      Determines the path for saving the output image.
    - [`generate_png()`](https://github.com/hypo69/tiny-utils/wiki/Image-and-video#generate_png)  
      Creates a PNG image with the given text.

- **Converters**
  - [`base64_to_tmpfile()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#base64_to_tmpfile)  
    Decodes Base64 encoded content and writes it to a temporary file with the same extension as the provided file name. Returns the path to the temporary file.
  - [`csv2dict()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#csv2dict)  
    function converts CSV data to `dict`, returning the data as a list of dictionaries or a list of values, depending on the CSV structure.
  - [`csv2json()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#csv2json)  
    function converts CSV data to JSON format, returning the data as a list of dictionaries or a list of values, depending on the CSV structure.
  - [`json2csv()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#json2csv)  
     function converts JSON data or a JSON file to CSV format with a comma delimiter and writes it to a specified CSV file.
  - [`dict2csv()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#dict2csv)  
     function saves a list of dictionaries to a CSV file.
  - [`dict2ns()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#dict2ns)  function recursively converts dictionaries to `SimpleNamespace` objects. It can handle nested dictionaries and lists of dictionaries, converting all of them into `SimpleNamespace` objects.
  - [`ns2dict()`](https://github.com/hypo69/tiny-utils/wiki/Convertors#ns2dict)  function recursively converts `SimpleNamespace` objects back into dictionaries. It can handle nested `SimpleNamespace` objects and lists of `SimpleNamespace` objects, converting all of them into dictionaries.
## Testing
  - [dict2namespace_namespace2dict](https://github.com/hypo69/tiny-utils/wiki/Testing#testing-guide-for-dict2namespace-and-namespace2dict-test-cases)
  - [jjson](https://github.com/hypo69/tiny-utils/wiki/Testing#testing-guide-for-the-test_jjson-module)
  - [pprint](https://github.com/hypo69/tiny-utils/wiki/Testing#testing-guide-for-the-pprint-module)