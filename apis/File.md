# Stat File
Determines if a file exists or not.

### Request
```http
GET http://localhost:43475/file/!2Fhome!2Fzach!2Ftest.txt?empty
```

### Response
```json
{
    "Path": "/home/zach/test.txt",
    "Exists": true,
    "Contents": null
}
```

# Read File
Reads all of the contents of a file.

### Request
```http
GET http://localhost:43475/file/!2Fhome!2Fzach!2Ftest.txt
```

### Response
```json
{
    "Path": "/home/zach/test.txt",
    "Exists": true,
    "Contents": "Hello, world!"
}
```

# Download File
Downloads a file from the Internet and saves it to a file.

### Request
```http
POST http://localhost:43475/file/!2Fhome!2Fzach!2Ftest.txt
Content-Type: text/plain
(...)

https://latipium.com/test.txt
```

### Response
```json
{
    "Path": "/home/zach/test.txt",
    "Exists": true,
    "Contents": null
}
```

# Write File
Writes all of the contents to a file.

### Request
```http
PUT http://localhost:43475/file/!2Fhome!2Fzach!2Ftest.txt
Content-Type: text/plain
```
```
Hello, world!
```

### Response
```json
{
    "Path": "/home/zach/test.txt",
    "Exists": true,
    "Contents": null
}
```

# Delete File
Deletes a file.

### Request
```http
DELETE http://localhost:43475/file/!2Fhome!2Fzach!2Ftest.txt
```

### Response
```json
{
    "Path": "/home/zach/test.txt",
    "Exists": false,
    "Contents": null
}
```
