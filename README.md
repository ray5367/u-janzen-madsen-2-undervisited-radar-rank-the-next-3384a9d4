# Undervisited Radar: Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ray5367/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ray5367/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the [Undervisited Radar bounty](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4): given one snapshot of Roblox games, rank the under-25,000-visit games most likely to pass 100,000 visits within the next 30 days.

## What it does

`main.py` reads one snapshot and writes a ranked list of at most 10 game ids,
likeliest breakout first. A game is eligible when its total visits are under
25,000; it breaks out when its visits plus its next-30-days visits reach
100,000.

## How to run

```sh
python3 main.py
```

The program reads the snapshot from `/input/<id>.in` (the single `*.in` file
in `/input`) and writes its answer to `/output/<id>.out` as
`{"ranked": ["g123", ...]}`. Under the process driver the mounts are temp
directories named by `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`; the program
reads those variables when set and falls back to `/input` / `/output`.
no wall clock in any decision, fully deterministic. Each case runs in
~0.1–0.5 s, well inside the 2 s cap.

## The model

Per game, a log-linear fit of the 14 daily-visit counts gives an estimated
daily growth rate, shrunk toward a prior (single-day launches keep a small
positive prior; two-point fits are shrunk almost to zero, since a two-point
residual is meaningless). From the fitted level and shrunk rate the program
projects the 30-day gain and compares it with the visits still needed to
reach 100,000 (log projected/needed, and the margin over the sustained rate
that would exactly be needed). Staying power enters through the favorites
share and the session length (both capped — beyond ~0.12 favorites / ~24
minutes they stop helping), plus consistency signals: fit residual, one-day
spike vs the median, last-3-days acceleration, and the share of rising days.

The 15 features feed a small gradient-boosting classifier (150 depth-2
trees, fitted on the 12 public practice snapshots; the trees and bin edges
are stored as data inside `main.py`). The week kind is read off
platform-wide drift — the median 7-day mean ratio over all games,
established games included: below 0.94 looks like a no-breakout week
(answer `[]`), 0.94–1.03 quiet, 1.03–1.15 normal, above 1.15 viral. The
number of picks maximises the expected DCG score against the kind's typical
breakout count (2 / 5 / 10).

## Local results (dev cases, reference checker)

| case | score | bar 0.4 | case | score | bar 0.4 |
| --- | --- | --- | --- | --- | --- |
| ex1 | 1.0000 | pass | p07 | 0.7799 | pass |
| p01 | 0.6131 | pass | p08 | 0.8701 | pass |
| p02 | 1.0000 | pass | p09 | 1.0000 | pass |
| p03 | 0.7654 | pass | p10 | 1.0000 | pass |
| p04 | 0.7227 | pass | p11 | 1.0000 | pass |
| p05 | 0.6992 | pass | p12 | 1.0000 | pass |
| p06 | 0.7041 | pass | | | |

13/13 dev cases pass. Honest generalisation estimate from
leave-one-case-out validation (model refit without each case): 11/12
practice cases pass at bar 0.4, mean score 0.77.

## License

MIT — see [LICENSE](LICENSE).
