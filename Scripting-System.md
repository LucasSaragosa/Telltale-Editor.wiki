## Overview

The scripting system is responsible for executing, compiling and decompiling scripts. One of the key points here is also that this system needs to be able to manage multiple Lua versions at runtime. See [lua versions](#game-lua-versions) below for each game. There are three versions used: 5.0.2, 5.1.4, 5.2.3. 

## C++ API

The API is split into two sections, the high and low level API. The LuaManager class manages low level versioning and represents a version independent lua_State. No direct lua accesses can be made, unless through this class. This provides the functionality. The ScriptManager namespace is the high level API. Taking it the LuaManager (state) it provides higher level utilities such as decrypting and formatting Telltale scripts.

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