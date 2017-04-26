# How to write a menu configuration
First, you need to surround everything with square brackets because it parses an array of items.  

***

For **separators**, just add `"separator"`.

***

You can use these **generic parameters** in any type of item (they are all optional):

|Keyword|Type|Description|
|-|-|-|
|`text`|String|You can assign a custom label|
|`icon`|String,ID|You can assign an icon resource (you should find one with internal icon viewer)|
|`items`|Array|Another array to create an internal submenu|

***

Here are options for a **file launcher**:

|Keyword|Type|Description|
|-|-|-|
|`path`|String|A **file** (generic or executable) you want to open|
|`args`|String|Arguments that will be passed at the executable that will be launched|
|`workDir`|String|The working directory of the executable that will be launched|

***

Instead here are options for an auto-indexed **folder**:

|Keyword|Type|Description|
|-|-|-|
|`path`|String|A **directory** you want to index|
|`mask`|Array of strings|Array that contains which files you want to be shown|
|`maxDepth`|Integer|Maximum dree depth to be indexed|
|`showHiddenFiles`|Boolean|_Self explanatory_|
|`showHiddenFolders`|Boolean|_Self explanatory_|
|`showOnlyFiles`|Boolean|Hides folders|
|`showOnlyFolders`|Boolean|Hides files|
|`sortByName`|Boolean|Sorts files (not folders) by name (default mode is by type)|

Note that if you have a folder in `path` and you put `items` together, they will be placed at the beginning of the submenu.

***

For **NirLauncher packages** put the path of the **nlp** file in `NirPack`

Full example:
```javascript
[
  {
    "text": "Local Disk",
    "path": "C:\\",
    "icon": "C:\\Windows\\System32\\imageres.dll,56"
    "maxDepth": 1,
    "items": [
      {
        "text": "Useless entry"
      }
    ]
  },
  "separator",
  {
    "path": "C:\\Windows\\System32\\cmd.exe",
    "args": "/k color 1e",
    "workDir": "D:\\",
    "items": [
      {
        "text": "Powershell",
        "path": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
      }
    ]
  },
  {
    "NirPack": "D:\\NirLauncher\\NirSoft\\nirsoft.nlp"
  },
  {
    "text": "Shutdown",
    "icon": "C:\\Windows\\System32\\shell32.dll,27",
    "path": "C:\\Windows\\System32\\shutdown.exe",
    "args": "-s"
  }
]
```