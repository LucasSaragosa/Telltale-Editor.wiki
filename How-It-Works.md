# Contents

1. [Build System](#build-system)
2. [Project structure](#project-structure)
3. [Overview and File Formats](#telltale-formats)
4. [Ways of using this project](#Ways-of-using-the-library)
5. [Running Scenes](#scene-api)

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

## Ways of using the library

The library is designed in a way that it is customisable. The TelltaleEditor class represents the state of the editor and optionally its UI. The UI is by default run but can be changed to not. This class not only manages the UI but most importantly the submission of jobs to facilitate modding commands, such as extracting archives and creating files. Communicate with the library from C++ (if you wish) using this class. It is advised to use modding scripts though.

You can do the following out of the box:

1. Run the executable with no command line arguments, running it as default,
2. Run the executable with command line arguments, running custom high-level scripts to aid modding or executing specific commands,
3. Modify the code to do more advanced modding, for example you can run custom scenes in a custom way modifying existing C++ code.

See the section on command line arguments in the main wiki page. You can do loads from there without needing to modify any C/C++ code.

## Running scenes

One of the core aims of this project is to be able to run scenes. This part of the library is inside the Editor sub-project as it is more high level and doesn't care about the file formats and indifferences between different game engine versions. 

Inside the renderer, the RenderContext class represents a renderable window on the users device that can run have the scene renderer and run into. Multiple scenes can be run from this one render context in a stack format, scenes higher in the stack rendered last, in essence being overlayed. 

The way this is done is by first creating a render context and this will create a window for the user. Then you push a scene to it. The scene pushed is the owned internally and there is no way of accessing it externally. It is not thread safe if you were to. To communicate with the running scene, you post scene messages to the scene (see SceneMessage struct in the same header file).

The scene runtime is managed completely by the render context it is owned by. The render context uses the job system and is a multithreaded double-buffered frame renderer where the generic agent updates and animation, etc, is run asynchronously and then rendered on the main thread. At one time, frame N is being rendered on the main thread (while in an render context update call) and frame N + 1 is being processed asynchronously simultaneously. 

Using a render context is very simple and just involves constructing it, posting a scene to it, and keeping on calling update to move on to the next frame.