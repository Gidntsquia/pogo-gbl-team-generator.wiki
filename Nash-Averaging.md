# Nash Averaging (research idea #2) — tried and dropped

## What is Nash averaging, and how is it different from today?

**How today's ranking scores a team.** Every generation, each candidate team battles a pool of
opponent teams, and its score is its win rate against that pool. Not every opponent counts the
same. Today the counts are set by fixed rules before anyone looks at who beats whom: teams built
around the same two Pokémon share one vote (`archetypeGroups`/`archetypeWeights` in
`src/meta/archetypes.js`, so a crowd of near-copies cannot dominate), and stronger opponents count
a bit more.

**How Nash averaging scores a team.** Nash averaging lets the battle results decide the counts
instead. Picture two sides: the team side wants the best possible win rate, the opponent side
wants to make the team side lose. The opponent side ends up putting its weight on the opponents
that are hardest to beat. An opponent that almost every team beats, or that plays like a copy of
another opponent, adds nothing to telling teams apart and counts close to zero. An opponent that
some good teams beat and other good teams lose to counts a lot. The score is still a win rate;
only the weights change.

**What that changes in practice.** Fewer opponents matter, and they are the tough ones. A team
that piles up wins against many common, similar opponents scores well today and drops under Nash.
A team that handles the hard opponents moves up even if its overall win rate against the whole
pool is lower. The appeal is that it stops rewarding "beats the crowd" and rewards "beats what is
hard to beat" — but that is exactly what the drop reason below rejects.

**Worked example** (real data: run control-s1, generation 7, 16 teams vs 75 opponents). The
opponent Vigoroth / Charjabug / Forretress (Shadow) counts 2.1% today but 0.1% under Nash — not
telling teams apart. Corviknight (Shadow) / Stunfisk / Ninetales counts 1.1% today but 12.4% under
Nash — one of the hard ones. Altaria / Sableye / Guzzlord wins 50% vs the Corviknight core and 25%
vs the Vigoroth core, so it is #12 today but #1 under Nash. Empoleon / Snorlax / Electrode
(Hisuian) wins 0% vs the Corviknight core and 50% vs the Vigoroth core, so it is #1 today but #3
under Nash.

## Verdict: DROP

Nash averaging finds worse teams, by more than the seed-to-seed spread.

- Short runs (8 generations, population 40), 20 seeds: **-2.1 points** of team quality vs control
  (control 58.7%, Nash 56.7%), ahead in 8 of 20. 95% range: **-3.8 to -0.3**. Battles per run 5629
  vs 5789 (1.03x); wall time per run 154s vs 165s (**1.08x**).
- Longer runs (16 generations, population 80), 10 seeds: **-2.9 points** (control 61.9%, Nash
  59.0%), ahead in 3 of 10, 95% range **-6.1 to +0.3**; wall time 1.06x. Not pooled with the short
  runs — reads unclear on its own (too few seeds) but consistent with the short-run drop.

Quality = mean unweighted win rate (both seats) of each run's top-5 finalists against 60 fresh
held-out meta teams neither arm's search fought. Same seeds both arms.

**Stop rule** (fixed before the extra seeds ran, not tuned afterwards): after every batch of 10
seeds (10, 20, ... up to 100), take the 95% range of the paired quality difference (Nash minus
control, Student t). KEEP if the whole range is above 0. DROP if it is entirely below 0, or if
there is no gain and Nash takes more than 20% longer. NO MEANINGFUL DIFFERENCE (counts as drop) if
the whole range lies inside -1 to +1 point. Otherwise add another batch. Cap: 100 seeds or 9 hours.
Stopped at 20 seeds (first batch check with a clear answer). Total wall time for the round: 3.94h
of the 9.00h budget.

## The user's reason for dropping it

> I do truly want to know how strong a team is vs the crowd; actual players play random teams
> sometimes and every win counts the same, so it doesn't matter how well I do vs the strong teams.
> Only how I do overall.

Nash averaging's whole point is to stop counting wins against opponents that are easy or
redundant, in favor of only the opponents that separate strong teams from weak ones. That is the
opposite of "every win counts the same" — it also explains, independently of the A/B numbers,
why this design doesn't fit what the tool is for. This reasoning carries over directly to any
other opponent-reweighting idea (see idea #5 on the [Research](Research) page).

## Per-seed detail

### Short runs (8 gen, pop 40)

| seed | control battles | Nash battles | control secs | Nash secs | control held-out | Nash held-out | control top1 | Nash top1 |
|---|---|---|---|---|---|---|---|---|
| s1 | 5272 | 5476 | 132 | 139 | 57.7% | 52.1% | 55.0% | 47.9% |
| s2 | 5754 | 5720 | 136 | 152 | 57.4% | 60.2% | 56.3% | 53.3% |
| s3 | 5572 | 5952 | 153 | 170 | 55.7% | 59.7% | 60.8% | 58.8% |
| s4 | 5586 | 6038 | 165 | 170 | 61.2% | 61.6% | 66.7% | 62.5% |
| s5 | 5814 | 5822 | 160 | 176 | 57.2% | 58.8% | 49.2% | 59.2% |
| s6 | 5798 | 5878 | 171 | 172 | 61.2% | 57.3% | 62.9% | 65.0% |
| s7 | 5800 | 5812 | 165 | 189 | 59.4% | 52.2% | 60.4% | 67.1% |
| s8 | 5542 | 5636 | 154 | 176 | 57.0% | 55.3% | 67.5% | 65.8% |
| s9 | 5662 | 5780 | 175 | 194 | 57.8% | 55.2% | 55.0% | 55.0% |
| s10 | 5678 | 5704 | 195 | 176 | 59.5% | 60.8% | 70.8% | 67.1% |
| s11 | 5814 | 5906 | 141 | 146 | 60.0% | 58.8% | 65.8% | 65.8% |
| s12 | 5808 | 5984 | 149 | 164 | 58.2% | 58.3% | 63.7% | 70.8% |
| s13 | 5792 | 5906 | 150 | 154 | 58.2% | 56.3% | 63.3% | 60.0% |
| s14 | 5476 | 5660 | 140 | 144 | 61.8% | 59.5% | 55.8% | 66.7% |
| s15 | 5602 | 5854 | 143 | 173 | 58.0% | 50.6% | 63.3% | 52.1% |
| s16 | 5846 | 6030 | 152 | 166 | 60.8% | 51.1% | 62.9% | 56.7% |
| s17 | 5272 | 5568 | 141 | 155 | 56.1% | 58.1% | 64.6% | 56.7% |
| s18 | 5470 | 5950 | 143 | 172 | 56.8% | 51.8% | 56.7% | 49.2% |
| s19 | 5440 | 5578 | 157 | 155 | 60.1% | 60.8% | 60.8% | 58.8% |
| s20 | 5586 | 5526 | 151 | 161 | 61.0% | 55.5% | 66.3% | 62.9% |

### Longer runs (16 gen, pop 80)

| seed | control battles | Nash battles | control secs | Nash secs | control held-out | Nash held-out | control top1 | Nash top1 |
|---|---|---|---|---|---|---|---|---|
| s1 | 20120 | 20838 | 480 | 496 | 59.7% | 53.7% | 67.1% | 57.5% |
| s2 | 20704 | 21694 | 477 | 491 | 67.0% | 62.3% | 72.9% | 57.1% |
| s3 | 19860 | 20998 | 438 | 459 | 61.3% | 53.8% | 56.7% | 48.3% |
| s4 | 20382 | 21504 | 485 | 598 | 59.1% | 61.0% | 66.7% | 70.4% |
| s5 | 20464 | 21198 | 475 | 580 | 61.6% | 59.7% | 60.4% | 60.8% |
| s6 | 20520 | 20788 | 598 | 560 | 63.8% | 61.7% | 73.3% | 54.2% |
| s7 | 20452 | 21288 | 518 | 519 | 64.0% | 58.7% | 67.1% | 55.8% |
| s8 | 20154 | 21080 | 477 | 490 | 55.5% | 59.0% | 60.8% | 56.3% |
| s9 | 20538 | 20992 | 492 | 492 | 58.8% | 61.7% | 63.3% | 64.2% |
| s10 | 20496 | 21176 | 476 | 490 | 67.9% | 58.4% | 68.8% | 61.7% |

## Diagnostic

Offline diagnostic (how Nash ranks teams differently, same worked example above expanded):
findings preserved from `out/nash-diagnostic/report.html` (local, gitignored, not in this repo).

## Rerun (on `experiments/nash-averaging`, not merged to main)

```
bash scripts/setup.sh
node scripts/nash-overnight.mjs   # unattended driver: long runs, then short seeds under the stop rule; rerun to resume
node scripts/compare-search.mjs run --dir out/nash-ab --arms base,nash --seeds s1..s20 --top 5 --heldout 60
node scripts/compare-search.mjs run --dir out/nash-ab --arms baseL,nashL --seeds s1..s10 --top 5 --heldout 60
node scripts/compare-search.mjs report --dir out/nash-ab   # from saved results: same numbers
```

Short cell (control): `node scripts/evolve.mjs out/nash-ab/meta-collection-1500.csv --seed <seed> --meta-mode --no-evolutions --curated-ratio 0 --pool 100 --opponent-meta-pool 100 --generations 8 --population 40 --opponents-per-gen 30 --elites 8 --final-archive 10 --final-fresh 10 --threads 8 --halving-rounds 3 --out-dir out/nash-ab/base-<seed> --force-fresh`; add `--nash-averaging` for the Nash arm. Long cells: same with `--generations 16 --population 80` (arms baseL/nashL).
