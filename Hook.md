# class `Hook<T>`

**Properties:**\
`HookType Type` - information about this hook method - `Detours` or `CallPatch`.\
`HANDLE Hook` - pointer to the hook object.

**Methods:**\
`void* GetSourceAddress() const` - returns the original address of the target function.\
`void* GetReturnAddress() const` - returns the special pointer to call the original or next hooked function.\
`void* GetDestinationAddress() const` - returns the destination address of the new function.\
`void Disable() const` - permanent disable hook.\
`T CastToPointer() const` - returns the `return address` as a `T` function pointer.\
`operator T() const` - returns the `return address` as a `T` function pointer.

⠀
# enum `HookType`
`Hook_Detours` - changes the `func_A` function prologue. Guarantees 100% result, but can be incompatible with some modifications.\
`Hook_CallPatch` - changes all engine instructions which used an address of `func_A` function. No guarantees 100% result, because not all instructions has an explicit address in the engine bytecode. But this method are compatible with all modifications.\
`Hook_Auto` - tries the `Hook_CallPatch` at first. If unsuccessful, uses the `Hook_Detours`.



### Note
The best way when you trying to use the `CallPatch` method, because this is the most friendly way to create library which should be compatible with modifications, patches, wrappers and other plugins. Use the `Detours` method only if the first way does not work. For automation the choosing process the `Hook_Auto` can help you. Use this flag as **default** if you don't need a specific method of hook.