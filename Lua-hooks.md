# Lua hooks

Torito answers Windows API calls through hooks. The **Lua hooks** page lists them. Search by API or DLL, or filter by Lua, C++ or Modified.

A Lua hook shows its source. **Edit a copy** makes your own version.

A C++ hook has no Lua source. **Wrap in Lua** gives you a starting point that runs your code around it:

```lua
torito.wrap("kernel32!IsDebuggerPresent", function(proc)
    return proc:original()
end)
```

Return something else to change what the program sees:

```lua
torito.wrap("kernel32!IsDebuggerPresent", function(proc)
    return 1
end)
```

**Save override** keeps the change and **Revert** removes it. Changes take effect on the next load.

A hook changes every call to an API. To change a single call, use a [patch](Changing-a-program).

Lua hooks are code that runs on your machine. Only use ones you wrote or have read.
