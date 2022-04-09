[← Hooks](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)

See syntax [here](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-Functions).

These functions allow to redirect a call from function `A` to function `B`. And also return the call to function `A` if necessary. 
If you made a mistake in the hook using `CreateHookByName`, the system will show the problem on game start.

Example:
```cpp
auto Hook_oCItem_Archive = CreateHook( 0x00713D70, &oCItem::Archive_Hooked );
```
```cpp
auto Hook_oCItem_Archive = CreateHookByName( &oCItem::Archive, &oCItem::Archive_Hooked );
```

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Create-a-new-function) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-example-%231)