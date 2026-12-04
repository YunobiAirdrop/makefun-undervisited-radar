[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/YunobiAirdrop/makefun-undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/YunobiAirdrop/makefun-undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar

Entry for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4):
given one snapshot of Roblox game records, rank the games under 25,000
total visits most likely to pass 100,000 visits within the next 30 days.

## How it works

`main.py` (pure Python 3.13 standard library, deterministic, no network)
reads the snapshot from `/input/<id>.in` and writes
`{"ranked": [...]}` to `/output/<id>.out` (stdin/stdout fallback for
local testing).

1. **Features per eligible game.** Flat-projection coverage
   (`log(level * 30 / need)`), a Theil-Sen log-slope of the 14 daily
   counts capped and shrunk by the number of non-zero days (a spike day
   or a 2-day launch cannot fake a trend), favorites/visits ratio,
   average session length, age, last-7d vs first-7d growth, recent
   acceleration, last-day spike vs the 7-day median, a young-launch
   flag, and the share of up-days in the last 7 days.
2. **Two fitted models.** A ridge regression predicting log next-30-day
   visits and a logistic regression predicting P(breakout), both fitted
   on the 12 public practice snapshots. Rank =
   0.7 * rank-percentile(ridge) + 0.3 * rank-percentile(logit).
3. **Week-type gate.** The platform drift — last vs first day's total
   visits of the established games — separates no-breakout weeks
   (~0.81–0.82) from every breakout week (~0.93+). Below 0.88 the
   answer is the empty list: any pick scores 0 on such a week.
4. **Adaptive pick count.** The expected breakout count is the sum of
   the logit probabilities: 10 picks when it reaches 8 (a viral week,
   where the denominator is set by the breakouts anyway), otherwise
   round(sum) − 1, at least 1 — the marginal pick below the expected
   breakout count is usually wrong and dilutes the score.

## Local validation

Leave-one-case-out on the 12 practice snapshots: total score 7.82 of
12 at the 0.4 bar, 11 of 12 cases passing. Fitted on all 12, the entry
scores 8.30 across the 13 public examples (ex1 scores 1.0; 11 of the
12 practice cases pass at 0.4, the miss being p02 at 0.30) and outputs
the empty list on all three no-breakout weeks. Runtime is ~0.2 s per
case (limit 2 s) and repeated runs are byte-identical.
