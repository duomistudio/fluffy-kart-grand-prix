# Fluffy Kart Grand Prix

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/duomistudio/fluffy-kart-grand-prix/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/duomistudio/fluffy-kart-grand-prix/reward.svg)

An original pseudo-3D kart racer that plays offline in a desktop browser
from its own files. Race as **Duomi** the Samoyed against Doraimi and six
rivals over **3 laps** of the Snowpine Circuit — a snowy mountain track
with pines, snowmen and boost pads.

![Race](screenshots/1-race.png)

## Play

Open `game/index.html` in a desktop browser (Chrome recommended). No
network, no assets, no build step — the whole game is one HTML file of
pure canvas + WebAudio synthesis.

Or build the entry bundle with Node 22+:

```sh
node main.ts   # writes out/game/, out/screenshots/, out/dossier.json
```

## Controls

| Key | Action |
| --- | --- |
| ↑ / W | Accelerate |
| ↓ / S | Brake |
| ← → / A D | Steer |
| Space | Use item |
| Shift (while steering) | Drift — release for a mini-boost |
| P | Pause |
| M | Mute |
| Mouse hold | Steer toward the held side + accelerate |

## Features

- **8 racers on a starting grid**, countdown, lap counter, live position
  (1st–8th), race clock, best-lap and current-lap timing, progress strip
  showing every racer, and a results table when you cross the finish.
- **AI opponents** with individual skill, racing lines, overtaking,
  item use and gentle rubber-banding so the pack stays competitive.
- **Items** from floating ? boxes, weighted by race position: banana
  peel, boost mushroom, homing shell, and an invincible star.
- **Boost pads**, drift boosts with charge meter, off-road slowdown,
  kart-to-kart bumping, spin-outs with star immunity.
- **Original art and sound**: every kart, Samoyed driver, pine, snowman
  and mountain is drawn in code; engine hum, countdown beeps, pickups,
  boosts and fanfare are synthesized with WebAudio.
- Screenshot scenes: append `?demo=grid|race|item|finish` to the URL to
  jump straight into a staged scene.

## Layout

- `game/index.html` — the complete game (static, offline)
- `main.ts` — Node 22 build entry; copies the game to `out/` and writes
  `out/dossier.json` (uses `vendor/makefun-game.ts` when present)
- `screenshots/` — grid, race, items and final-lap scenes
- `LICENSE` — MIT

## License

MIT — see `LICENSE`.
