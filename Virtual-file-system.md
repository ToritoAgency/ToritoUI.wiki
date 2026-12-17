# Virtual file system

The program does not see your disk. It sees a virtual one.

By default it is temporary and starts empty on every load.

To use your own, press **Choose folder** on the load screen, or start the server with `--vfs DIR`. Guest `C:\` maps to `DIR/C/`, so the folder needs a `C` folder inside. Put the Windows system DLLs the program needs in their usual places under it.

```
DIR/
  C/
    Windows/
      System32/
      SysWOW64/
```

Anything the program writes into a folder stays there after the run.

The copy of your program is replaced on each load.
