[← Hooks](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)

These functions allow to redirect a call from function `A` to function `B`. And also return the call to function `A` if necessary.

# function `CreateHook`

```cpp
class Hook<T> CreateHook( unsigned int or void* func_A, typename T func_B, [enum HookType hook_type = Hook_Auto] )
```

**Arguments:**  
`func_A` - the target function address or pointer which be hooked.  
`func_B` - the new compatible function pointer which should be called.  
`hook_type` - is a method of hook.  

**Return:**  
`Hook<T>` - object which contains information about source and destination functions.

⠀
# macro `CreateHookByName`
This macro uses a `FindEngineAddress` to automatically find the address in the engine.
```cpp
class Hook<T> CreateHookByName( typename T func_A, typename T func_B, [enum HookType hook_type = Hook_Auto] )
```

**Arguments:**  
`func_A` - the target function pointer which be hooked.
`func_B` - the new compatible function pointer which should be called.  
`hook_type` - is a method of hook.  

**Return:**  
`Hook<T>` - object which contains information about source and destination functions.

⠀
# function `FindEngineAddress`
This function uses to automatically find the address in the engine.
```cpp
unsigned int FindEngineAddress( string function_name, string type_anchor )
```

**Arguments:**   
`function_name` - name of the engine address (`&oCNpc::Enable`).  
`type_anchor` - among which signatures to search (`void(__thiscall*)(const zVEC3&)`).

**Return:**  
`unsigned int` - found address. Or `0xFFFFFFFF` if not found.

⠀
# enum `HookType`  
`Hook_Detours` - changes the `func_A` function prologue. Guarantees 100% result, but can be incompatible with come modifications.  
`Hook_CallPatch` - changes all engine instructions which used an address of `func_A` function. No guarantees 100% result, because not all instructions has an explicit address in the engine bytecode. But this method are compatible with all modifications.  
`Hook_Auto` - tries the `Hook_CallPatch` at first. If unsuccessful, uses the `Hook_Detours`.

⠀
# NOTES:
**[1]** if you made a mistake in the hook using `CreateHookByName`, the system will show the problem on game start.

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Create-a-new-function) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-example-%231)