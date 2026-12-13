# The Lantern Ledger

![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/Finocchiow/makefun-lantern-ledger/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/Finocchiow/makefun-lantern-ledger/reward.svg)

Entered in [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) on make.fun.

One dock, one day, every fish counted. A complete fishing game in a single
static page (`game/index.html`, no network, no build step): hold to charge
the cast while the wind bends your landing ring, strike when the bobber
flashes, then reel against a tension meter whose red zone snaps the line.
Every catch is weighed, priced and written into the day ledger against a
180-coin quota.

- Five phases of light (dawn → night) change which of the ten species feed;
  after dark, a brighter lantern wakes the Lantern Goldfish.
- One-line shop (keys 1/2/3): Bait (+rare bites), Line (+tension headroom),
  Lamp (wakes golden fish) — price and effect always on screen.
- Keyboard (SPACE) and mouse, procedural WebAudio from the first gesture,
  deterministic `?shot=cast|tension|catch|night&seed=N` scenes.

Economy check (ordinary play, simulated from the species table): a typical
catch is worth 12–35 coins, so the 180-coin quota lands in roughly 8–12
counted fish across the five phases — reachable in one day, never in the
first phase, and a single golden fish (about 75 coins) is a windfall, not
a requirement.

Run the entry program: `node main.ts` (writes `/output`, or
`MAKEFUN_OUTPUT_DIR`). Play locally by serving `game/` with any static
server. MIT licensed.
