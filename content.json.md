This file is located in hidden subfolder named `.sss3`. It is also present in S3 bucket! It contains all the information about directory and file structure. Comparing online and local file gives the user information of what changes have been made since last push/pull.

```JSON
{
    "type": "directory", 
    "name": "directory", 
    "children": [
        {
            "name": "slika1.bmp", 
            "last_modified_timestamp": 1479727463.4675713, 
            "crc": "d41d8cd98f00b204e9800998ecf8427e", 
            "created_timestamp": 1479727463.4675713, 
            "type": "file", 
            "size": 0
        }, 
        {
            "name": "slika2.bmp", 
            "last_modified_timestamp": 1479727471.962057, 
            "crc": "d41d8cd98f00b204e9800998ecf8427e", 
            "created_timestamp": 1479727463.4675713, 
            "type": "file", 
            "size": 0
        }, 
        {
            "type": "directory", 
            "name": "subfolder1", 
            "children": [
                {
                    "type": "directory", 
                    "name": "subfolder2", 
                    "children": [
                        {
                            "name": "slika3.bmp", 
                            "last_modified_timestamp": 1479727499.3746252, 
                            "crc": "d41d8cd98f00b204e9800998ecf8427e", 
                            "created_timestamp": 1479727499.3746252, 
                            "type": "file", 
                            "size": 0
                        }
                    ]
                }
            ]
        }
    ]
}
```

This json represents this directory structure:

root
* slika1.jpg
* slika2.jpg
* SubFolder1
  * SubFolder2
    * slika3.jpg