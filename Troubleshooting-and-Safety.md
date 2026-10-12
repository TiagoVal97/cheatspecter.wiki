## Use at your own risk

CheatSpecter changes the memory of a running game. That can crash the game, corrupt a save, or have other effects nobody intended. It has only been tested on a Jailbroken 13.60 PS5, with ps5debug-NG 1.3.2. Everything new in 0.4.3 has not been tested on the console yet and is beta. What you do with it, and any consequences, are your responsibility. The software comes with no warranty; see the [license](https://github.com/TiagoVal97/cheatspecter/blob/main/LICENSE).

Sensible habits:

- Back up your saves before experimenting, and save in the game before switching on something new.
- Switch code cheats and hooks on at a quiet moment, not in the middle of the action.
- If the game misbehaves, press **Restore everything** first.

## Crash protection

> **Beta.** New in 0.4.3; not yet tried on a real PS5.

When a game closes less than a minute after a cheat was switched on, that cheat may be why. CheatSpecter marks it ("May have crashed the game", on its row), and it is not switched on by itself again, by **Keep on** or the start set, until you switch it on by hand. That keeps a bad cheat from crashing the game again at every start. See [[Making and Managing Cheats]].

If the marked cheat really was the cause, leave it off, or remake it. Closing a game yourself within a minute of switching a cheat on marks it too; switching it on by hand clears the mark.

## Common problems

**The page does not open.**
Check that the device is on the same network as the PS5, that the payload's notification appeared, and that you typed `http://` and the port: `http://<PS5 IP>:8744`. The payload must be loaded again after every reboot, and the console's address can change between reboots.

**"ps5debug is not running" or no game is found.**
Start ps5debug-NG before the CheatSpecter payload and wait for its "loaded" notification. Then start a game.

**No cheats are listed for my game.**
Nobody has published a table for that title, or the device you are browsing from has no internet access (tables are downloaded by the browser). A table you used before for your exact game version is saved on the PS5 and opens without internet. Make your own: [[Your First Cheat]].

**The cheat file bar says my changes did not reach the PS5, or that the PS5 is not keeping cheat files.**
Press **Try again**. If that does not help, the CheatSpecter payload is not running, or is older than the page: load the current one again. Until then your cheats are kept in this browser; press **Save** to download a copy.

**I deleted my cheat file by mistake.**
**Delete from PS5** cannot be undone. If you saved a copy with **Save**, drop that file onto the import area on the Cheats tab. Community tables for your exact version are saved into a new file again the next time the game is opened.

**A cheat in my start set or marked Keep on was not switched on.**
Look at its row. "Does not fit" means it does not match this version of the game. "Held back" and "May have crashed the game" mean crash protection stopped it; switch it on by hand to try again.

**The controller shortcut does nothing, or the home screen acts up.**
Check **Settings → Controller shortcut**: the line under it says whether it is ready, waiting for a controller or paused. If the home screen misbehaves after switching it on, switch it off there. See [[Controller Shortcut]].

**A cheat says it does not match this version of the game.**
The table was made for another version. The app is protecting you from writing into the wrong place. Look for a table for your version, or re-make the cheat.

**A search for the right number finds nothing.**
The game stores it differently. Try Type **Auto**, then **About (shown rounded)**, then **Unknown**. See [[Finding Values]].

**Searches are slow.**
Big games have gigabytes of memory. Use **Where to search** to leave out the largest blocks.

**My cheat worked, then stopped after restarting the game.**
It pointed at a raw address. Use "find what writes to this" and disable the code, or the pointer finder. See [[Making and Managing Cheats]].

**My cheats stopped working after a game update.**
On the **Your cheats** card, open **…** and choose **Re-find my cheats after a game update…**.

**A dialog is taller than my screen.**
Scroll the page behind it: since 0.4.3 the whole backdrop scrolls, and the dialog's buttons stay in view.

**Reloading the page lands on the wrong screen, or a link says a game is not running.**
The address after `#` names a screen and a game. A link to a game that is not running says so, and offers **Show** for the game that is running and **Open your games**.

**"Something else is using the debugger."**
Only one debugging session exists at a time. Stop the trace, the Debug tab's session, or the guide, whichever the message names. Another tool on your network using ps5debug's debugger has the same effect.

**The Learn page says the lessons could not be loaded.**
The device needs internet access to reach GitHub.

**Running from a computer: "what writes to this" finds nothing.**
The console connects back to the computer on port 755. Allow it through the firewall.

## Things that can crash a game

These come from how debugging a live process works.

- **Tracing** ("what writes to this") attaches a debugger. If the page is closed mid-trace, the watchpoint may be left armed and the game can die at the next hit. Press **Stop** first.
- **Breakpoints and stepping** freeze the game. Some games do not survive being frozen for long.
- **Injected code** is written while the game keeps running. A hook replaces at least five bytes; if that spans several instructions and the game jumps into the middle of them, it crashes.
- **Function calls** borrow a game thread. The function must return within about two seconds.
- **Scripts and imported cheats that run code** are held for review before first use. Read them.

## Your network

ps5debug-NG listens on the console with no password, so anyone on the same network can reach it, with or without CheatSpecter. Use a network you trust.

## Shutting CheatSpecter down

To stop the payload without restarting the PS5, open the page from the PS5's address and choose **Settings → Shut down CheatSpecter on the PS5** (beta, new in 0.4.3). Cheats marked **Keep on** stop being kept on and held values stop being held; changes already made stay until the game restarts. The game and ps5debug keep running. Restarting the PS5 also stops it. See [[Settings and Diagnostics]].

## Reporting a bug

Open an [issue](https://github.com/TiagoVal97/cheatspecter/issues) with the CheatSpecter version, firmware, ps5debug-NG version, the game's title ID and version, and what you did.

Attach the diagnostics log: **Settings → Open diagnostics**, then **Copy log** (paste it into the issue) or **Save log** (attach the file). It already lists the version, the browser, the console and the game. For a problem that is hard to catch, set **How much to keep** to **Everything** first and make it happen again. The log is gone when the page is reloaded, so copy it before you reload. See [[Settings and Diagnostics]]. Security problems go through the private form described in [SECURITY.md](https://github.com/TiagoVal97/cheatspecter/blob/main/SECURITY.md).
