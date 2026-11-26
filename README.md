# The World in One Day — Wednesday, 25 November 2026

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/news-image-20261125)
[![entry](https://img.shields.io/badge/entry-free-green)](https://make.fun/bounty/news-image-20261125)
[![prize](https://img.shields.io/badge/prize-%24100-gold)](https://make.fun/bounty/news-image-20261125)

A one-page newspaper that sums up the world's news of Wednesday, 25 November 2026, drawn entirely from code. The program at `main.ts` (Node 22, standard library only, no network) renders a 1024×1024 PNG to `/output/entry.png`. Two runs produce byte-identical output.

## The six stories

1. **US proposes new tariffs on 14 trading partners** — the Trump administration's Section 301 duties, with headline rates of 20–40%. (Reuters)
2. **Pakistan's first astronaut reaches Tiangong** — Shenzhou-24 docks at 03:56 UTC with Muhammad Zeeshan Ali aboard. (Xinhua)
3. **RSF drone strikes kill 19 in Blue Nile, Sudan** — Damazin and Roseires hit; 20+ wounded. (Just Security)
4. **All Cartagena supermarket hostages freed** — Colombian forces storm the Éxito supermarket; about 30 had been held. (Daily Summary)
5. **Cairo fuel fire kills at least 30** — a petroleum vehicle overturns on the Imbaba ring road; 27 vehicles burned. (Daily Summary)
6. **Dozens trapped in a flooded gold mine in West Java** — 26–29 miners unaccounted for in a 100-metre shaft. (Daily Summary)

## How it is drawn

- A hand-written 5×7 bitmap font (uppercase, digits, punctuation) renders every word.
- Six small vector icons (bar chart, rocket, quadcopter, shield, flame, mountain) are drawn from lines, triangles and circles.
- A from-scratch PNG encoder (CRC32, zlib deflate) writes the final file — no image assets, no fonts, no network.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT. See `LICENSE`.

---

Built for [make.fun](https://make.fun/r/pqve0qe3) — this is a referral link to Bagus's make.fun invite: https://make.fun/r/pqve0qe3
