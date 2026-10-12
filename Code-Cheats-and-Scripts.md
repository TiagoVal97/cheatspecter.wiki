A plain patch can only switch something off for everyone. Code cheats and scripts add decisions.

Both run code in or against your game, so entries that come from an imported file are held for review before first use. Read them, and only use files from people you trust.

Code cheats and the script additions described here are new in 0.4.0. They are tested against a simulated console that really runs the injected code, but have not yet been run on a real PS5.

## Code cheats

A code cheat replaces one line of the game with a jump to new code, which decides what to do and then returns.

Start one from the Code tab (**Run my own code here…** on a line) or from **New → Code cheat (if this, then that)**.

### The rule builder

No assembly needed. You fill in a sentence:

> When the game runs this line, **if** [the value being written / a register / a value next to it] **is / is not / is above / is below** [number], **then** [do the original / skip it / store a number instead / set a register], **otherwise** [...].

The choices offered come from the line itself, so "the value being written" and "the object it belongs to" appear in words. **Show the code** reveals the assembly it generates, which you can edit.

Example: the line `mov [rbx+0x730], r14d` writes health for every character, and `[rbx+0x18]` holds a team number that is 0 for the player. The rule "if the value at rbx+0x18 is 0, skip it, otherwise do the original" makes only the player invulnerable. [[Debugging]] explains how to find a field like that team number.

### Writing assembly

Intel syntax. The console assembles it (Keystone, inside ps5debug-NG).

```asm
; one hit kill, but not on the player
    cmp dword ptr [rbx+0x18], 0     ; team 0 is the player
    je  keep
    mov r14d, 0                      ; enemies: health becomes 0
keep:
    original                         ; the game's own line
```

| In the code | Means |
| --- | --- |
| `; text` | A comment |
| `name:` | A label; jump to it forward or backward |
| `original` on a line of its own | The game's line this cheat took over |
| `return` | Where the game carries on. A jump there is added after your last line, so you only write `jmp return` to leave early. |
| `source` | The address of the game's line |
| `[name]` | A variable or label, read or written |
| `db`, `dw`, `dd`, `dq` | Place data |

### Variables

Named values kept next to the code, with a type (whole numbers from 1 to 8 bytes, float, double, or raw bytes) and a starting value.

```asm
    movss xmm0, dword ptr [speed]
```

While the cheat is on, each variable shows as a box on the cheat's row and can be changed live. A variable can also offer named choices.

### Using things from other cheats

- Give any cheat a **Name in code**. Code can then use another code cheat's labels and variables, or the address of a patch, value or function call entry, by name.
- **Shared code** entries hold functions and variables for several cheats: write `call healPlayer` in each.
- Switching a cheat on switches on what it uses first. Switching something off switches off what depends on it first, and the row says so. Circular references are refused with a message.
- One cheat can hook several lines under one switch; they share variables and labels.

### What is checked before anything is written

Everything is assembled first, sizes and jump distances are checked, and the game's original bytes are compared with what the cheat expects. If any part fails, nothing is written. The editor shows whether the place was found once, several times or not at all, and the game's original line that will be replaced.

### Switched on somewhere else

A code cheat can be switched on from another browser, or by an assistant through the [[MCP Server]]. When you then switch it on in the app, the app finds it already in the game and takes it over as it is, so you can switch it off from here. Its variables cannot be shown until you switch it off and on again from the app. *(Beta, new in 0.4.3; not yet tried on a real PS5.)*

This needs the game's original bytes, which cheats saved by the app and, since 0.4.3, by the MCP server's `add_cheat` carry. When the app cannot take a hook over, it says so: switch the cheat off where it was switched on, or restart the game.

### Limits

- A hook replaces at least five bytes. Switch one on at a quiet moment in the game.
- Code cheats cannot be kept on by the PS5 without the browser. They can be in the game's start set: the page switches them on when you open it on the game (see [[Making and Managing Cheats]]).
- A wrong code cheat can crash the game. Save your game first.

## Scripts

A script is JavaScript that runs in the page, in a sandbox, and talks to the game through a small API. It stops when you switch it off or close the page.

```js
// Keep health topped up.
const health = await cs.pointer("game+10100", 0x340);
while (true) {
  if ((await cs.read(health, "u32")) < 50) await cs.write(health, "u32", 100);
  await cs.sleep(250);
}
```

### API

| Call | Does |
| --- | --- |
| `await cs.read(address, type)` | Reads a value. Types: `u8 u16 u32 u64 i8 i16 i32 i64 float double` |
| `await cs.write(address, type, value)` | Writes a value |
| `await cs.readBytes(address, count)` | Reads raw bytes as hex text |
| `await cs.writeBytes(address, "90 90 90")` | Writes raw bytes |
| `await cs.readText(address, max)` | Reads text up to its closing zero byte. At most 256 bytes unless you pass `max` (up to 65536). *(Beta)* |
| `await cs.search(type, value, options)` | Searches the game's memory for a value and returns a list of addresses. *(Beta)* |
| `await cs.address("game+1A2B3C")` | Turns an offset in the game's executable into an address |
| `await cs.find("89 81 ?? ?? 00 00")` | Finds a byte pattern in the game's code; the address, or null |
| `await cs.pointer("game+10100", 0x340)` | Follows a pointer path to an address |
| `await cs.call(address, arg1, arg2)` | Calls a game function and returns its result |
| `await cs.enable("Name")`, `cs.disable("Name")` | Switches another cheat on or off |
| `await cs.variable("speed").get()`, `.set(2.5)` | Reads or changes a variable of a code cheat that is on |
| `await cs.assemble("mov eax, 1\nret")` | Assembles code to bytes |
| `await cs.notify("text")` | Shows a notification on the TV |
| `await cs.sleep(ms)` | Waits |
| `cs.log("anything")` | Prints under the script |

### Searching from a script

> **Beta.** `cs.search` and `cs.readText` are new in 0.4.3 and have not yet been tried on a real PS5.

`cs.search` does what a first search on the Find tab does, from a script: it looks through the game's writable memory for a value of one type and returns the addresses that hold it.

```js
// Every place that holds 100 as a 4-byte number.
const hits = await cs.search("u32", 100);
cs.log(`${hits.length} places hold 100`);

// Faster: only look between two addresses, and stop at 500 results.
const some = await cs.search("u32", 100, { from: 0x2000000000, to: 0x2100000000, limit: 500 });
```

- `type` is one of the value types above.
- `from` and `to` narrow the search to part of memory; `to` must be above `from`.
- `limit` is how many addresses at most come back: 10,000 unless you say otherwise, and at most 100,000.

A search of a big game can take a minute or more, like the first search on the Find tab. Narrow it with `from` and `to` when you can.

`cs.readText(address)` reads text such as a name: it returns what is at the address up to the first zero byte, read as UTF-8.

### Commands and hotkeys

A script can add its own buttons, with inputs, to its row:

```js
const gold = await cs.pointer("game+10100", 0x358);

cs.command("Give money", { amount: "number" }, async ({ amount }) => {
  await cs.write(gold, "float", amount);
});

cs.onHotkey("F7", () => cs.variable("speedMultiplier").set(2));
```

Hotkeys work while the page is open and in front.

## Scripts run by an assistant

An assistant using the [[MCP Server]] can run a saved script with `set_cheat`. The script runs on the computer where the MCP server runs, to the end, and the assistant gets the script's log back. A script that offers commands or hotkeys needs the web app, so it is stopped there, and any script is stopped after 10 minutes. *(Beta, new in 0.4.3; not yet tried on a real PS5.)*
