[← Hooks](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)

# Show `Hello, world!` box in the game startup.
The engine has a few functions when called in the game startup. But the first and easy function is a `oCarsten_StartUp`. This functions prepares some console and game settings. So, we know the name of the function, which means we can use the `CreateHookByName` macro.

⠀
## 1. Open the `Plugin.cpp` file.
You can find it in the project explorer.

![image](https://user-images.githubusercontent.com/55413597/162563706-b3f3b753-3395-439a-bba2-3c2bc17d01e7.png)

⠀
## 2. Open the `G2A_Names.hpp` (or `G1_`, `G1A_`, `G2_`)
![image](https://user-images.githubusercontent.com/55413597/162563731-37f9ab78-b7d4-49f0-ab2c-a13337bf10c8.png)


And find the `oCarsten_StartUp` name. In this line we can see the function signature.

![image](https://user-images.githubusercontent.com/55413597/162563522-d0ff0e3f-312e-4052-93db-f7912507b732.png)

⠀
## 3. Create a new `oCarsten_StartUp_Hooked` declaration
We can ignore `__cdecl` and `void` arguments, because it expected by default.
```cpp
void oCarsten_StartUp_Hooked();
```
⠀
## 4. Create a hook object
Use a `CreateHookByName` to create a hook by the famous engine name.
```cpp
auto Hook_oCarsten_StartUp = CreateHookByName( &oCarsten_StartUp, &oCarsten_StartUp_Hooked, Hook_Auto );
```

⠀
## 5. Create a `oCarsten_StartUp_Hooked` body
```cpp
void oCarsten_StartUp_Hooked() {
  Message::Box( "Hello, world!" );
  // TODO
}
```

⠀
# 6. Return to the original function
Use the `Hook_oCarsten_StartUp` object like as function.
```cpp
Hook_oCarsten_StartUp()
```

⠀
# 7. Full code of this hook
```cpp
void oCarsten_StartUp_Hooked();

auto Hook_oCarsten_StartUp = CreateHookByName( &oCarsten_StartUp, &oCarsten_StartUp_Hooked, Hook_Auto );

void oCarsten_StartUp_Hooked() {
  Message::Box( "Hello, world!" );
  Hook_oCarsten_StartUp();
}
```

⠀
# 8. Select the game platform
![image](https://user-images.githubusercontent.com/55413597/162564184-ddc1a5d5-ff00-4120-a0c5-41192e8caf3d.png)

⠀
# 9. Check the result
Compile and place `.dll` to the `Gothic\System\Autorun\` directory. Run the game and wait the start screen.

![image](https://user-images.githubusercontent.com/55413597/162564396-a33f766d-1f16-422c-a778-affb5da3a6af.png)

⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/CreateHook-and-CreateHookByName-functions) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/Hook-example-%232)
