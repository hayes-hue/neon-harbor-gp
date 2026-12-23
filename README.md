# Neon Harbor GP — 8 racers · 3 laps · 6 items · 4 karts · 12 upgrades · 16 feats · 4 surfaces · 8 interlocking systems

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/hayes-hue/neon-harbor-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/hayes-hue/neon-harbor-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Sunset kart racing around a neon harbor: cranes, lanterns, a wet dock
straight and seven rivals who draft, block and rubber-band back at you.
Pick a kart in the garage, launch off the grid, drift for boost, gamble
on item boxes, and cross the finish first over 3 laps.

![Garage](screenshots/1-garage.jpg)
![Grid](screenshots/2-grid.jpg)
![Race](screenshots/3-race.jpg)
![Report](screenshots/4-report.jpg)

## The loop

Garage (4 karts, 12 upgrades, coins) → grid start with 8 racers →
3 laps of the Harbor Loop → item boxes and coins on the racing line →
pit lane when tires fade → graded race report with a WHAT HAPPENED
breakdown → prize coins and feats → back to the garage.

## Eight systems, all connected

- **Drift-boost** — hold SHIFT through a corner, release into boost; drifting eats tires.
- **Slipstream** — sit behind a rival on the crane straight for free speed.
- **Item roulette** — TURBO, SHIELD, INK, MAGNET, BOMB, STAR from track item boxes.
- **Tire wear** — grip falls off a cliff under 35%; the pit lane restores it.
- **Energy** — drains with speed, refilled in the pits; upgrades stretch it.
- **Weather grip** — 4 surfaces rotate by lap: dry asphalt, wet dock, sand dust, neon slick.
- **Rival AI** — 7 named rivals with skill bands and rubber-banding.
- **Pit lane** — slow outer lane trades position for tires and energy.

HUD shows lap counter, lap/best times, position, speed, item, energy and
tire meters, and a live minimap with all 8 racers. 16 feats track feats
from First win to Champion.

## Play

Static files, no network: open `game/index.html`, or `node serve.ts`
then http://localhost:8080. Arrows drive, SHIFT drifts, SPACE uses the
item. Entry point `main.ts` (Node 22) hands `game/` and `screenshots/`
to the judge as a dossier via `vendor/makefun-game.ts`.

Built for the make.fun kart racer bounty. Original art, names and code.
