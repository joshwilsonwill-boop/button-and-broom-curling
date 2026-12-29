# Button and Broom

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/joshwilsonwill-boop/button-and-broom-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/joshwilsonwill-boop/button-and-broom-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered in the make.fun bounty [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125).

An original curling game in one static HTML file. You skip the Sunstones
(amber) against the Frostwolves (teal), a simple AI team that calls draws,
guards and takeouts. No libraries, no network requests, no build step:
serve the `game/` folder with any static server and open `index.html`
in desktop Chrome.

## How to play

- Four ends, eight stones per team per end. The hammer team throws last.
- Move the mouse to set the line and the weight: the dotted guide previews
  the curling path and the called stopping point.
- A and D (or the mouse wheel, or Q and E) set how much the stone curls.
- Click, Enter or Space delivers the stone.
- While your stone slides, hold the mouse button, Space or S to sweep.
  Sweeping cuts friction and carries the stone farther; wiggling the
  mouse sweeps harder. The brush trail shows where the sweepers worked.
- Arrow keys fine tune aim and weight. M mutes, P pauses, R restarts,
  H shows help.
- Only the team with the stone closest to the button scores, one point
  for each of its stones in the house that beats the other team best
  stone. A blank end keeps the hammer where it is; otherwise the hammer
  passes to the team that did not score.
- A delivered stone that stops short of the far hog line without touching
  another stone is removed, as is any stone that leaves the sheet or
  crosses the back line.
- A tie after four ends goes to an extra end.

Sound is original WebAudio oscillator blips (delivery, stone clicks,
sweeping, scoring chimes) with a mute toggle. All art is drawn
procedurally on canvas with system fonts.

## Layout

- `game/index.html` is the whole game.
- `main.ts` copies `game/` and `screenshots/` to `/output` (or
  `MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` using the vendored
  `vendor/makefun-game.ts`, unchanged from the kit.
- `screenshots/` holds four real renders of the game, cover first. The
  game supports `?shot=1` to `?shot=4` staged scenes used to take them.

## Run the handover program

```sh
mkdir -p out-test && MAKEFUN_OUTPUT_DIR=out-test node main.ts
```
