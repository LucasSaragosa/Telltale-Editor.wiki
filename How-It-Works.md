# Contents

1. [Build System](#build-system)
2. [Project structure](#project-structure)

## Build System

This project uses CMake to build and manage different IDEs. Use the build scripts to build for each platform: Windows, MacOS or Linux.

## Project structure

The project is built in two parts: the ToolLibrary and the Editor. The tool library contains the API for managing the scripting, reading and writing files and file formats; while the Editor deals with all of the UI and the file editors.

The [scripting system](Scripting-System) is a large part of this tool. Most of the project builds upon this, so it is advised you look onto the wiki page for this first.