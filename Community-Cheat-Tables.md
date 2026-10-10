## Where they come from

When a game is running, the app looks for cheat tables for its title ID in three community collections:

- [etaHEN PS5 Cheats](https://github.com/etaHEN/PS5_Cheats)
- [GoldHEN Cheat Repository](https://github.com/GoldHEN/GoldHEN_Cheat_Repository)
- [HEN Cheats Collection](https://github.com/TeeKay87/HEN-Cheats-Collection)

Your **browser** downloads them, straight from those repositories. The console never needs internet access, and nothing from the collections is stored in the CheatSpecter repository. Tables you have used before are cached in the browser and still work offline.

If no table exists for your game, the list is empty. Make your own: [[Your First Cheat]].

## Formats

| Format | Read | Written |
| --- | --- | --- |
| `.cspecter` (CheatSpecter's own) | Yes | Yes |
| JSON (GoldHEN / etaHEN) | Yes | Yes, simple patches |
| SHN (trainer XML) | Yes | Yes, simple patches |
| MC4 (encrypted trainer) | Yes | Yes, simple patches |

When a collection has the same table in several formats, the JSON one is used.

## Versions

A table is made for one version of a game. The picker shows each table's version and marks the one that matches yours.

Whatever the label says, every cheat is checked before it is switched on: the bytes in the game are compared with what the table expects. A cheat that does not match is left off, with **Apply anyway** if you are sure.

## "Master code" cheats

Some community cheats change memory outside the game's main program and name a memory "section" instead of an offset. CheatSpecter places these by finding the cheat's own original bytes in the running game, and leaves the cheat alone, with the reason shown, when that does not give a single answer. This is new in 0.4.0 and has not been tried on a real console yet.

## Importing a file

Drop a `.cspecter`, `.json`, `.shn` or `.mc4` file on the import area at the bottom of the Cheats tab, or click it to choose one.

Anything in an imported `.cspecter` file that runs code (code cheats, function calls, scripts) is held for review before first use.

## Exporting yours

See "Saving" in [[Making and Managing Cheats]]. Exports are named the way the collections name them: `<TITLEID>_<version>.json`, `.shn` or `.mc4`.
