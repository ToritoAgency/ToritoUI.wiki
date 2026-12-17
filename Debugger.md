# Debugger

## Toolbar

Hover a button to see what it does.

| Action | Key |
| --- | --- |
| Run or resume | F5 |
| Pause | F6 |
| Step one instruction | F8 |
| Step to the next API call | F9 |
| Show the call that led here | |
| Load the same program again | |
| Stop | Shift+F5 |

## Status

The label beside the name shows the state of the program.

- **Loaded**, **Running**, **Paused**, **Finished**
- **Finishing**: the program is about to exit. Resume to let it end.
- **Crashing**: an exception was not handled. You are on the instruction that failed. Resume to let the program end.

The program is held at both points so you can still read its state or restore a snapshot.

## Execution window

The disassembly names the API behind a call or jump, for example `kernel32!Sleep`, and labels the instructions that set the arguments. When you are stopped on a call, its comment shows the current values:

```
mov  ecx, 0x3e8                  ; dwMilliseconds: 1000
call qword ptr [rip + 0x5c73]    ; kernel32!Sleep
```

Parameter names are known for common APIs only. Argument labels come from reading the instructions before the call, so treat them as a hint.

- **Go to address** accepts an address, `entry` or `+offset` into the program.
- Double-click a call or jump target to follow it.
- Right-click a line for breakpoints, [patches](Changing-a-program) and copying the address.

## Breakpoints

Set them from the dot in the left margin, or in the **Breaks** tab: an API (`module!function`), an address, TLS callbacks or any API call.

## Stack and memory

Click a stack value to show that address in the memory view. Right-click a return address on the stack to see the call that made it.

## Event console

The bar at the bottom has three views: **All**, **API only** and **Output**. Output is what the program printed, with stderr in red. Type in the box underneath to send input to the program.

## Right-hand tabs

| Tab | Contents |
| --- | --- |
| Breaks | Breakpoints |
| Patches | Active patches |
| Artifacts | Files the program wrote and memory dumps, up to 64 items and 16 MiB. Cleared on the next load |
| Handles | Open handles |
| Modules | Loaded modules. Click one to see its code |
| Snapshots | Saved states |

## Reloading the page

The program stays in the server, so you can reload the page and carry on in the same tab. The page forgets the file name, your arguments and your position in the views, and the restart button stays disabled until you load a program again. A new tab needs the full address with the part after `#`.
