## Overview

The scripting system is responsible for executing, compiling and decompiling scripts. One of the key points here is also that this system needs to be able to manage multiple Lua versions at runtime. See [lua versions](#game-lua-versions) below for each game. There are three versions used: 5.0.2, 5.1.4, 5.2.3. 

## Library Scripts

All library lua scripts can be found in the Dev folder in the repo. The [game registration script](#game-registration) as well as [classes registration script](#class-registration) can be found there. These are compiled into ZIP archives in releases. These scripts are responsible for all cross-platform and cross-game class definitions. Each game and platform (these, as well as a vendor, create what we call a 'game snapshot') has a specific set of classes in the game engine, in which each of them can be serialised with a specific file extension (eg d3dmesh). Follow the classes script for how this works.

## Multithreaded Information

The scripting system is not multithreaded. However, each of the worker threads in the Job Scheduler, as well as the main tool context all have their own Lua manager state. This allows scripts to be run on any thread. The key point is that they run *in isolation*. This is explained further in the Gitbook documentation (see below).

For serialisation, normalisation and specialisation, which Lua state a scripting meta class uses is not defined and any can be used. This means the code in them should be completely isolated and not access any other globals unless its specifically said that they will exist.

## Game Registration

All games are registered along with all of their associated data (lua versions, encryption keys, IDs, etc) in the Games.lua script. Each game table has to have the following keys:

1. Name: Full name of the game
2. ID: Short ID for the game which is unique. This should normally be if possible 2 to 4 characters followed by the season number (eg 100).
3. DefaultMetaVersion: The string meta version used for serialising classes. eg 'MBIN' and 'MSV6'.
4. LuaVersion: Must be one of '5.0.2', '5.1.4' or '5.2.3'.
5. Key: This is either a string if the key is for all games, or a map of platform name to encryption key. Should be a hexadecimal upper case string where each byte is exactly two characters (eg AA or 01). See [platforms](#valid-platforms) for a list of the valid platform names. Leave this key as '00' if we know there is one or are unsure but do not have the encryption key. This will error on load to ensure no crashes.

## Valid platforms

Below are the valid platform name strings that can be used:

1. MacOS
2. PC (for Windows)
3. Linux
4. PS3
5. PS4
6. XBOne (Xbox One)
7. NX (Nintendo Switch)
8. iPhone (includes iPad releases)
9. Wii
10. Android
11. Vita (PS Vita)
12. WiiU

## Class Registration

Classes (ie meta types, MetaClassDescription) are all registered in the class registration script, namely Classes.lua. This tends to delegate work for each game in that game's subfolder alongside that script. View that script for examples of how it works, as it is heavily documented.

## C++ API

The API is split into two sections, the high and low level API. The LuaManager class manages low level versioning and represents a version independent lua_State. No direct lua accesses can be made, unless through this class. This provides the functionality. The ScriptManager namespace is the high level API. Passing it the LuaManager (state) it provides higher level utilities such as decrypting and formatting Telltale scripts.

## Game Lua Versions

* Telltale Texas Hold’em: 5.0.2
* Bone: Out from Boneville: 5.0.2
* CSI: 3 Dimensions of Murder: 5.0.2
* Bone: The Great Cow Race: 5.0.2
* Sam & Max Save the World: 5.0.2
* CSI: Hard Evidence: 5.0.2
* Sam & Max Beyond Time and Space: 5.0.2
* Strong Bad’s Cool Game for Attractive People: 5.0.2
* Wallace & Gromit’s Grand Adventures: 5.0.2
* Tales of Monkey Island: 5.0.2
* CSI: Deadly Intent: 5.0.2
* Sam & Max: The Devil’s Playhouse: 5.1.4
* Hector: Badge of Carnage: 5.1.4
* Nelson Tethers: Puzzle Agent: 5.1.4
* CSI: Fatal Conspiracy: 5.1.4
* Poker Night at the Inventory: 5.1.4
* Back to the Future: The Game: 5.1.4
* Puzzle Agent 2: 5.1.4
* Jurassic Park: The Game: 5.1.4
* Law & Order: Legacies: 5.1.4
* The Walking Dead: Season One: 5.1.4
* Poker Night 2: 5.1.4
* The Wolf Among Us: 5.1.4
* The Walking Dead: Season Two: 5.1.4
* Tales from the Borderlands (2015 & 2021): 5.2.3
* Game of Thrones: 5.2.3
* Minecraft: Story Mode: 5.2.3
* The Walking Dead: Michonne: 5.2.3
* Batman: The Telltale Series: 5.2.3
* The Walking Dead: A New Frontier: 5.2.3
* Marvel’s Guardians of the Galaxy: The Telltale Series: 5.2.3
* Minecraft: Story Mode — Season 2: 5.2.3
* Batman: The Enemy Within: 5.2.3
* The Walking Dead: The Final Season: 5.2.3
* The Walking Dead: The Telltale Definitive Series: 5.2.3
* Sam and Max: Remastered: 5.2.3