# Void Lantern — a space exploration game

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/Karyawan002/space-exploration-game/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/Karyawan002/space-exploration-game/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

An uncharted sector. Eight worlds. One small ship with a lantern for a heart.

**Void Lantern** is a complete, original space exploration game that plays offline in a desktop browser from its own static files (`game/index.html`, no network requests, no libraries).

## How to play

- **WASD / arrow keys** — thrust. Drift is real; **SHIFT** brakes.
- **SPACE / click** — send a scan pulse that charts nearby worlds (unknown sites are faint `?` glimmers until scanned).
- **E** — survey a world when close and slow, or dock at Lantern Station.
- Watch three resources: **fuel** (thrust and scans burn it; recover fuel cells), **oxygen** (always ticking, faster inside radiation shoals; surveying tops it up), and **hull** (asteroid scrapes hurt).
- **Win:** survey 6 of the 8 sites — ocean, forge, ice, jungle, desert and twilight worlds, a derelict relay and a crystal asteroid — then return to Lantern Station. Every discovery is written into the ship's log.
- **Lose:** hull, oxygen or fuel runs out in the dark between stars. Press **R** to fly again.

The sector is generated deterministically from a seed (`?seed=`), so every expedition is reproducible. Screenshots in `screenshots/` are real renders of the game running in headless Chrome (`?shot=start|play|scan|end`).

## Layout

- `game/index.html` — the whole game (canvas, keyboard + mouse, WebAudio blips)
- `main.ts` — Node 22 entry point from the make.fun kit; copies `game/` and `screenshots/` to the output and writes the dossier
- `vendor/makefun-game.ts` — vendored make.fun library, copied from the kit unchanged
- `screenshots/` — 4 real screenshots (cover first)

Run locally with any static server, or `MAKEFUN_OUTPUT_DIR=out node main.ts` to produce the hand-in dossier.

MIT licensed. Built by Karyawan002 for the make.fun bounty "Make the best space exploration game".
