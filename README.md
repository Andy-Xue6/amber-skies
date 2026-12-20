# Amber Skies — Ring Run

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/competitions/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Andy-Xue6/amber-skies/rank.svg)](https://make.fun/competitions/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Andy-Xue6/amber-skies/reward.svg)](https://make.fun/competitions/best-flight-game-20261219-1200)

An original browser flight game. At dusk over a sunset island, thread twelve
amber rings — out over the patchwork fields, past the harbour town, around
the far headland — then line up on runway 36 and grease the landing for a
grade. Golden stars top up your fuel; the crosswind builds after ring six;
stall it and the nose drops until you recover.

## How to play

- **← → / A D** bank, **↑ ↓** pitch, **W / S** throttle, **Shift** boost,
  **B** brake, **P** pause, **R** restart, **M** sound. Or hold the mouse
  and steer toward where you point.
- The amber arrow and dotted guide line lead to the next ring; the minimap
  (top right) shows the whole course. Altitude, airspeed and heading are on
  the HUD, with a compass strip, artificial horizon, throttle/fuel/wind
  gauges and stall / low-altitude / low-fuel warnings.
- Rings score more the faster you reach them and refund a little fuel.
  Landing after all twelve rings earns the big bonus — soft and centred
  touchdowns grade S, and leftover fuel counts too. Best score is kept.

## Run it

```sh
node serve.ts                       # play at http://localhost:8080
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # hand in: game/ + screenshots/ + dossier.json
```

Or simply open `game/index.html` in a desktop browser. The game is a single
static file with no network requests and no external assets; the island,
aircraft, harbour and dusk sky are all drawn in code, and the engine hum,
ring chimes and fanfare are synthesised with WebAudio.

## Layout

- `main.ts` — Node 22 entry program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `serve.ts` — tiny local static server for play-testing
- `game/index.html` — the complete playable game
- `screenshots/` — real browser renders of the game (title, ring run, harbour
  town, final approach)
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged

## License

MIT — see `LICENSE`.
