# kart-racer

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/vjiartstudio/kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/vjiartstudio/kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Entered in the make.fun bounty: https://make.fun/bounty/best-kart-racer-game-20261222-1600

**Palm Coast Kart GP** — a complete, original kart racer that plays offline
in a desktop browser from its own files: no build step, no dependencies, no
network request, no external assets.

Race 3 laps of a sunset beach circuit against 7 named AI rivals. Start on
the grid under the lights, drift through the curves to charge a mini-turbo,
drive through glowing item boxes for a Turbo Berry boost, a Bubble Shield or
a Slippery Peel to drop for the kart behind, watch the lap counter, position,
live standings, track map and speedometer, and cross the chequered finish
first for the confetti results screen.

## Play

Open `game/index.html` in a desktop browser, or serve `game/` with any
static file server.

- Arrow keys / WASD — accelerate, brake, steer
- SHIFT — drift while steering; release for a boost
- SPACE — use the item from a `?` box
- P pause, R restart, M sound; touch buttons and mouse steering also work
- Off-road sand slows you down; bumping a rival costs speed unless your
  Bubble Shield is up. Best lap is timed on the results screen.

## Layout

- `main.ts` — hand-in program (Node 22.18+): copies `game/` and
  `screenshots/` to the output directory (`/output`, or
  `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
  make.fun library.
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged.
- `game/index.html` — the whole game, self-contained (canvas pseudo-3D
  road, AI rivals, items, HUD, WebAudio sound).
- `screenshots/` — real renders of the game running.
- `LICENSE` — MIT.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
