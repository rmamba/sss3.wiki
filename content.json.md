This file is located in hidden subfolder named `.sss3`. It is also present in S3 bucket! It contains all the information about directory and file structure. Comparing online and local file gives the user information of what changes have been made since last push/pull.

```JSON
{
  "files": {
    "slika1.jpg": {
      "CRC": 0102030405060708,
      "size": 65535,
      "created_timestamp": 70000.123,
      "last_modified_timestamp": 70000.123
    },
    "slika2.jpg": {
      "CRC": 0102030405060709,
      "size": 55535,
      "created_timestamp": 70000.123,
      "last_modified_timestamp": 70000.123
    }
  },
  "directories": {
    "SubFolder1": {
      "directories": {
        "SubFolder2": {
          "files": {
          "slika3": {
              "CRC": 0102030405060710,
              "size": 55535,
              "created_timestamp": 70000.123,
              "last_modified_timestamp": 70000.123
            }
          }
        }
      }
    }
  }
}
```

This json represents this directory structure:

root
* slika1.jpg
* slika2.jpg
* SubFolder1
  * SubFolder2
    * slika3.jpg