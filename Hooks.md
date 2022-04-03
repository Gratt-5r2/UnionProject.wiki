# What is
Hook is a call redirection.

For example two functions `A` and `B`. If we call `B` from `A`, we will get a `#1` in result.
```cpp
void B() {
  print("#1")
}

void A() {
  B();
}

# output: 1
```

Create a Hook from `B` to `C`. `A` function still call the `B` function, but will be called `C` function.
```cpp
void C() {
  print("#2")
}

void B() {
  print("#1")
}

Hook h = CreateHook( &B, &C );

void A() {
  B();
}

# output: 2
```

# Types
So, The code above shows the result of the hook. Union has two types of Hooks - Detours and Call patch.
- Detours is a Microfost library which change function prolog. In first bytes of function Detours adds a jump to another function. This method can be unsafe if Gothic reality, because some mods patch functions. In rare cases, detours can cause incompatibility.
- Call patch is a Union method which change addresses and offsets in the engine. This method is safe, but not functions have explicit address and redirection may not occur.
I recommend to try to use the Call patch version, and use Detours only if Patch doesn't works.

# Signatures
Source function and target must have compatible:
* return type, call convention and arguments
* target functions must not be virtual

_note_
_`__fastcall` can replace `__thiscall`, for example `void __thiscall Class::Method( int a1, float a2 )` identical with `void __fastcall Function( Class* _this, void* reserved, int a1, float a2 )`._

# Create Hook
I recommend to use the User API when you hook a class method.

`// TODO`