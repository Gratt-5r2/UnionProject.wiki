# function `CreateHook`

```cpp
class Hook<T> CreateHook( unsigned int or void* func_A, typename T func_B, enum HookType hook_type )
```

**Arguments:**  
`func_A` - the target function address or pointer which be hooked.  
`func_B` - the new compatible function pointer which should be called.  
`hook_type` - is a method of hook.  

**Return:**  
`Hook<T>` - object which contains information about source and destination functions.

⠀
# macro `CreateHookByName`
```cpp
class Hook<T> CreateHookByName( typename T func_A, typename T func_B, enum HookType hook_type )
```

**Arguments:**  
`func_A` - the target function pointer which be hooked.  
`func_B` - the new compatible function pointer which should be called.  
`hook_type` - is a method of hook.  

**Return:**  
`Hook<T>` - object which contains information about source and destination functions.
### Note
This macro uses a `FindEngineAddress` to automatically find the address in the engine.  
Use this macro to create plugins for a few engine platforms.

⠀
# function `FindEngineAddress`
This function uses to automatically find the address in the engine with the most appropriate signature.
```cpp
unsigned int FindEngineAddress( string function_name, string type_anchor )
```

**Arguments:**   
`function_name` - name of the engine address (`&oCNpc::Enable`).  
`type_anchor` - among which signatures to search (`void(__thiscall*)(const zVEC3&)`).

**Return:**  
`unsigned int` - found address. Or `0` if not found.