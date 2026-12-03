# PIN RUSH

An endless lockpicking game for the "No internet" screen. You are a robber in an old bank at midnight. Every door is locked, and something is chasing you down the hallway. Pick one lock after another, as far as you can get.

Version 1.0.0. By DiforNet.

> **License notice:** this repository is public so the source can be read. It is **not** open source. You may not use, copy, modify, or redistribute it without a written agreement from DiforNet. See [Licensing](#licensing) and [LICENSE](LICENSE.txt).

## Play

Open `pin-rush.html` in any modern browser. It is one self-contained file with no build step, no dependencies, and no network requests, so it works fully offline.

Press **Space** or tap the lock to start.

## Controls

| Key / input | Action |
|---|---|
| **Space**, **Up**, **Enter**, click, or tap | Set the pin |
| **P** | Pause or resume |
| **M** | Sound effects on or off |
| **H** | How to play |
| **R** | Restart after game over |
| **Esc** | Back to the offline page after game over |

## How it plays

- Each lock has several spring pins. Tap when a pin's gap lines up with the dashed shear line. The amber band in the middle is a **perfect** hit.
- Perfect hits build a streak and score more, and they add time to the time bar.
- You have a limited number of picks. A badly timed tap snaps one.
- Opening a door sends you running down the hallway to the next one, with the monster behind you.
- Difficulty rises over the first 22 doors, then stays at its maximum so it never becomes impossible.
- Your high score and sound setting are saved in the browser's local storage.

## Integrating into a browser

The game is meant to run as the offline error page. If you hold a written agreement with DiforNet, bundle `pin-rush.html` as the page shown when there is no connection. Keep every copyright notice, the metadata, and the "made by DiforNet" watermark in place. Removing them breaches the license.

## Licensing

Copyright (c) 2025 DiforNet. All rights reserved.

DiforNet (Palakkad, Kerala, India) is the sole author and owner. Use of the software requires a written agreement signed by DiforNet. The current authorized licensee is Gentix Science Ltd (Amravati, Maharashtra, India).

To ask for permission, contact DiforNet at **difornet.official@gmail.com**. Website: https://difornet.pages.dev
