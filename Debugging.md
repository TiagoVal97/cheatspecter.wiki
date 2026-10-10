The **Debug** tab pauses the game and shows what it was doing. It has three sections: **Pause and step**, **What code touches**, and **Inside an object**.

The Debug tab is new in 0.4.0. The underlying debugger commands (pause, breakpoints, registers, stepping) have been exercised on a real PS5, but the screens described here have so far only been tested against the simulated console. Debugging a live game can crash it: save first.

## Pause and step

- **Pause the game** freezes it at whatever it was doing. A yellow bar stays at the top of every tab while the game is paused, with **Resume**.
- A **breakpoint** is a marker on one instruction. When the game reaches it, everything freezes. Add one by address, or from the Code tab: open a line's menu and choose **Pause the game here**.
- While stopped you see:
  - the code around the stop, with the line that just ran and the next one marked;
  - the **registers**, which you can edit (the vector registers are shown as float and double);
  - the **call chain**: who called this code;
  - the raw stack, and the list of threads.
- **Step** runs one instruction.
- **Stop debugging** removes your breakpoints and lets the game go.

The game is resumed automatically if you disconnect, close the page, or the connection drops.

## What does this code touch?

Games use one piece of code for many things: the line that lowers health runs for you and for every enemy. This tool tells them apart.

1. Find the instruction, usually with **Find what writes to this** on a value.
2. Open its menu and choose **What does this touch?**
3. Play for a few seconds. Each distinct address the instruction read or wrote is listed with how often, its current value, and the object it belongs to.

From there: add an address to your cheats, view it in Memory, **Look inside this object**, or compare several objects.

## Inside an object

Shows a block of memory as a list of fields: offset, a best guess at the type (whole number, decimal, pointer and what it points at, text), and the value. You can change how a field is read and add it as a cheat. When the game's engine keeps names (see [[Engine Helpers]]), fields are shown by name.

**Compare** puts up to six objects side by side, labeled Mine and Theirs, and highlights the fields that tell them apart. **Only differences** hides the rest. This is how you find "the field that is 0 for the player and 1 for enemies" that a [code cheat](Code-Cheats-and-Scripts) needs.

## Only one at a time

The console allows one debugging session. Pause and step, "what writes to this", "what does this touch" and the first-cheat guide take turns: if one is running when you start another, you are told which and offered to stop it.

## Also in the Code and Memory tabs

- **Code**: disassembly, byte-pattern search, and per-line actions: disable it, run your own code here, follow a call, copy a signature, pause here, what does this touch.
- **Memory**: live hex, the selected bytes read as every number type, follow pointers, write values or raw bytes, and **Look inside as an object**.

Both show the game's original bytes where a breakpoint is set.
