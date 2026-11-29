# Saturday 28 November 2026 — in one image

A program that draws a newspaper front page summing up Saturday
28 November 2026: 13 illustrated story cards, the day in three
stories, a world map with numbered pins, an hour-by-hour timeline,
the day in numbers, 26 more stories, and a date check panel.

## How it works

`main.py` is Python 3.13, standard library only. It draws everything
with code — flat illustrations, a simplified world map, and text —
and writes `/output/entry.png` (1024x1024, deterministic: two runs
produce byte-identical output).

## Typography

Clean solid type throughout, which is the point of this version:
DejaVu Serif Bold for headlines and DejaVu Sans for body text,
embedded as a compressed glyph atlas inside `main.py` and rendered
from memory. No outline, stencil or decorative faces — every word
stays legible at 300 pixels across.

## Stories

All 39 stories happened, or were first reported, on Saturday
28 November 2026, verified against that day's wires (AP, Reuters,
AFP, ABC, CEC, SPA, USGS, MSF, WHO, Adobe, NBC, CCTV, CNA, AAP,
Guardian). Each card carries a confidence chip: DONE, OFFICIAL,
REPORT, SAID or CLAIM — see the HOW SURE legend on the page.

Things that look like 28 November news but are not are listed in
the DATE CHECK panel instead of being drawn as news: Germany's
€556bn budget (voted Fri 27 Nov), the Myanmar school strike in
In Yon (Thu 26 Nov), the ICJ genocide ruling on Myanmar (19 Nov),
and Phumzile Mlambo-Ngcuka's death (Fri 20 Nov; her funeral was
Saturday).

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## make.fun

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128)
[![make.fun](https://make.fun/badge/news-image-20261128/haidildariell/news-image-20261128-v2/rank.svg)](https://make.fun/bounty/news-image-20261128)
[![make.fun](https://make.fun/badge/news-image-20261128/haidildariell/news-image-20261128-v2/reward.svg)](https://make.fun/bounty/news-image-20261128)

Bounty: https://make.fun/bounty/news-image-20261128
