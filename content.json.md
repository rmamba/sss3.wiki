This file is located in hidden subfolder named `.sss3`. It is also present in S3 bucket! It contains all the information about directory and file structure. Comparing online and local file gives the user information of what changes have been made since last push/pull.

```JSON
{
  ".sss3": {
    "children": {
      "content.json": {
        "last_modified_timestamp": 1485902084.0222416, 
        "created_timestamp": 1485193414.5027652, 
        "crc": "7c71cf7ff765ddd78fffcac2eed56ae2", 
        "type": "file", 
        "size": 961
      }, 
      "config.json": {
        "last_modified_timestamp": 1484831126.4821935, 
        "created_timestamp": 1484830625.6165457, 
        "crc": "bff5d42e18df483841aa10df8b38cdd4", 
        "type": "file", 
        "size": 132
      }
    }
  }, 
  "sss3.py": {
    "last_modified_timestamp": 1485896769.4502654, 
    "created_timestamp": 1481651800.7150106, 
    "crc": "4013cd4011c16184eea9871ebede25dc", 
    "type": "file", 
    "size": 11843
  }, 
  "__init__.py": {
    "last_modified_timestamp": 1481651800.7150106, 
    "created_timestamp": 1481651800.7150106, 
    "crc": "d41d8cd98f00b204e9800998ecf8427e", 
    "type": "file", 
    "size": 0
  }, 
  "test.json": {
    "last_modified_timestamp": 1486126931.2528062, 
    "created_timestamp": 1486126732.7074502, 
    "crc": "8a30d9b3834ef46ad3b996edb06c72bf", 
    "type": "file", 
    "size": 1675
  }, 
  "test": {
    "children": {
      "test.txt.txt": {
        "last_modified_timestamp": 1486126927.9266162, 
        "created_timestamp": 1486126865.9750726, 
        "crc": "b5301fdbf2ba41520b255a651c7017b1", 
        "type": "file", 
        "size": 5
      }
    }
  }, 
  "jsonprinter.py": {
    "last_modified_timestamp": 1486126793.6619365, 
    "created_timestamp": 1485292416.2225938, 
    "crc": "6771abfdaa6c64567a6331dacc5ca706", 
    "type": "file", 
    "size": 1919
  }
}
```

This json represents this directory structure:

root
* jsonprinter.py
* test.json
* __init__.py
* sss3.py
* test
 * test.txt.txt
* .sss3
 * content.json
 * config.json