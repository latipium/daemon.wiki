# Get Environmental Information
Gets an object containing different aspects of the environment on the system.

### Request
```http
GET http://localhost:43475/environment
```

### Response
```json
{
    "OS": "linux",
    "Variables": {
        "_": "/usr/bin/mono",
        "DISPLAY": ":0",
        "TERM": "xterm",
        "USER": "zach",
        "HOSTNAME": "my-computer",
        "PWD": "/",
        "HOME": "/home/zach",
        "SHELL": "/bin/sh",
        (...)
    },
    "Is64Bit": true,
    "SpecialFolders": {
        "Desktop": "/home/zach/Desktop",
        "Programs": "",
        "MyDocuments": "/home/zach",
        "Favorites": "",
        "Startup": "",
        "Recent": "",
        "SendTo": "",
        "StartMenu": "",
        "MyMusic": "/home/zach/Music",
        "MyVideos": "/home/zach/Videos",
        "DesktopDirectory": "/home/zach/Desktop",
        "MyComputer": "",
        "NetworkShortcuts": "",
        "Fonts": "/home/zach/.fonts",
        "Templates": "/home/zach/Templates",
        "CommonStartMenu": "",
        "CommonPrograms": "",
        "CommonStartup": "",
        "CommonDesktopDirectory": "",
        "ApplicationData": "/home/zach/.config",
        "PrinterShortcuts": "",
        "LocalApplicationData": "/home/zach/.local/share",
        "InternetCache": "",
        "Cookies": "",
        "History": "",
        "CommonApplicationData": "/usr/share",
        "Windows": "",
        "System": "",
        "ProgramFiles": "",
        "MyPictures": "/home/zach/Pictures",
        "UserProfile": "/home/zach",
        "SystemX86": "",
        "ProgramFilesX86": "",
        "CommonProgramFiles": "",
        "CommonProgramFilesX86": "",
        "CommonTemplates": "/usr/share/templates",
        "CommonDocuments": "",
        "CommonAdminTools": "",
        "AdminTools": "",
        "CommonMusic": "",
        "CommonPictures": "",
        "CommonVideos": "",
        "Resources": "",
        "LocalizedResources": "",
        "CommonOemLinks": "",
        "CDBurning": ""
    }
}
```
