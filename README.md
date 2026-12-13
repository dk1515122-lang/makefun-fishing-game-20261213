# Lantern Tide II — Walk, Cast, Collect

[![bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/dk1515122-lang/makefun-fishing-game-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/dk1515122-lang/makefun-fishing-game-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

A single-file canvas fishing game. No network, no libraries, no external assets —
open `game/index.html` in a browser and play.

## How to play

You are not glued to one spot. **Walk the dock (A/D)** to choose your water,
then aim with **angle (W/S) + power (hold/release SPACE)**. Where the bobber
lands matters: the **shallows** (reeds), the **reef** (rocks) and the **deep**
(open sea) each hold different fish.

- **Bite flash** — a fish shadow circles in (its size hints the species), fake
  nibbles try to bait an early strike, then the bobber plunges: splash, giant
  "!", a beep, brief slow-motion and a red **NOW! 提竿! SPACE!** banner.
- **The fight** — hold SPACE to reel, release to ease tension, and tap **A/D to
  follow the fish** as it lunges left and right. Red tension snaps the line.
- **Dex** — 10 species from Lantern Minnow to the legendary Old Leviathan,
  rarity-coloured (common → legend). New species pop a dex card. Press **L**.
- **Weather & time** — dusk → night → dawn; rain makes fish bite faster and
  stirs storm eels; ink squid and the Leviathan favour the night.
- **Events** — treasure chests and message bottles drift past; land a cast on
  one for coins or a hint about where a rare fish lives.
- **Quests** — a quest bar tracks goals (catch 3 perch, land a rare fish,
  combo x3, dex 6/10…) and pays bonus coins; dex progress bar sits top-right.
- **Combo** — consecutive landings multiply coin value; a lost fish resets it.
- **Shop (B)** — sell automatically on landing, then upgrade rod (cast power),
  line (tension room) and bait (rare-fish odds), three tiers each.

HUD always shows session time, phase, weather, coins, catch count, combo
multiplier and dex progress. **P** pauses.

## Screenshots

![walk and cast](screenshots/1-walk-cast.jpg)
![bite](screenshots/2-bite.jpg)
![reel](screenshots/3-reel.jpg)
![dex and ledger](screenshots/4-dex-ledger.jpg)

## Run / hand in

Serve locally with `node serve.ts`, or hand in with `node main.ts`
(`MAKEFUN_OUTPUT_DIR=out node main.ts` outside the grader).
