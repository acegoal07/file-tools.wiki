> These tools can be used to on all file types

## Available Tools
* <a href="#createFile">`createFile`</a> - Creates a file at the location you provided
* <a href="#deleteFile">`deleteFile`</a> - Deletes the file you specify
* <a href="#moveFile">`moveFile`</a> - Moves the file from the old location to the new location
* <a href="#copyFile">`copyFile`</a> - Duplicates the file you specify
* <a href="#renameFile">`renameFile`</a> - Renames the specified file to the new provided name
* <a href="#fileExists">`fileExists`</a> - Returns a boolean whether or not the file exists
* <a href="#dirExists">`dirExists`</a> - Returns a boolean whether or not the directory exists
* <a href="#createDir">`createDir`</a> - Creates a folder where you specify
* <a href="#readFile">`readFile`</a> - Returns the data from the file you specify
* <a href="#writeFile">`writeFile`</a> - Writes data to the file you specify
* <a href="#writeCopy">`writeCopy`</a> - Writes the data from one file to another
* <a href="#getFileType">`getFileType`</a> - Returns an array of file names with the specified file type

***
## createFile
> **Desciption** - Creates a file at the location you provided

**Paramaters:**
* `path {String}` - The path to where you want to create the file
* `data {Anything}` - The data you want to put in the file

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().createFile("file.txt", "Hello World!");
```

***
## deleteFile
> **Desciption** - Deletes the file you specify

**Paramaters:**
* `path {String}` - The path to file you want to delete

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().deleteFile("file.txt");
```

***
## moveFile
> **Desciption** - Moves the file from the old location to the new location 

**Paramaters:**
* `path {String}` - The path to the file you want to move
* `newDir {String}` - The path to the folder you want to move the file to

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().moveFile("file.txt", "files/file.txt");
```

***
## copyFile
> **Desciption** - Duplicates the file you specify

**Paramaters:**
* `path {String}` - The path to the file you want to copy
* `copyPath {String}` - The path to the location you want the new file saved

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

// Just create copy duplicate of the file in the same directory
UniversalFileTools().copyFile("file.txt");
// Creates a copy with a new name or location
UniversalFileTools().copyFile("file.txt", "files/newFile.txt");
```

***
## renameFile
> **Desciption** - 

**Paramaters:**

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().renameFile("file.txt", "newName.txt")
```


***
## 
> **Desciption** - 

**Paramaters:**

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");
```


# More to be added

