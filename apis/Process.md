# List Running Processes
Retrieves a list of the ids of all processes currently running that have been
spawned using these APIs.  These ids are internal, and are not the PIDs of the
processes.

### Request
```http
GET http://localhost:43475/process
```

### Response
```json
[1, 2, 3]
```

# Spawn Process
Spawns a new process.

### Request
```http
PUT http://localhost:43475/process/42
Content-Type: application/json
```
```json
{
    "Arguments": "",
    "EnvironmentalVariables": {},
    "FileName": "/bin/cat",
    "WorkingDirectory": "/"
}
```

### Response
```json
{
    "StdOut": [],
    "StdErr": [],
    "IsRunning": true,
    "ExitCode": -65537
}
```

# Write to Process
Writes a message to a process's STDIN stream.

### Request
```http
POST http://localhost:43475/process/42
Content-Type: text/plain
```
```
Hello, world!
```

### Response
```json
{
    "StdOut": [],
    "StdErr": [],
    "IsRunning": true,
    "ExitCode": -65537
}
```

# Read from Process
Reads messages from a process's STDOUT and STDERR streams.

### Request
```http
GET http://localhost:43475/process/42
```

### Response
```json
{
    "StdOut": [
        "Hello, world!"
    ],
    "StdErr": [],
    "IsRunning":true,
    "ExitCode":-65537
}
```

# Kill Process
Kills a process.

### Request
```http
DELETE http://localhost:43475/process/42
```

### Response
```json
{
    "StdOut": null,
    "StdErr": null,
    "IsRunning": false,
    "ExitCode": -65536
}
```

# Special Exit Codes
The exit code `-65536` is given to any process that does not exist, or has been
killed.  The exit code `-65537` is given to any process that has not yet exited.
