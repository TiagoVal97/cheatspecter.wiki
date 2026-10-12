CheatSpecter is a real-time modding tool for jailbroken PS5 consoles that runs in a web browser. A small payload on the console serves the app; you open it from a phone or computer on the same network.

> **Use at your own risk.** CheatSpecter changes the memory of a running game, which can crash it or damage a save. It has only been tested on a Jailbroken 13.60 PS5. What you do with it is your responsibility. See [[Troubleshooting and Safety]].

![The Cheats tab](https://raw.githubusercontent.com/TiagoVal97/cheatspecter/main/docs/screenshots/cheats.png)

## Start here

1. [[Prerequisites]]: what you need before anything works.
2. [[Installation]]: put it on the PS5, or run it from a computer.
3. [[Your First Cheat]]: from "I have 30 bullets" to an infinite-ammo switch.

New to all of this? Open the **Learn** page in the app. It has twelve short lessons with a practice game that runs in the page, so you can try every step without a console. See [[Learn]].

## Guides

| Guide | What it covers |
| --- | --- |
| [[Finding Values]] | Number, unknown-value, text and grouped searches; where to search; before/after compare |
| [[Making and Managing Cheats]] | Kinds of cheat, the game's cheat file, the start set, groups, hotkeys, keeping cheats on, crash protection, surviving restarts and updates |
| [[Game Patches]] | Frame-rate, resolution and other community patches for your exact game version (beta) |
| [[Code Cheats and Scripts]] | Cheats with decisions, the rule builder, assembly with labels and variables, JavaScript scripts |
| [[Debugging]] | Pause, breakpoints, stepping, registers, "what does this code touch", comparing objects |
| [[Engine Helpers]] | Class, field and object names for Unreal, Unity, Godot, GameMaker and C++ games; hidden settings |
| [[Community Cheat Tables]] | Where tables come from, saving them on the PS5, cheat files already on the console, importing and exporting |
| [[Controller Shortcut]] | Open CheatSpecter on the PS5 by holding buttons on the controller (beta) |
| [[Settings and Diagnostics]] | The log for bug reports, and shutting CheatSpecter down on the PS5 (beta) |
| [[Learn]] | The built-in lessons, and how to write one |

## Using it from Claude

| Page | What it covers |
| --- | --- |
| [[MCP Server]] | What it is, installing it, running it by hand |
| [[MCP Tool Reference]] | All 25 tools |

## Reference

| Page | What it covers |
| --- | --- |
| [[The cspecter Format]] | The cheat file format, field by field |
| [[Architecture]] | How the pieces fit together, ports, and what the payload does |
| [[Building from Source]] | Development setup, tests, building the payload and the MCP bundle |
| [[Troubleshooting and Safety]] | Common problems, crash protection, sending a log, things that can crash a game, network safety |

## How much of this has run on a real PS5?

CheatSpecter is young. Version 0.3.0 has been used on a real console (firmware 13.60, ps5debug-NG 1.3.2). Everything added in 0.4.0 passes its tests against a simulated console but has not yet been run on hardware, which is why 0.4.0 is a pre-release.

**Everything new in 0.4.3 has not been tested on the console yet and is beta**: the cheat file opening from the PS5 first, community tables saved into it, the new Save and Delete from PS5, the start set, cheat files already on the console, game patches, crash protection, the controller shortcut, Settings and Diagnostics, links that survive a reload, and the script and MCP additions. Each page says where that matters. The [changelog](https://github.com/TiagoVal97/cheatspecter/blob/main/CHANGELOG.md) has the detail.
