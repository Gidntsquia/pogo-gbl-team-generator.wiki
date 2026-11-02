# Fitness Ladder Crux

Why the search's own score barely predicts how a team does on the ladder, and what that caps.

## Question

The search ranks its final teams by in-run fitness (win rate against its own evolving opponents). How closely does that rank follow the win rate against the 1000 real ladder teams? If it follows loosely, no amount of tuning the search can reach the best teams it finds.

## What was run

- Proxy study (noise3): 36 bank cells x 15 elites, each scored on the ladder. For each in-run quantity, Pearson r with the ladder score and the ladder score of the best-of-8-cells team picked by it.
- Oracle: the best elite of each cell on the ladder, best of 8 cells (uses the ladder, so a ceiling).
- Knob trial: two settings meant to raise r, `--curated-ratio 0.9` and `--final-fresh 400`, 4 cells each, against the bank.
- Ceiling check: the oracle against the baseline.

## Result

| in-run quantity | r pooled | best-of-8 mean | gap closed |
|---|---|---|---|
| in-run fitness (final-pass win rate) | 0.24 | 59.05 | 10 % |
| selection fitness | 0.25 | 60.17 | 28 % |
| recent-generations win rate | 0.25 | 59.79 | 22 % |
| combined score | 0.28 | 59.72 | 21 % |
| raw win rate | 0.33 | 57.92 | -8 % |
| average HP margin | 0.40 | 58.50 | 1 % |
| consistency score | 0.22 | 58.75 | 6 % |

- Oracle best-of-8: 64.59 (sd 0.87) against a baseline in-run top-1 of 58.41 (sd 2.49). Best race cell reached 63.91 (`top-teams.md`).
- In-run fitness r with the ladder is 0.24, 90 % range [0.16, 0.32], Spearman 0.21. Within a cell it is 0.20.
- Knob trial: curated-ratio 0.9 gave r 0.17 ([-0.25, 0.54]) and a paired top-1 gain of 1.57 ([-2.80, 5.94], n 4). Final-fresh 400 gave r 0.28 ([0.12, 0.44]) and a gain of -0.06 ([-0.18, 0.07], n 4). Both are open; settling them needs 27 more cells (7.3 GPU h) for curated-ratio and 1 more cell for final-fresh.
- Ceiling: the gap between the baseline (about 58.5) and the oracle (about 64.6) is about 6 pt. No proxy that keeps the ladder held out closes more than 28 % of it.

## Verdict

The search finds teams that reach about 64 on the ladder, and its own fitness identifies them only weakly. Average HP margin has the highest r (0.40) but closes almost none of the gap as a picker, and no knob has yet raised r.

The open question, in the user's words: "whether to tune final fresh or add knobs so in-run fitness tracks the held-out ladder more closely."

When the 1000 ladder teams become the training opponents (the GL8 run), the in-run fitness measures the quantity directly and the question changes: see [Ladder Held-Out Set](Ladder-Held-Out-Set).

## Where the data lives

`out/ladder-opt-s28/noise3/{proxy,knobs,methods}.md|json`, `top-teams.md`. Archive PLAN/EVAL: 2026-11-02 noise3-fp2-rerun-and-proxy-study and noise3-overnight-until-noon.
