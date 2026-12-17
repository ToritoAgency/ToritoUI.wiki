# Changing a program

## Patch a call

Right-click a `call`, or a `jmp` that leaves the program, and choose:

- **Override return value**: the value the call appears to return
- **Patch arguments**: the values passed to it

Values are hexadecimal. A patch applies every time that line runs, and stays when you load the same program again. Remove it from the same menu. There can be up to 64.

Patch the line that actually runs. Many programs also contain a small `jmp` stub named after an API that nothing uses. If a patch seems to do nothing, set a breakpoint on the line and check that the program stops there.

A return value can only be replaced before the program reads it. Once an instruction such as `test eax, eax` has run, changing the patch has no effect on that run.

## Example

A program that prints whether it is being debugged:

1. Load it and add an API breakpoint on `kernel32!IsDebuggerPresent`.
2. Run. The program stops inside the call, on a `jmp`.
3. Right-click that line and override the return value with `1`.
4. Resume. The program reports a debugger.

## Registers and flags

While paused, double-click a register, type the new value and press Enter. Escape cancels. Click a flag to flip it.

## Memory

While paused, double-click a byte in the memory view, type two hexadecimal digits and press Enter.

## Conditional jumps

While stopped on a conditional jump, right-click it and choose **Force jump** or **Do not jump**.

## Snapshots

Open the **Snapshots** tab while paused and press **Capture snapshot**. **Restore** puts the program back, and removes the output printed after that point from the console. Patches are not part of a snapshot: the ones you have now apply after restoring.

You can keep four. They live in memory, so they are lost when the server stops or you load another program.
