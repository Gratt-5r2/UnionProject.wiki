[← Home](https://github.com/Gratt-5r2/UnionProject/wiki)

The project is divided into 3 spaces.

***
### Union SDK
![image](https://user-images.githubusercontent.com/55413597/161410404-198dd91d-27fc-404d-ba5c-eb73de27de2c.png)

- 📁 **Union SDK** - for interact with Union library. Includes:
  * 📁 array - fast dynamic array
  * 📁 message - multiple dialog box
  * 📁 hook - interception of functions
  * 📁 map - linked list
  * 📁 crc32 - gets the hash of the file, module or buffer
  * 📁 console - outputs messages to the standard output device
  * 📁 vdfs - functions for working with the file system
  * 📁 union -  gets information about the settings and the current engine
  * 📁 timer - the gate of the cyclic function for an execution of the block in time
  * 📁 rowString - presentation of the text as separate lines
  * 📁 options - provides access to the settings of the game or SystemPack
  * 📁 utils - types and macro
  * 📁 thread - functions for working with threads
  * 📁 string - a convenient class for working with strings
  * 📄 UnionAfx - file to include the full API

***
### Gothic API
![image](https://user-images.githubusercontent.com/55413597/161410379-5b75497b-1247-4791-ac5a-70672b77ed69.png)

- 📁**Gothic API** - contains 4 folders for Gothic API and 1 folder for User API
  * 📁 G_xx_
    * 📁 API
      * 📁 Engine - all classes with the prefix `Z` for the engine logic.
      * 📁 Game - all classes with the prefix `O` for the game logic.
    * 📁 Global
      * 📄 ClassDef.cpp - the class declarators. This needed for correctly save/load game objects.
      * 📄 GlobalVariables.cpp - objects that uses directly by the engine. You can use them too.
      * 📄 StaticProperties.cpp - equivalent of the previous one. But for static variables of classes.
      * 📄 Names.cpp - this is list of the all known objects of the engine. Use it to find addresses or signatures.
    * 📁 User API - contains classes that included in the Gothic API classes (and named by classes). Use this interface if you want to add new method to all 4 engine APIs.

***
### Source code
![image](https://user-images.githubusercontent.com/55413597/161410398-75f7bcdc-044c-41a3-8d77-acf224594993.png)

- **Source code** - your workspace
  * 📁 plugin
    * 📄 Plugin.cpp - the main source file which contains standard callback functions.
    * 📄 Plugin.patch - integrated patch file for direct modification of the process memory when launching the plugin.
  * 📄 resource.rc - contains information about .patch file and plugin version.

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Introduction) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Default-functions)
