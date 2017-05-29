# Stat Directory
Gets information about a directory, such as whether or not it exists, and any
files or directories that are inside it.

### Request
```http
GET http://localhost:43475/directory/!2Fhome!2Fzach!2F
```

### Response
```json
{
    "Path": "/home/zach/",
    "Exists": true,
    "Files": [
        "/home/zach/.Xauthority",
        "/home/zach/.bash_history",
        "/home/zach/.recently-used"
    ],
    "Directories": [
        "/home/zach/.cache",
        "/home/zach/.config",
        "/home/zach/.dbus",
        "/home/zach/.gconf",
        "/home/zach/.gnome2",
        "/home/zach/.gnome2_private",
        "/home/zach/.local",
        "/home/zach/.mono"
    ]
}
```

# Make Directory
Creates a new directory if it does not already exist.

### Request
```http
PUT http://localhost:43475/directory/!2Fhome!2Fzach!2Ftest!2F
```

### Response
```json
{
    "Path": "/home/zach/test/",
    "Exists": true,
    "Files": [],
    "Directories": []
}
```

# Remove Directory
Deletes a directory if it is empty.

### Request
```http
DELETE http://localhost:43475/directory/!2Fhome!2Fzach!2Ftest!2F
```

### Response
```json
{
    "Path": "/home/zach/test/",
    "Exists": false,
    "Files": null,
    "Directories": null
}
```
