[← Hooks](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)

[← Previous example 'Hello, world!'](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-example-%231)

# Add an instance number to the NPC name
Instance number is an index of the `Gothic.dat` bytecode which contains the initialization code. This number is used in the `InitByScript` functions of come classes. In this example, we uses the oCNpc class.

⠀
# Find the name
In the `Names` file find the line with the `oCNpc::InitByScript` function.

![image](https://user-images.githubusercontent.com/55413597/162564824-21b5a97e-fb12-431a-ae44-49084870d045.png)

⠀
# Create a new function declaration
Create a function by this [example](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks#types).
```cpp
void __fastcall oCNpc_InitByScript( oCNpc* _this, void*, int instance, int savegame );
```

⠀
# Create a hook
```cpp
auto Hook_oCNpc_InitByScript = CreateHookByName( &oCNpc::InitByScript, &oCNpc_InitByScript, Hook_Auto );
```

⠀
# Create a new function definition
The NPCs name is array. In the game used `0` element. To change the name use operators `+` of `zSTRING` class.
```cpp
void __fastcall oCNpc_InitByScript( oCNpc* _this, void* p0, int instance, int savegame ) {
  // TODO
  _this->name[0] = _this->name[0] + " " + zSTRING( instance );
}
```

⠀
# Call original method
Before of the name changing we should call the original functions.
```cpp
Hook_oCNpc_InitByScript( _this, p0, instance, savegame );
```

⠀
# Full code of this hook
```cpp
void __fastcall oCNpc_InitByScript( oCNpc* _this, void*, int instance, int savegame );

auto Hook_oCNpc_InitByScript = CreateHookByName( &oCNpc::InitByScript, &oCNpc_InitByScript, Hook_CallPatch );

void __fastcall oCNpc_InitByScript( oCNpc* _this, void* p0, int instance, int savegame ) {
  Hook_oCNpc_InitByScript( _this, p0, instance, savegame );
  _this->name[0] = _this->name[0] + " " + zSTRING( instance );
}
```

⠀
# Check the result
Compile, place `.dll` in the game, start the game.

![image](https://user-images.githubusercontent.com/55413597/162565352-7f74a410-6043-4bb4-8a32-653a08b4ae57.png)

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-example-%231) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)
