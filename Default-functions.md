[← Home](https://github.com/Gratt-5r2/UnionProject/wiki)

Default functions is contains in the `plugin.cpp`. It are such functions that calls by the Union automatically. Each function is associated with a specific event in the engine. That mean if associated function called in the engine - it called in this project too.

# Functions list
Project includes the most popular and needed functions. These functions are enough to realize the logic of small plugins without modifying the engine.
```
• ƒ Game_Entry                  → happens in the engine entry point
• ƒ Game_Init                   → happens in the main menu initialized
• ƒ Game_Exit                   → happens before the game exit
• ƒ Game_PreLoop                → happens at start of the frame painting
• ƒ Game_Loop                   → happens at mid of the frame painting (normal frame loop)
• ƒ Game_PostLoop               → happens at and of the frame painting
• ƒ Game_MenuLoop               → happens loopen in the main menu only
• ƒ Game_SaveBegin              → happens before savegame
• ƒ Game_SaveEnd                → happens after savegame
• ➥ LoadBegin                  → called from other 'LoadEnd' functions
• ➥ LoadEnd                    → called from other 'LoadEnd' functions
• ƒ Game_LoadBegin_NewGame      → happens at the start of the new game loading
• ƒ Game_LoadEnd_NewGame        → happens at the end of the new game loading
• ƒ Game_LoadBegin_SaveGame     → happens at the start of the save game loading
• ƒ Game_LoadEnd_SaveGame       → happens at the end of the save game loading
• ƒ Game_LoadBegin_ChangeLevel  → happens at the start of the change level trigger
• ƒ Game_LoadEnd_ChangeLevel    → happens at the end of the change level trigger
• ƒ Game_LoadBegin_Trigger      → happens at the start of use the change level trigger (before change level)
• ƒ Game_LoadEnd_Trigger        → happens at the end of use the change level trigger (before change level)
• ƒ Game_PauseGame_Pause        → happens at game pause set
• ƒ Game_PauseGame_Unpause      → happens at game pause removed
• ƒ Game_DefineExternals        → happens before menu, at script funcs initialization
• ƒ Game_ApplyOptions           → happens after game options updated
```

# Declaration
To create a default function used the `dllexport` directive. Union will automatically find the functions and create an association for them. The association is created using a hook. One hook can call associated functions for some plugins. If the function is empty, the association is not created. This optimization automatically reduces the number of hook types.

# Extra
One new default function = one new engine hook. But Union has optimization. If you doesn't use function (function body is empty), then Union skip it. And hook for such function is not created.

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Project-hierarchy) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Build-options)