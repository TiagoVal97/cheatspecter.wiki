A `.cspecter` file holds your cheats for one version of one game. It is JSON, saved minified to keep it small; a formatted copy loads just the same.

```json
{
  "format": "cheatspecter",
  "formatVersion": 1,
  "game": { "name": "Example Game", "titleId": "PPSA01234", "version": "01.002.000" },
  "cheats": [
    {
      "name": "Infinite ammo",
      "type": "patch",
      "at": { "kind": "module", "offset": "0x2040" },
      "on": "909090",
      "off": "FF4B28"
    }
  ]
}
```

On the PS5 the file is `/data/cheatspecter/cheats/<title id>-<version>.cspecter`, for example `PPSA01234-01.002.000.cspecter`. **Save** in the app downloads the same file, with everything in it.

## The whole file

Since 0.4.3 a file can also hold cheat tables saved from elsewhere and a start set. Both are optional. *(Beta: new in 0.4.3, not yet tried on a real PS5.)*

```json
{
  "format": "cheatspecter",
  "formatVersion": 1,
  "game": { "name": "Example Game", "titleId": "PPSA01234", "version": "01.002.000" },
  "startSet": [ { "name": "Infinite ammo" }, { "name": "60 FPS", "from": "etahen/PPSA01234_01.002.000.json" } ],
  "cheats": [ … ],
  "sources": [ { "id": "etahen/PPSA01234_01.002.000.json", "kind": "community", …, "cheats": [ … ] } ]
}
```

| Field | Meaning |
| --- | --- |
| `game` | The game's name, title ID and version. |
| `startSet` | The cheats switched on each time the game starts (see below). |
| `cheats` | The person's own cheats. |
| `sources` | Cheat tables saved into the file from somewhere else (see below). |

The app writes `startSet` before `cheats`, so a program reading the file once from the top knows it by the time it reaches them.

## Locations (`at`)

| Kind | Example | Notes |
| --- | --- | --- |
| `signature` | `{"kind":"signature","pattern":"45 8B 65 48 ?? 8D","offset":8}` | A byte pattern in the game's code plus a distance past it. `??` matches anything. Survives restarts and most updates. |
| `module` | `{"kind":"module","offset":"0x3E5AB37"}` | An offset into the game's executable. Add `"module":"libSomething.prx"` for an offset into that module. |
| `pointer` | `{"kind":"pointer","base":"0x2F4A10","offsets":["0x8","0x340"]}` | A pointer path starting in the executable (or, with `module`, in that module). |
| `address` | `{"kind":"address","address":"0x880012340"}` | A raw address, valid only until the game restarts. |

## Cheat types

| `type` | Fields | What it is |
| --- | --- | --- |
| `patch` | `at`, `on`, `off`, optional `more` | Bytes to write, and the originals. `more` is a list of further `{at, on, off}` places under the same switch. |
| `value` | `at`, `valueType`, `value`, optional `freeze`, `choices` | Sets a value, or holds it there. |
| `inject` | `at`, `code`, `placement`, and the code-cheat fields below | A code cheat. |
| `shared` | `symbol`, `code`, optional `variables` | Code that hooks nothing: functions and variables for code cheats to use. |
| `call` | `fn`, `args` | Calls a function in the game. |
| `script` | `code` | A JavaScript program. |

Value types are `u8`, `u16`, `u32`, `u64`, `i8`, `i16`, `i32`, `i64`, `float` and `double`.

## Optional fields on any cheat

| Field | Meaning |
| --- | --- |
| `note` | A line of description shown under the name. |
| `group` | Lists the cheat under a collapsible heading. |
| `hotkey` | For example `"Ctrl+Shift+1"`. Works while the page is open and in front. |
| `keep` | `true` asks the PS5 to apply the cheat whenever the game runs, with no page open. Only patches and held values that are not at a raw address, only among the person's own `cheats`, and only in a file saved to the PS5. |
| `symbol` | The cheat's name in code. A patch, value or call with a symbol can be used in code as an address. |
| `reviewed` | Set by the app on code-running cheats you made or approved. Imported ones without it are held for review. |
| `origin` | Only on cheats that did not come from the person: where they came from (see below). Set by the app. |
| `pageOnly` | `true` on a cheat only the app in the browser can place, such as a community "master code" cheat. The PS5 never applies it by itself, not even as part of the start set. Set by the app. |

On a `value`: `"choices": [{"label": "Easy", "value": "0"}]` shows a list to pick from.

On a `patch` (and each entry of `more`):

- `"fallback": {"kind": "module", ...}` is the fixed position used when the pattern in `at` no longer matches.
- `"around": {"bytes": "...", "mask": "...", "at": 24}` is the original code around the patch, used to find the place again after a game update. `at` is where the patched bytes start. In `mask`, `x` marks the start of an instruction, `?` a byte that depends on where the game was loaded, and `.` the rest.

## Code cheats (`inject`)

Besides `at` and `code`:

| Field | Meaning |
| --- | --- |
| `placement` | `"code"` for new cheats. The older `"before"`, `"after"` and `"replace"` still load and behave as they did. |
| `variables` | `[{"name":"speed","type":"float","value":"2.5"}]`. Read in code as `dword ptr [speed]`. Types are the value types above plus `bytes` (hex). A variable may have `choices`. |
| `more` | `[{"at":…,"code":"…","placement":"code"}]`: further lines hooked by the same switch. They share the variables and labels. |
| `off`, `fallback` | The game's bytes the jump replaces and the fixed position, to notice a game update. |
| `rule` | What the rule builder was told, so the editor reopens there. |

The code syntax is described in [[Code Cheats and Scripts]].

## Sources (`sources`)

When a community table matches the running game's title ID and exact version, the app converts it and saves it here, next to the person's own cheats, instead of mixing the two. Cheat files found on the console and the game patches for this version are saved the same way. An update replaces one source as a whole and never touches `cheats`.

| Field | Meaning |
| --- | --- |
| `id` | `<source>/<file>`, unique in the file. The start set names a source by it. |
| `kind` | `"community"`, `"console"` (a file another tool keeps on the PS5) or `"gamepatch"` (see [[Game Patches]]). |
| `source` | The collection's id: `etahen`, `goldhen`, `hencc`, `ps5` (a file on the console), and so on. |
| `sourceName` | Its name for people, such as `etaHEN PS5 Cheats`. |
| `file`, `format` | The file it was read from, as the collection names it, and that file's format (`json`, `shn`, `mc4`, ...). |
| `url` | Where it was downloaded from. **Check for updates** reads it again. |
| `sha` | Game patches: the file's hash on GitHub, so **Check for updates** can tell it is unchanged without reading it. |
| `version` | The game version the table says it is for. |
| `savedAt` | When it was saved into the file (ISO 8601). |
| `digest` | A fingerprint of `cheats`, to tell whether the online copy changed. |
| `name`, `process`, `credits` | Optional: the game's name, the program the offsets count from when it is not the game's own, and who made the cheats. |
| `cheats` | The converted cheats, in the same shape as the person's own. `keep` is never saved here; use the start set. |

A file holds at most 32 sources.

Each cheat inside a source carries `origin`: `{"source": "etahen", "file": "PPSA01234_01.002.000.json", "format": "json"}`, plus what the original file said that CheatSpecter keeps for later (whether it was a one-time "button", why it cannot be used, and details of each place). A game patch's `origin` also has `key` (the patch's name for matching it with its update), `version` (the game version it is for, or `mask` / `all` for any version) and `author`. On the person's own `cheats`, an `origin` is not kept when the file is read.

## The start set (`startSet`)

A list of `{"name": "..."}` for the person's own cheats, and `{"name": "...", "from": "<source id>"}` for a cheat from a source. The first cheat of that name in that list is meant.

Each time the game starts, the PS5 switches on what it can with no page open (patches; a held value is set once, not held). The app switches on the rest (code cheats, scripts, `pageOnly` cheats) when it opens on the game, once per launch. Unlike `keep`, the start set is not held: the person can switch any of it off. See [[Making and Managing Cheats]].

## Compatibility

`formatVersion` is 1, and stays 1 with the 0.4.3 additions. Fields added since are all optional: older files simply lack them, and a version of CheatSpecter that does not know a field keeps it as it is or skips it.

- Files written by 0.4.3 open in 0.4.2: it reads `cheats` as before and skips `sources` and `startSet`. When 0.4.2 saves the file again (after any change made there), it writes only `cheats`, so the saved tables and the start set are dropped; 0.4.3 saves a table for the exact version again the next time it is opened.
- Files written by older versions open in 0.4.3 unchanged.
- The PS5's keep-on engine in an older payload keeps reading `cheats` only.
