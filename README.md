# Granite & Gold — a curling duel on midnight ice

![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/jke700704-dotcom/granite-and-gold-curling/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/jke700704-dotcom/granite-and-gold-curling/reward.svg)

An original, complete curling game that plays offline in a desktop browser from its own
static files. Entry for the make.fun bounty "Make the best curling game"
(best-curling-game-20261228-2125).

## Play

Open `game/index.html` in Chrome (or any desktop browser). No network, no build step.

- **Drag back** from your stone to aim and set power, release to deliver.
- **A / D** (or ← / →) sets curl (spin) before delivery — the stone bends as it slows.
- **Hold SPACE** (or wiggle the mouse) while your stone slides to sweep: less friction,
  straighter line, brush trail on the ice.
- 4 stones each per end, 4 ends. Only the team closest to the button scores — one point
  per stone closer than the rival's best. The scoring team gives up the hammer.
- AI rival with three difficulties (Club / Provincial / World): it draws to the button
  and takes out your best stone when it can.
- Real sliding physics: friction, curl that grows as the stone slows, elastic stone
  collisions with knock-outs, hog line, house rings, end/hammer/score HUD, sound effects.

## Layout

- `game/index.html` — the whole game (single file, canvas, WebAudio, zero dependencies)
- `main.ts` — hands the entry in (copies `game/` + `screenshots/` to `/output`,
  writes `dossier.json` via `vendor/makefun-game.ts`); Node 22.18+
- `vendor/makefun-game.ts` — copied from the bounty kit, unchanged
- `screenshots/` — 3 real renders of the game (`?shot=start|play|end` preset scenes)

Run the hand-in locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## License

MIT (see LICENSE).

Bounty: [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125)
