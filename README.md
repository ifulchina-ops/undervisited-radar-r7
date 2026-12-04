# Undervisited Radar ranker

[![competition](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ifulchina-ops/undervisited-radar-r7/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/ifulchina-ops/undervisited-radar-r7/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Bounty: https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4

makefun anchor 79564c970a212affd2661a54ad086b37dea73d21 round 34527395

## What it does

`main.py` reads one snapshot from `/input/<id>.in` and writes a ranked list of
at most 10 eligible game ids (under 25,000 visits) to `/output/<id>.out`: the
games most likely to reach 100,000 visits within 30 days, likeliest first. An
empty list is written when no breakout is expected.

## Method

- 125 features per game: trajectory levels, log-slopes over several windows,
  spike/fade shape, staying power (favorites share and session length),
  30-day projections against the visits still needed, required-growth
  margins, launch/age effects, platform-drift interactions, plus
  snapshot-relative z-scores, percentiles, and gaps to the field's best.
- An ensemble of three fitted members, z-scored inside the snapshot:
  L2 logistic regression, a 170-tree depth-3 histogram gradient booster,
  and a pairwise ridge ranker on the 18 strongest features.
- Breakout probabilities come from a probit link shifted by the platform
  drift (20x the median established game's log-slope), so quiet, normal,
  viral, and empty weeks calibrate differently.
- The list length (0-10) is chosen by a seeded Monte Carlo (1,600 sims)
  over the week-kind posterior: each sim draws a kind, scales the
  probabilities toward that kind's expected breakout count, samples
  breakouts, and scores every prefix length; the length with the best
  expected score wins. Tiny fields use an absolute-probability blend.

The program is deterministic (fixed seed), uses only the Python standard
library, and runs well inside the 2-second case cap.
