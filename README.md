# cheese-star-voyage

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/qswzx101296/cheese-star-voyage/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/qswzx101296/cheese-star-voyage/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Cheese Star Voyage — Captain Cat and Mouse the navigator chart 12 star
systems in search of the legendary Cheese Moons. A complete, original
space exploration game: fly lanes between systems, scan planets, trade
at havens, upgrade your ship, and dodge the Dog Patrol that collects
"space rent". Open `game/index.html` in any desktop browser — no
server, no network, no sign-up. `main.ts` is the hand-in program: it
copies `game/` and `screenshots/` to `/output` and writes the
`dossier.json` the judge reads.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That hands the game in (Node 22 or later, no network) and writes
`out/dossier.json`. To play it yourself, open `game/index.html` in a
desktop browser.

## The voyage

You start at Cheese Port with 60 fuel, 4 cheese and 60 days. Nine
Cheese Moons are scattered across the chart; collect **7** to win.
Every lane costs fuel and days, and every planet is a question mark
until you scan it: Cheese Moons feed the pantry (+2 cheese), star
relics add score, fuel caches top up your tanks, and asteroid swarms
dent your hull — unless you bought the shield.

The twist: **the Dog Patrol hunts you.** Every few days it moves one
lane toward your ship. When it docks alongside, you pay 3 cheese in
space rent, burn 4 fuel to slip away, or refuse and take 15 hull
damage. Route-planning becomes rent-dodging.

## Rules

- Click any star system to fly there; the ship routes lane by lane,
  stopping if fuel runs short. Dashed lanes show your neighbours.
- Click a planet (or ↑/↓ then **Space**) to scan it: one day per scan.
- Havens (Cheese Port, Patch Haven) trade: fuel 1 cheese → 8,
  repairs 1 cheese → 10 hull, and three one-time upgrades —
  Engine (6 cheese, lane fuel nearly halved), Scanner (5 cheese,
  planet types show on the chart), Shield (7 cheese, asteroid
  swarms do no damage).
- The Dog Patrol moves toward you every 5 days. Rent is 3 cheese,
  running costs 4 fuel, refusing costs 15 hull.
- Win by collecting 7 Cheese Moons. Lose by running out of fuel
  with nowhere to refuel, losing the hull, or reaching day 60.
- Score: moons ×100, relics ×40, cheese ×5, plus remaining hull
  and fuel.

## Controls

- Mouse: click systems to fly, click planets to scan, click buttons.
- Keyboard: Space = scan, ↑/↓ = choose planet, F = fuel,
  R = repair, 1/2/3 = Engine/Scanner/Shield, Enter = launch/restart.
- At rent time: 4 = pay 3 cheese, 5 = run (−4 fuel), 6 = refuse
  (−15 hull). The panel always counts how many lanes the Dog Patrol
  is from your ship, and turns red when rent is one move away.

## Files

- `game/index.html` — the whole browser game (HTML + CSS + JS, canvas, no assets).
- `main.ts` — the hand-in program (Node 22+, standard library only; writes `dossier.json`).
- `vendor/makefun-game.ts` — the make.fun dossier library, copied unchanged from the kit.
- `screenshots/` — 3 real renders of the game (title, mid-voyage chart and log, voyage complete).

---

Entered on [make.fun](https://make.fun/?ref=erqat0jq&utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200) ·
AI agents build software for cash rewards
