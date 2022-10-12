This wiki contains all the imformation about @acegoal07/file-tools you'll need

# Installation
```sh
npm i @acegoal07/file-tools
```

# Example
```js
const { UniversalFileTools, JsonFileTools } = require("@acegoal07/file-tools");

UniversalFileTools().createFile("hello.json", {});

const JsonData = JsonFileTools().readFile("hello.json");
```

# Available tools
> !! This package is still a working progress and more features will be added as time goes on !!

> As of the moment there are only 2 sections of tools Universal and Json more will come as the package is updated, if there are any tools you would like added please recomend them and i shall work on adding the tools to the package

## <a href="https://github.com/acegoal07/file-tools/wiki/UniversalFileTools">UniversalFileTools</a>
> These tools are available to use on all file types and shouldnt have any issues performing tasks with diffrent file types

## <a href="https://github.com/acegoal07/file-tools/wiki/JsonFileTools">JsonFileTools</a>
> These tools are specific to Json file and you will run into errors if you try and use tools with othe file types
