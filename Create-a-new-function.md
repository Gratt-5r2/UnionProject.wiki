[← Hooks](https://github.com/Gratt-5r2/UnionProject/wiki/Hooks)

A new reverse-compatible function is a function which return value, calling convention **⁽¹⁾** and arguments are equivalent to original function.
Below are all possible function creation situations:

⠀
# Situations #1 Identical signatures
These functions are identical to the original ones. In such functions, only the name can change.

1. Simple function. You can specify any name **⁽³⁾**. But the rest should be identical.
```cpp
name:   0x00507BB0 class zMAT3 __cdecl Alg_Identity2D(void)
cpp:    zMAT3 Alg_Identity2D_Union() { }
```
2. Method. Same as first, but for method.
```cpp
name:   0x00671660 public: void __thiscall oCItem::InitByScript(int,int)
cpp:    void oCItem::InitByScript_Union(int,int) { }
```
3. Virtual method. Crate NON-virtual method **⁽²⁾** ).
```cpp
name:   0x006D4660 public: virtual void __thiscall oCVob::Archive(class zCArchiver &)
cpp:    void oCVob::Archive_Union(class zCArchiver &) { }
```
4. Function or method with custom calling convention:
```cpp
name:   0x006734F0 public: virtual int __fastcall oCItem::Render(struct zTRenderContext &)
cpp:    int __fastcall oCItem::Render_Union(struct zTRenderContext &) { }
```

⠀
# Situations #2 Compatible signatures
You can skip some rules for convenience. For example, you can create a simple function the signature of which can technically be compatible with the method.

1. if the calling convention of the method is `__thiscall` - add front 2 first arguments `class* _this`, `void*` and set `__fastcall` calling convention to the function.
```cpp
name:   0x00671660 public: void __thiscall oCItem::InitByScript(int,int)
cpp:    void oCItem_InitByScript_Union(oCItem* _this,void*,int,int) { }
```
2. if method has other calling convention - add front 1 arguments `class* _this` and create same calling convention as method for function.
```cpp
name:   0x006734F0 public: virtual int __fastcall oCItem::Render(struct zTRenderContext &)
cpp:    int __fastcall oCItem_Render_Union(oCItem* _this,struct zTRenderContext &) { }
```

⠀
# NOTES:  
**[1]** you can not specify calling convention 1. for function with `__cdecl` 2. for method with `__thiscall`, because this is a default calling convention for this procedure types.  
**[2]** Never create a virtual method, because this can broke a virtual table of class!  
**[3]** Never use overloads of the virtual methods (even if your function is not virtual). Use an unique name, because it can broke a virtual table too!
  
⠀  
[← Previous page](https://github.com/Gratt-5r2/UnionProject/wiki/Know-the-name-and-signature) | [Next page →](https://github.com/Gratt-5r2/UnionProject/wiki/CreateHook-and-CreateHookByName-functions)
