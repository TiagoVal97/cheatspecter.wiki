The **Learn** page is a short course built into the app: twelve lessons, from "what is a game's memory?" to cheats that survive a game update. It is on the first screen, and at the top of the page, next to the Settings gear, once you are connected. Every lesson step has its own address (for example `#/learn/find-a-number/3`), so a reload or a saved link opens the same step (beta, new in 0.4.3).

![The Learn page](https://raw.githubusercontent.com/TiagoVal97/cheatspecter/main/docs/screenshots/learn.png)

## How it works

- Each practical lesson comes with a **practice game** that runs inside the page. The real Find, Memory and Code tools are pointed at it, so what you learn is exactly what you will do on a real game.
- No console is needed, and nothing you do can harm a real game.
- You read a little, try it, and the lesson checks by itself that you reached the goal. Hints appear step by step, and **Show me** performs the step if you are stuck.
- Practical lessons end with a challenge on a different game with different numbers.

## The lessons

**Finding and changing values**

1. How games remember things
2. Find a number you can see
3. Change it and hold it
4. Values you cannot see as a number
5. Decimals and other types

**Cheats that last**

6. Find the code that changes it, and switch it off
7. Save, name, group and share
8. Surviving game updates: patterns
9. Pointers: the way back to a value that moves

**Going deeper**

10. Structures: the things next to your value
11. Code with decisions: only for the player (reading and questions only; the practice game does not run injected code)
12. Good habits

## Where the lessons come from

The lessons are not inside the app. They are the files in the [`learn/`](https://github.com/TiagoVal97/cheatspecter/tree/main/learn) folder of the repository, and your browser downloads them from GitHub when you press **Load lessons**. The page asks first; choose **Not now** and nothing is downloaded.

A lesson is data only. It cannot contain code, HTML, links or images, and the app checks every file before showing it.

Your progress is saved on the PS5 when the payload is running there, so it survives the console's address changing; otherwise in the browser.

## Writing a lesson

Anyone can contribute one. [`learn/README.md`](https://github.com/TiagoVal97/cheatspecter/blob/main/learn/README.md) describes the format: text, questions, and practice steps with a described practice game and a goal the app can check. Before opening a pull request run:

```sh
node scripts/check-lessons.mjs
npm test
```

The tests complete every practice step automatically, so a goal that cannot be reached fails.
