# Emberfall Vale
![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/mouwendi520158168-art/emberfall-vale/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/mouwendi520158168-art/emberfall-vale/reward.svg)
[make.fun bounty](https://make.fun/bounty/best-open-world-game-20261224-0000)

An original open-world browser game for the make.fun bounty "Make the best open world game".

Cross a 5200x3800 vale on foot or by vehicle. Follow the gold quest route through
Emberfall Town, Windmill Hill, the Crystal Observatory, Lighthouse Point and
Castle Emberfall; talk to villagers, fight slimes, use the minimap / full map (M),
and gather all 12 ember shards. Day-night cycle, landmarks, roads, lake, farm,
forest and peak are all drawn in code — no network requests, no assets.

## Play
Open `game/index.html` in a desktop browser, or run `node serve.ts` and visit
http://localhost:8080.

Controls: WASD/arrows move, Shift run or drive fast, E talk / enter or leave a
vehicle, Space or click attack, M full map, P pause.

## Build / hand in
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored make.fun library (`vendor/makefun-game.ts`, copied from the kit unchanged).

License: MIT (see LICENSE).
