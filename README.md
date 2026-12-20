# Aurora Courier

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Winpoem/aurora-courier-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Winpoem/aurora-courier-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A tiny flight game: deliver the night mail under the northern lights.
Thread glowing rings for combo points, gather fallen stars, grab fuel
cans, and dodge storm clouds and night birds over a snowy valley.

## Play

Open `game/index.html` in a desktop browser — it is a single static
file with no dependencies and no network requests. Or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

## Controls

- Steer: Arrow keys / WASD / mouse / touch
- Shift: boost (burns fuel faster, scores faster)
- Space: brake
- P: pause · M: mute · R: restart · Enter: start

## Rules of the sky

- Rings: 100 points × combo. Chain rings to raise the combo (up to ×8);
  missing one resets it.
- Fallen stars: 25 × combo. Fuel cans: +34 fuel.
- Storm clouds and birds cost one hull heart (you have three).
- Fuel always drains; boost drains it faster. Level rises with distance,
  and the sky gets busier. Wind gusts push you up or down the valley.

Deterministic screenshot poses: `game/index.html?shot=start|play|end&seed=1`
(see `shots.json`).

## Handing in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
