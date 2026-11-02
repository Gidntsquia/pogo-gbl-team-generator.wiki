# Noise and Compute

How much of the spread between runs is luck, and whether more compute narrows it.

## Question

After the race came back inconclusive (Oct 29), the ask was to find out why the result is noisy and what would reduce it, including whether longer runs help.

## What was run

- Variance per cell size from cached scores, 0 new evolve runs (`out/ladder-opt-s28/noise/`): bank cells (population 300, 100 generations), gen2x (200), gen4x (400), pop2x (600).
- A go/no-go table (`diag/go-no-go.md`) for the paired design, using the sd of the 16 race pairs.
- A compute race (`compute/`): generations against the bank, unpaired Welch with 90 % bootstrap ranges, split-half sign check.
- New fresh-seed bank cells nb1 to nb7 later brought the bank to 36 cells (noise3).

## Result

- Bank top-1: 58.54 mean, sd 2.71, 90 % range of the mean [57.69, 59.34] (29 distinct cells; 58.47, sd 2.46 on the 36-cell bank).
- 23 distinct best teams in 29 bank cells; 27.6 % of cells share a best team with another cell. The spread is which team the search ends on.
- Sampling noise of the ladder set is 1.39 pt of that spread; the rest comes from the run.
- Go/no-go: a paired top-1 race needs 117 pairs for 1 pt (41.3 h, no go); paired top-10 mean needs 5 pairs (1.8 h, go).
- Compute race: gen2x 60.11 (n 8, sd 3.70), difference +1.57, 90 % range [-0.71, +3.62], 11 more minutes per point; gen4x (n 2, partial) 56.17, difference -2.37. Neither wins under the rule that the top-1 range must exclude 0.
- Knob tuning is closed: every factor effect is under 1.05 pt, below the between-seed sd of a bank cell, and a 1-pt effect would need about 150 pairs at 21 min each.

| cell size | generations | cells | top-1 mean | sd | wall min / cell |
|---|---|---|---|---|---|
| bank | 100 | 29 | 58.54 | 2.71 | 13.39 |
| gen2x | 200 | 8 | 60.11 | 3.70 | 30.88 |
| gen4x (partial) | 400 | 2 | 56.17 | 3.99 | 83.75 |

Best of k restarts by in-run fitness (noise, 32 cells): k = 1 58.69 (sd 2.65), k = 2 59.05, k = 4 59.46, k = 8 60.09 (sd 2.16); in-run fitness correlates with the ladder score at 0.35 across those cells.

| design | sd of paired diff | pairs for 1 pt | hours | go |
|---|---|---|---|---|
| paired top-1 | 4.34 | 117 | 41.3 | no |
| paired top-5 mean | 1.25 | 10 | 3.5 | yes |
| paired top-10 mean | 0.84 | 5 | 1.8 | yes |
| paired top-10 mean at gen2x | 1.12 | 8 | 8.0 | no |

## Verdict

Run-to-run noise (sd about 2.7 pt) is larger than every setting effect found, and doubling generations does not clearly help. Bank-size runs stay the standard; no more knob racing at this size.

## Where the data lives

`out/ladder-opt-s28/{noise,diag,compute}/`, `compute/knobs-closed.md`. Archive PLAN/EVAL: 2026-10-30 unsure-team-and-noise-method, 2026-10-31 compute-race-noise-report.
