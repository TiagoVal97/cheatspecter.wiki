## What is on the Cheats tab

From the top:

- **Restore everything**: puts back every change in one go (see the end of this page).
- **The cheat file bar**: the game's `.cspecter` file on your PS5, with **Save** and a **…** menu. *(Beta, new in 0.4.3.)*
- **Your cheats**: the ones you make, and game patches you added. Most of this page is about these.
- **Cheat table**: community cheats for the running game, from online collections, from cheat files already on your PS5, or a table file you imported. See [[Community Cheat Tables]].
- **Game patches**: frame-rate, resolution and similar patches for your exact game version. See [[Game Patches]].

## Kinds of cheat

**New** on the Your cheats card offers:

| Kind | What it does |
| --- | --- |
| Patch | Replaces bytes of the game's code or data while switched on, and puts the originals back when switched off. One switch can change several places. |
| Value | Sets a value once, or holds it there (freeze). Can offer a list of named choices ("Easy", "Hard"). |
| Code cheat (if this, then that) | Replaces one line of the game with new code that can make decisions. See [[Code Cheats and Scripts]]. |
| Shared code | Functions and variables that several code cheats use. |
| Function call | Calls one of the game's own functions. |
| Script | A small JavaScript program. See [[Code Cheats and Scripts]]. |

Most cheats are not made from this menu but from where you found something: **Disable it** on an instruction in the Code tab makes a Patch; a row in Find can become a Value.

When a cheat is switched on or off, or run, the TV shows a short notification such as "Infinite ammo: ON", so you can see it worked without looking at your phone. Cheats switched together, such as a group, share one notification.

## Where a cheat points

A cheat has to find its place again every time the game starts.

| Location | Survives a restart | Survives a game update | Notes |
| --- | --- | --- | --- |
| Byte pattern | Yes | Usually | A signature of the code around the place. The default for patches. |
| Offset in the game's code | Yes | No | A fixed position in the game's executable, or in a named module it loads. |
| Pointer path | Yes | Sometimes | A chain of pointers from the executable to a value on the heap. |
| Raw address | No | No | Good until the game closes. |

**Make it survive restarts** (the pointer finder) searches for pointer paths to a value. Paths can be saved and checked again after you restart the game; the ones that still lead to the value are the real ones.

## Before a cheat is switched on

For a patch, the bytes in the game are compared with the "off" bytes saved in the cheat. If they differ, the cheat is for a different version of the game and is refused, with **Apply anyway** for when you know better.

## The game's cheat file

> **Beta.** How the cheat file is saved, opened, downloaded and deleted changed in 0.4.3. The new behavior passes the automated tests against the simulated console but has not yet been tried on a real PS5.

Each version of each game has one cheat file on the PS5: `/data/cheatspecter/cheats/<title id>-<version>.cspecter`. It holds your own cheats, community tables and game patches saved for that version, and the start set. When the game runs, this file opens first, before anything is looked up online, so your switches are ready even when the internet is slow.

**Saved by itself.** Every change to your cheats is saved on the PS5 as you make it. There is no button to press. The bar above **Your cheats** says how that is going:

| The bar says | Meaning |
| --- | --- |
| On your PS5, saved as you make changes | All is well. It also says how many cheats the file holds. |
| Saving to your PS5… | A change is on its way. |
| Not on your PS5 yet | Nothing to keep so far. The file is made as soon as there is: one of your own cheats, or a community table for exactly this version. |
| Your last changes did not reach your PS5 | Press **Try again**. |
| Your PS5 is not keeping cheat files right now | That needs the current CheatSpecter payload running on the PS5. Until then your cheats are kept in this browser; use **Save** to keep a copy. |

When you start a newer version of a game that only has a file for an older version, that older file is opened and the bar says so. Check that the cheats still work: your next change saves them as this version's own file.

**Save** downloads the game's `.cspecter` file to the phone or computer you are using: your own cheats, the tables and game patches saved for the game, and the start set. Drop that file onto the import area to load it again, or share it. Cheats at a raw address are left out, because they mean nothing after a restart; the message says how many.

**… → Delete from PS5…** deletes the file for this version from your PS5. It asks first, names the file, and lists what goes with it (your own cheats in it, the cheats saved from tables, the game patches, the start set). **Cancel** has the focus. Your own cheats and game patches that this page has switched on are switched off first. Files for other versions of the game are not touched. Use **Save** first if you want to keep your own cheats: once deleted they are gone.

**Export**, in the **…** menu of the **Your cheats** card: **Export for GoldHEN / etaHEN (simple patches)**, or **Same, as an .shn file** / **Same, as an .mc4 file**, writes your simple patches as a community table. Only patches at a fixed place in the game's main program with known original bytes fit those formats; the message says how many were left out.

The file format is described in [[The cspecter Format]].

## Organizing

- **Deleting** one cheat: **Delete** in its **…** menu asks first, and says what goes with it (it is switched off, the PS5 stops keeping it on, it leaves the start set). *(Beta, new in 0.4.3.)*
- **Groups**: from a cheat's **…** menu choose **Put in a group…**. A group folds away and has one switch for all its cheats.
- **Hotkeys**: set one in the cheat's editor, such as `Ctrl+Shift+1`. They work while the page is open and in front, on the device showing it. They do not work from the controller.
- **Choices**: a Value cheat can show a named list to pick from instead of one number.

## Switching cheats on when the game starts: the start set

> **Beta.** The start set is new in 0.4.3 and has not yet been tried on a real PS5.

The start set is the list of cheats to switch on each time the game starts. You can still switch them off as usual while you play.

1. Switch on the cheats you want, from **Your cheats**, the cheat table and **Game patches**.
2. In the cheat file bar, open **…** and choose **Save what's on as this game's start set**.

The bar then lists the start set. **… → Clear start set** empties it; what is on stays on.

What happens at the next start:

- **The PS5 itself** switches on what it can with no page open: patches, and held values, which it sets once (it does not hold them).
- **The page** switches on the rest (code cheats, scripts, and community cheats only the page can place) when you open it on the game, once per launch of the game, and holds held values while it is open.
- A short report lists what your PS5 switched on, what was switched on now, what was already on, and what was left off and why.

Only cheats saved in this version's file can be in the start set.

## Keeping a cheat on without the browser

**Keep on, even with this page closed** is in a cheat's **…** menu and in its editor. With it on, the PS5 applies the cheat by itself every time that game starts and holds it on, with no page open.

- Works for patches and held values that are located by pattern, module offset or pointer path.
- Does not work for raw addresses, code cheats, function calls or scripts; the editor says why.
- The console checks the game's bytes before every patch, exactly as the page does, and leaves a cheat alone if it does not fit this version.
- Each kept cheat shows its state: on, waiting, does not fit, problem, or held back, with the reason.

**Start set or Keep on?** The start set switches a cheat on at the start, and then it is yours to switch off. **Keep on** holds one cheat on the whole time; switch the setting off to stop it. A cheat that is in both is simply kept on.

Keep on was new in 0.4.0 and has been tested on a computer build of the payload against the simulated console, not yet on a real PS5.

## Crash protection

> **Beta.** Crash protection is new in 0.4.3 and has not yet been tried on a real PS5.

A cheat switched on less than a minute before the game closed may be why it closed. CheatSpecter marks such a cheat, whether the page or the PS5 switched it on. Its row then says "May have crashed the game", with the time.

- A marked cheat is not switched on by itself again: not by **Keep on**, not by the start set (by the PS5 or by the page). A kept cheat is listed as **held back**, the start set report lists it as left off, and the TV notification for that launch says so.
- Switch it on by hand, from its row, to clear the mark and use it as before.
- The PS5 does the marking, even with no page open. Where it cannot (an older payload, or the demo console), the page marks by itself while it is watching the game.
- Closing the game yourself within a minute of switching a cheat on marks it too. Switch it on by hand to clear it.

## After a game update

A patch is saved with a pattern of the code around it and a copy of that code. **… → Re-find my cheats after a game update…** on the **Your cheats** card searches the updated game for each one and shows what it found before changing anything. When your cheats were made on another version, a **Re-find my cheats** button also appears by itself.

## When something goes wrong

- **Restore everything**, at the top of the Cheats tab, undoes every cheat and every value you typed in by hand. It is always there, and can be pressed whenever anything is on or was changed.
- If the game closes or crashes, the app says so and lists what was on at the time.

See also [[Troubleshooting and Safety]].
