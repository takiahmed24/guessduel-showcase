# GuessDuel

Number guessing duel for Android and the web. Play it in the browser at **[guessduel.takiapps.com](https://guessduel.takiapps.com)**.

<img src="screenshots/fight.webp" width="270" alt="A blue lock boxer hits a red lock boxer after a good guess">

## What it is

You and your rival each hide a secret number. You take turns guessing, and the colours show which digits are right. Crack the other code first and their lock is knocked out.

Free, no ads, no account. English and Bangla. The Android app is in closed testing on Google Play, so it is not open to everyone yet.

## How it works

- **Play alone:** 40 levels with 8 bosses, one new lock every day, or a free fight against the computer. These work offline.
- **Play a friend:** send a link, a 6-letter code or a QR code. The app and the browser can play each other. Two players can also share one phone.
- **Online server:** every match runs in its own room on the server. The server keeps both secrets and judges each guess, so a player can't see the other code before the match ends.
- **Same rules everywhere:** the rules are written in TypeScript, with a Dart copy in the app. Shared test cases check that both give the same results.

## Built with

- **App:** Flutter (Dart), Kotlin
- **Website:** React, TypeScript, Vite, installable as a PWA
- **Server:** Cloudflare Workers, Durable Objects, D1 (SQLite)
- **Tests:** Vitest, Node test runner, Flutter tests, Playwright

## Screenshots

| Levels | Boss | Vault keypad |
|---|---|---|
| ![Levels](screenshots/levels.webp) | ![Boss](screenshots/boss.webp) | ![Vault keypad](screenshots/keypad.webp) |

| Today's lock | Win | Friend match |
|---|---|---|
| ![Today's lock](screenshots/today.webp) | ![Win](screenshots/win.webp) | ![Friend match](screenshots/friend.webp) |

---

The code is in a private repo. I can show it on request.
