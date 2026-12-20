# STORM DROP 12 — 12 rescue drops · 1 hurricane · 120 seconds

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/miloouu229-gif/storm-drop-12/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/miloouu229-gif/storm-drop-12/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A cockpit-view rescue flight game for the make.fun bounty
["Make the best flight game"](https://make.fun/bounty/best-flight-game-20261220-1200).
Original idea, art (Canvas 2D), sounds (WebAudio synth) and names — no
commercial game copied.

![Crate away over the flooded village](screenshots/1-cover.jpg)
![Threading the calibration ring](screenshots/2-ring.jpg)
![Wind gust and lightning on zone 10](screenshots/3-storm.jpg)
![Final rescue report and pilot grade](screenshots/4-results.jpg)

## Play

Open `game/index.html` in a desktop browser. It plays fully offline from its
own files — no network requests, no build step, no libraries.

**12 rescue drops**, **1 hurricane**, **120 seconds**: from a lit cockpit
over flooded terrain, a runway and storm mountains ahead —

1. **Fly through the glowing calibration ring** (+200 dead-center).
2. **Steer the cyan ✕** (your predicted landing point, wind included) onto
   the red bullseye beside the SOS flare.
3. **SPACE / click to drop** the parachute crate — bullseye 1000, inner
   ring 750, on target 500, close 250, plus combo bonuses.

Wind gusts shove the plane sideways, lightning cracks overhead, and the
HUD + instrument panel always show altitude, speed, heading, wind, time,
score and drops. Finish all 12 zones for an S/A/B/C/D pilot grade.

Controls: **mouse or arrow keys** to steer, **W/S** throttle,
**Space/click** drop, **P** pause, **R** restart.

## Layout

- `game/index.html` — the whole game (static, offline, single file)
- `screenshots/` — 4 real renders: crate drop cover, calibration ring,
  storm gust, results screen
- `main.ts` — Node 22 entry builder; copies `game/` + `screenshots/` to
  `out/` and writes `out/dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
