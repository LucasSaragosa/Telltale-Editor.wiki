# Contents

1. [Build System](#build-system)
2. [Project structure](#project-structure)
3. [Overview and File Formats](#telltale-formats)

## Build System

This project uses CMake to build and manage different IDEs. Use the build scripts to build for each platform: Windows, MacOS or Linux.

## Project structure

The project is built in two parts: the ToolLibrary and the Editor. The tool library contains the API for managing the scripting, reading and writing files and file formats; while the Editor deals with all of the UI and the file editors.

The [scripting system](Scripting-System) is a large part of this tool. Most of the project builds upon this, so it is advised you look onto the wiki page for this first.

The project is split into multiple systems such as the scripting system, job scheduler, meta system, data stream management, etc. These are all separated into folders in the source.

## C++ API Structure

This project is separated into two sub-projects: the tool library and the editor. 

The tool library is a static library. This includes all of the modding related code which reads and writes files and actually interprets telltale files and the game engine. This also includes the Lua runtime management, job scheduler, and script management. 
This whole library is governed by the ToolContext struct, found in ToolContext.hpp. This context is a structure which is created by calling the create tool context function and then consequently freed after using the free function of it. 
This context should be created only once. It holds the state of the Lua runtime, the current game snapshot among other things. This is a _single threaded_ struct which gives you complete flexibility on what you do between the creation and deletion. It may post jobs to the job system but those will be forced to finish by the free context function.

On the other hand, the **editor** project is what contains all of the UI related code as well as executable runtime code. This manages command line arguments to the executable, and most importantly the management of how jobs are executed. 
The Telltale Editor class inside TelltaleEditor.hpp is where this is found. Like the tool context, only once instance can be present. This will create a tool context internally. By instantiating this, you can then execute command line arguments, any job, UI updates, etc. This represents the state of the actual editor application (including user configurations etc).

## Telltale Formats

The tool library is what deals with all of the file formats. The Meta system is the most important part of it. Most telltale files use this format. These files are called meta streams are a binary version of the reflected type. Telltale have their own reflection API, called Meta, and this system just holds a snapshot of all the classes, members and their state of the game engine. Meta streams are byte streams serialised  into a file and just hold a snapshot (ie a file) of the class. One class is typically serialised to a meta stream and it can contain many subclasses and arrays of members inside that class. These all of course eventually boil down the intrinsic types, ie strings and integer types. 

Other formats don't use this, such as shaders and FMOD sound banks. These however are the exception. The Meta C++ API of this library is relatively simple and can be followed in the source by the many comments. The idea is you find a class index by its name or hash (eg 'D3DMesh') and then you can create - and copy - instances of that class. You can then read and write serialise that class, ie load a file into that instance or save the snapshot of that instance to a file.