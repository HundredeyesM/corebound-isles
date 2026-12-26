# Corebound Isles

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/HundredeyesM/corebound-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/HundredeyesM/corebound-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An original offline open-world island game for desktop browser, entered in the
[make.fun "Make the best open world game" bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).

Walk or ride a scooter (E) along a golden route to six landmarks — lighthouse, harbor,
market, observatory, shrine and windmill — collect the AI cores, and return them to the
CHAYNE Office tower. Includes a live minimap, quest HUD, timer and a win screen.
Single-file game, zero external resources, no network requests.

## Controls

- Move: WASD / arrow keys, or click-to-move
- E: mount / dismount the scooter
- Shift: run
- Follow the golden dashed route to each landmark, collect its AI core, then return
  all cores to the glowing dock at the CHAYNE Office tower

## Play locally

```sh
node serve.ts            # serves game/ at http://localhost:8080
```

or open `game/index.html` in a desktop browser. No build step; plays fully offline.

## Hand-in program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` with `buildDossier` from
`vendor/makefun-game.ts` (the make.fun kit library, vendored unchanged).

## Layout

- `game/index.html` — the whole game in one file (world, route graph, NPCs, scooter,
  core-delivery quest, HUD, minimap, win screen)
- `screenshots/` — four real renders of the game (opening, riding, collecting, win)
- `kit/` — design document, test report, transcript note and submission notes
- `vendor/makefun-game.ts` — make.fun kit library, unchanged

## License

MIT — see `LICENSE`.
