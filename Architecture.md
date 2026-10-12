## The pieces

```
 Browser (any device)                         PS5
┌──────────────────────┐   WebSocket   ┌─────────────────────────────┐
│ web app              │◄─────────────►│ CheatSpecter payload  :8744 │
│  protocol client     │     HTTP      │  serves the app             │
│  scanner, cheats     │               │  relays to the debugger     │
└──────────┬───────────┘               │  library, files, keep-on    │
           │ HTTPS                     │            │ TCP            │
           ▼                           │  ps5debug-NG          :744  │
   cheat tables and lessons            └─────────────────────────────┘
   (GitHub)
```

- **ps5debug-NG** does the low-level work on the console: reading and writing a game's memory, searching it, watchpoints and breakpoints. CheatSpecter does not replace it.
- **The web app** contains almost all of CheatSpecter: the debugger's protocol, the scanner, cheat formats, the disassembler (iced-x86, in a worker), and the interface. It runs entirely in your browser.
- **Something has to relay**, because browsers cannot open raw TCP connections to the debugger. There are two relays, and the app is identical with either:
  - **the payload** (`payload/`), a small ELF on the console that serves the app and relays locally;
  - **the bridge** (`bridge/server.mjs`), the same job done by a Node.js program on a computer.
- **Cheat tables and lessons** are fetched by the browser from GitHub. The console never needs internet access.

## What the payload does beyond relaying

The debugger cannot do these, so the payload does:

| Feature | How |
| --- | --- |
| Game library, names and icons | Reads the system's own metadata for installed titles |
| Starting a game | Asks the system to launch it |
| Your cheats on the console | `/data/cheatspecter/cheats/<title id>-<version>.cspecter` |
| Small settings (such as lesson progress, crash marks, the controller shortcut) | `/data/cheatspecter/prefs/<name>.json` |
| "What writes to this" and breakpoints | Forwards the debugger's stop reports to the browser |
| Cheats that stay on | A small engine that reads the same `.cspecter` file, applies the cheats marked "keep" and the start set, and re-applies them when the game restarts |
| Crash protection | The same engine notices every game ending, page open or not, and marks cheats switched on less than a minute before; it holds those back (beta) |
| Cheat files other tools keep | Lists and reads, never changes, the files in `/data/etaHEN/cheats`, `/data/elf-arsenal/cheats` and `/data/GoldHEN/cheats` (beta) |
| The controller shortcut | A thread that, only when switched on, reads the controller and opens the PS5's browser on the page (beta) |

The keep-on engine uses its own connection to the debugger, never needs the debugger attached, checks the game's bytes before every patch, and steps back while a browser is running a long search. [`payload/README.md`](https://github.com/TiagoVal97/cheatspecter/blob/main/payload/README.md) has the exact rules and every HTTP endpoint.

## HTTP endpoints of the payload

| Request | What it does |
| --- | --- |
| `GET /`, `/assets/*` | The web app |
| `WS /ws` | Relay to the debugger on port 744 |
| `WS /events` | The debugger's stop reports |
| `GET /api/info` | Version, and that the page is served by the console |
| `GET /api/library`, `GET /api/appmeta/<title id>/<file>` | Installed games, their names and icons |
| `POST /api/launch/<title id>` | Starts a game |
| `GET /api/tables/<title id>` | Which versions of a game have a cheat file |
| `GET`, `PUT /api/tables/<title id>/<version>` | Reads or saves a game's cheat file |
| `DELETE /api/tables/<title id>/<version>` | Deletes that one cheat file (beta, 0.4.3). Only an ordinary `.cspecter` file in the cheats folder, and only when asked from the page's own origin. |
| `GET /api/console-cheats/<title id>` | Lists the cheat files etaHEN, elf-arsenal or GoldHEN keep for that game (beta, 0.4.3) |
| `GET /api/console-cheats/<title id>/<path>` | One of those files, unchanged; read-only (beta, 0.4.3) |
| `GET`, `PUT /api/prefs/<name>` | Small settings files |
| `GET /api/engine`, `POST /api/engine/reload` | The keep-on engine's state; read the cheat file again now |
| `GET /api/pad` | Whether the controller shortcut is on and what it is doing (beta, 0.4.3) |
| `POST /api/shutdown` | Stops the payload. Accepted from the console itself (a newer copy making way) and, since 0.4.3, from the page's **Settings** screen: the request must carry the header `X-CheatSpecter: shutdown` and come from the page's own origin (beta). |

Through the computer's bridge, the cheat file, console cheat file, settings, library and engine requests are passed on to the console; `/api/pad` and `/api/shutdown` are not.

## Ports

| Port | Where | What |
| --- | --- | --- |
| 8744 | PS5 | The payload: web app, API, WebSockets |
| 744 | PS5 | ps5debug-NG |
| 755 | PS5 (payload) or computer (bridge) | Where the debugger delivers stop reports |
| 9021 | PS5 | ELF loader, for sending the payload |

## One debugging session

The console allows a single debugging session at a time. The parts of the app that need one ("what writes to this", "what does this touch", pause and step, the first-cheat guide) take turns through one gate, so the second to ask is told who has it.

## Safety checks built in

- A patch is only written when the game's current bytes match the cheat's "off" bytes.
- Everything that changes something on the payload (saving or deleting files, starting games, opening the relay, shutting down) is refused when the request comes from a page on another site.
- The bridge only relays to private network addresses on the debugger's port.
- Title IDs, versions and settings names are checked against strict patterns before they are used in a file path. Deleting only ever touches one `.cspecter` file in the cheats folder, and other tools' cheat files are only read.
- The controller is not touched while the shortcut is off. A marker file makes the shortcut stay paused after the console stopped while it was starting, so a crash cannot repeat at every start.
- Downloaded lessons are data only and are validated before use. Imported cheats that run code are held for review.

## Source layout

| Path | What it is |
| --- | --- |
| `src/lib/` | The library: protocol, scanner, cheat formats, debugger, engine helpers. No interface code. |
| `src/ui/` | The interface (React, Tailwind, shadcn/ui, Kibo UI) |
| `payload/` | The on-console ELF, in C |
| `bridge/` | The relay for running from a computer, and the demo mode |
| `mock/` | A simulated console with a small game, used by the demo and every test |
| `mcp/` | The MCP server |
| `learn/` | The lessons |
| `test/` | Test suites |

The screen the app shows is kept in the address after `#` (`#/game/<title id>/<tab>`, `#/library`, `#/learn/<lesson>/<step>`, `#/settings`, `#/settings/diagnostics`), because the payload serves one page at `/` and the part after `#` never reaches it. See `src/lib/route.ts`.

The [README](https://github.com/TiagoVal97/cheatspecter#readme) of the repository and the comments at the top of each file in `src/lib/` go further.
