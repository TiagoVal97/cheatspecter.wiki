> **Beta.** The controller shortcut is new in 0.4.3. It passes the automated tests on a computer build of the payload but has not yet been tried on a real PS5. Read the warning below before switching it on.

With the shortcut on, holding a few buttons together on the PS5's controller opens CheatSpecter in the PS5's own web browser, on the **Cheats** screen of the game you are playing. With no game running it opens CheatSpecter's start page. No phone or computer needed.

## Switching it on

1. Open **Settings** (the gear at the top of the page) and find **Controller shortcut**.
2. Turn on the switch.
3. Optionally pick other buttons under **Buttons to hold together** (2 to 4 of them) and a time under **How long to hold them**.

The default is **L2 + R3** (R3 is pressing the right stick in), held for 0.8 seconds. The setting is saved on the PS5 and takes effect within a few seconds.

Under the setting, a line says what the PS5 is doing:

| It says | Meaning |
| --- | --- |
| Ready | Hold the buttons to open CheatSpecter. It also counts how often it was used. |
| Starting the shortcut on the PS5 | The PS5 has not picked up the new setting yet. |
| Waiting for a controller | Turn a controller on and sign in. |
| Paused | The PS5 stopped while the shortcut was starting last time (see below). |

That line only appears when the page is opened from the PS5's own address; through a computer the setting can still be changed.

## How it behaves

- The game still gets every press. The shortcut only watches the controller; it does not take it over. Pick buttons you do not hold together while playing.
- After it fires, the buttons must be let go before it can fire again, and it stays quiet for 3 seconds.
- The first time it fires, the TV shows "Opening CheatSpecter (L2 + R3 held)" with a reminder of where to change or switch off the shortcut.
- It keeps working when the page is closed, when the signed-in user changes, and after rest mode. It stops when the payload stops.
- While it is off, the controller is not touched at all.

## Use at your own risk

CheatRunner, a similar tool, reports that watching the controller like this can make the PS5's home screen crash on some system software (4.xx). It has not been tried on a real PS5 with CheatSpecter yet. If the home screen acts up after you switch the shortcut on, switch it off in Settings.

So that a crash cannot repeat at every start (the payload may be loaded automatically when the console boots), the payload notes when it starts reading the controller. If the PS5 stopped at that moment last time, the shortcut stays **paused**, and the TV says so. Press **Try again** in Settings only if the home screen has been fine since.

## For the curious

The setting is the small file `/data/cheatspecter/prefs/pad-shortcut.json` on the console, for example `{"enabled":true,"buttons":["L2","R3"],"holdMs":800}`. Hold times from 300 to 5000 ms are accepted; anything the payload does not accept falls back to the default. The payload's state is at `GET /api/pad` (see [[Architecture]]).
