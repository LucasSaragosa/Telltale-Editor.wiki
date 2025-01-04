# Overview

The scripting system incorporates two parts: the editor scripting API and the Game Engine (ie Telltale Tool) API. The editor API contains all functionality related to The Telltale Editor. This allows you to write custom mod scripts, open files and do what you like with telltale games files. On the other hand, the Game Engine API provides _all_ of the functionality provided by the actual game engine (ie all the functions in Lua scripts). This allows those scripts to be run in this environment. These functions are defined for each game separately in their own Lua script and call underlying script functions provided by the internal C++ code. The internal functions are typically just prefixed with an underscore, followed by the same name. Don't use those, use the ones defined in the script for that game (eg Game/WD100.lua for Walking Dead Season 1). You do not have to ever (and should not) include those scripts, as they will be done automatically.

## Including files

You use `require("filename")` as normal. By prefixing the filename string with 'ToolLibrary/' this means that editor scripts (the library sub project in this repository) will be included on the path after that prefix. If not, then the file is searched for in game files in the current tool context (see the C++ documentation).

## Documentation

The documentation for script functionality is provided on the git-book documentation which can be found below.

[Gitbook Documentation](https://telltale-editor.gitbook.io/documentation-for-the-telltale-editor)

 Since there are many games by Telltale, the required functions and constants for each game will vary. Too see what is provided for a game, go to the Dev folder in the repository (or the ZIP of all library scripts within a release), then the Game folder, then the game ID folder of the game you want to view, and then all of the documentation is in the scripts which register tool functionality for a specific system in the game engine (such as LuaContainer.lua). These scripts begin with 'Lua', scripts without this prefix are likely scripts which register file format descriptions (meta classes) or other functionality related to the internal workings.