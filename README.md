# Weekly News — Thursday, 3 December 2026

[![news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/helloworld-x3/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/helloworld-x3/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

One image summing up the world's news of **Thursday, 3 December 2026**, for the
[make.fun news-image-20261203 bounty](https://make.fun/bounty/news-image-20261203).

## The day in one image

- **Lead — Russian strike hits Kyiv mall, killing four.** A missile struck a shopping centre in Kyiv's Obolon district on Thursday, killing four people and wounding at least seven. It followed a wave of Russian strikes on Wednesday that killed at least 21 people across Ukraine and damaged the German embassy and the National Opera House in Kyiv. US Secretary of State Marco Rubio warned at NATO in Brussels that the war risks spreading beyond Ukraine.
- **United States — Senate passes Epstein files bill.** The Senate unanimously passed the Epstein Files Transparency Act II, a day after the House voted 419–4. The bill now goes to President Trump.
- **China / North Korea — Kim wraps up first state visit to China in 44 years.** Kim Jong Un ended his two-day state visit after talks with Xi Jinping, a 21-gun salute and a tea meeting at Zhongnanhai, and headed home by train.
- **Technology — Nvidia chief faces Senate over chips reaching China.** Jensen Huang testified to the Senate Banking Committee on how advanced AI chips reached China, in his first public hearing since his reinstatement.

The main photograph is a real photo of Kyiv's National Opera House (file photo — the building was damaged in Wednesday's strikes), by Guillaume Speurt, CC BY-SA 2.0, via Wikimedia Commons. All facts were verified against the sources listed in [SOURCES.md](SOURCES.md).

## How the entry is built

`card.html` lays out the card (masthead with the date, headline band, real photo, summary box, three secondary stories, source line) and is rendered to `entry.png` (1024×1024) with Playwright + Chromium. `main.ts` (Node 22, standard library only) first runs a pre-flight check — entry.png must exist, be a PNG or JPEG, and sit inside the gate's limits (≤1 MiB, ≤1024×1024) — then copies it to the output directory.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
