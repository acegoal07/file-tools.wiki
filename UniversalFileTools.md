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
* <a href="#deleteDir">`deleteDir`</a> - Deletes the specified folder
* <a href="#isDirEmpty">`isDirEmpty`</a> - Checks whether or not the specified folder contains files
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
> **Desciption** - Renames the specified file to the new provided name

**Paramaters:**
* `path {String}` - The path to the file you want to rename
* `newName {String} - The name you want to change the file to

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().renameFile("file.txt", "newName.txt")
```


***
## fileExists
> **Desciption** - Returns a boolean whether or not the file exists

**Paramaters:**
* `path {String} - The path to the file you want to check

**Returns:**
* `Boolean` - Returns a true or false for whether the file you checked exists or not

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

console.log(UniversalFileTools().fileExists("file.json"));
```

***
## dirExists
> **Desciption** - Returns a boolean whether or not the directory exists

**Paramaters:**
* `dir {String}` - The path to the directory you want to check

**Returns:**
* `Boolean` - Returns a true or false for whether the directory you checked exists or not

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

console.log(UniversalFileTools().fileExists("folder"));
```

***
## createDir
> **Desciption** - Creates a folder where you specify

**Paramaters:**
* `dir {String}` - The path to where you want the folder created

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().createDir("folder");
```

***
## deleteDir
> **Desciption** - Deletes the specified folder

**Paramaters:**
* `dir {String}` - The path to the directory
* `force {Boolean}` - Used to enable force deleting on folders containing items

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

// Without force
UniversalFileTools().deleteDir("folder");

// With force
UniversalFileTools().deleteDir("folder", true);
```

***
## isDirEmpty
> **Desciption** - Checks whether or not the specified folder contains files

**Paramaters:**
* `dir {String}` - The path to the directory
* `force {Boolean}` - Used to enable force deleting on folders containing items

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

// Without force
UniversalFileTools().deleteDir("folder");

// With force
UniversalFileTools().deleteDir("folder", true);
```

***
## readFile
> **Desciption** - Returns the data from the file you specify

**Paramaters:**
* `path {String}` - The path to the txt file you want to read

**Returns:**
* `Anything` - The data from the file

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

console.log(UniversalFileTools().readFile("file.txt"));
```

***
## writeFile
> **Desciption** - Writes data to the file you specify

**Paramaters:**
* `path {String}` - The path to the file you want to write the data to
* `data {Anything}` - The data you want to write to the file

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().writeFile("file.txt", "Hello World!");
```

***
## writeCopy
> **Desciption** -  Writes the data from one file to another

**Paramaters:**
* `path {String}` - The path to the file you want to get the data from
* `copyPath {String}` - The path to the file you want to write the data to

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().writeCopy("layout.txt", "newFile.txt");
```


***
## getFileType
> **Desciption** - Returns an array of file names with the specified file type

**Paramaters:**
* `dir {String}` - The path to the directory you want to search
* `fileType {String}` - The file type you want to get the names of

**Returns:**
* `Array` - An array filled with all the names of the files

**Example:**
```js
const { UniversalFileTools } = require("@acegoal07/file-tools");

console.log(UniversalFileTools().getFileTypes("txtFiles", "txt"));
```