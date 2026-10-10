## Requirements

- [Node.js](https://nodejs.org) 22.18 or newer for development and tests (20.19 is enough to run the app).
- For the PS5 payload only: the [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) and its toolchain.
- Optional, for the code-cheat tests: the Keystone assembler for Python (`pip install keystone-engine`). Without it those tests are skipped.

## Everyday commands

```sh
npm install
npm run dev          # the app with hot reload, the bridge, and the simulated console
npm run demo         # the built app against the simulated console
npm start            # the built app, for a real console
npm test             # every test suite
npm run typecheck
```

No PS5 is needed for development. The simulated console in `mock/` speaks the debugger's protocol and runs a small game ("Specter Run") whose values change over time, including running injected code.

## The payload

```sh
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
npm run payload                      # builds the app, embeds it, and compiles the ELF
npm run payload:send -- <PS5 IP>     # sends it to an ELF loader on port 9021
```

This writes `payload/cheatspecter-v<version>.elf` (the name payload managers read the version from) and `payload/cheatspecter.elf` (the same file under a fixed name).

`npm run payload:host` compiles the same C source as a program for your computer. The tests use it to exercise the payload against the simulated console.

## The MCP bundle

```sh
npm run mcp
```

Builds `mcp/build/server/index.mjs` and packs `mcp/cheatspecter-<version>.mcpb` for the Claude desktop app. See [[MCP Server]].

## Tests

Tests are in `test/`, use Node's built-in test runner, and import the TypeScript directly. Each suite starts its own simulated console. Run one suite with:

```sh
node --test test/workbench.test.mjs
```

## Checking on a real console

`live/` holds read-only check scripts for the engine helpers; each file's header explains how to run it against a game.

## Contributing

See [CONTRIBUTING.md](https://github.com/TiagoVal97/cheatspecter/blob/main/CONTRIBUTING.md).
