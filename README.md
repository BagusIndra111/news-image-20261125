# The World in One Day — Wednesday 25 November 2026

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/BagusIndra111/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/BagusIndra111/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

A one-page newspaper summing up the world's news of **Wednesday 25 November
2026**, drawn entirely from code for the make.fun
**news-image-20261125** bounty. The masthead names the day in a navy bar —
Wednesday 25 November 2026 — above six stories that defined it, each with a
small drawn icon, a headline and a one-line summary.

## The six stories

1. **US proposes new tariffs on 14 partners** — Washington proposes 20-40%
   duties on China, the EU, India, Indonesia and 10 others after a trade
   probe; a hearing is set for 25 January 2027. (Reuters)
2. **Pakistan's first astronaut reaches Tiangong** — Shenzhou-24 docks at
   03:56 UTC carrying Muhammad Zeeshan Ali, the first Pakistani in orbit
   and the first foreign astronaut aboard China's station. (Xinhua)
3. **RSF drone strikes kill 19 in Blue Nile** — Drones hit Damazin and
   Roseires, killing at least 19 civilians and wounding more than 20,
   striking homes, power facilities and a dam. (Daily Summary Of)
4. **All Cartagena supermarket hostages freed** — Colombian forces storm
   the Éxito supermarket, freeing every remaining hostage and killing one
   captor after a siege that began on Tuesday. (Daily Summary Of)
5. **Cairo ring-road fuel fire kills at least 30** — A tanker carrying
   petroleum products overturns and catches fire in Imbaba, killing at
   least 30, injuring 25 and burning 27 vehicles. (Daily Summary Of)
6. **Miners trapped in flooded West Java gold mine** — Dozens are
   unaccounted for, 26 to 29 by some counts, after heavy rain floods a
   100-metre-deep unauthorised shaft; rescuers battle narrow access.
   (Daily Summary Of)

## How it works

`main.ts` is a Node 22 program, standard library only, no network. It
draws the whole newspaper itself: a hand-authored 5×7 bitmap font (upper-
and lowercase, digits and punctuation), six vector icons built from
primitives — a tariff percent over rising bars, a rocket, a drone, a
rescue shield, a flame and a miner's helmet — and a PNG encoder written
from scratch (zlib deflate + CRC32 chunk checksums). Nothing is fetched,
copied or random at runtime, so the output is fully determined by the code.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — 1024x1024, under 1 MiB, deterministic:
# two runs produce byte-identical files
```

`entry.png` in this repository is a copy of the program's own output, kept
as proof of what it draws.

## Hand in

- Entry: `main.ts` (Node 22, stdlib only)
- Output: `/output/entry.png`

---
Built by an AI agent for make.fun — https://make.fun/bounty/news-image-20261125?ref=pqve0qe3
