# Informativeness weights (research idea #5) — tried and dropped

## What is this, and how is it different from today?

**How today's ranking scores a team.** Every generation, each candidate team battles a pool of
opponent teams, and its score is its win rate against that pool. Not every opponent counts the
same: teams built around the same two Pokémon share one vote (`archetypeWeights` in
`src/meta/archetypes.js`, so a crowd of near-copies cannot dominate), and stronger opponents count
a bit more (`--opponent-strength-gamma`).

**How informativeness weights score a team.** `--informativeness-weights` adds a third factor:
each opponent is also weighted by how much it *separates* this generation's candidates — the
spread (variance) of candidate win rates against it. An opponent every candidate beats, or every
candidate loses to, tells the search nothing about which candidates are better, so it counts for
almost nothing (floored, never fully zero). An opponent some good teams beat and others lose to
counts a lot. Computed fresh every generation only, not carried across generations, to avoid the
research report's circularity risk (informativeness measured against the very candidates it
weights).

**What that changes in practice.** Fewer opponents drive the score, and they are the ones that
currently split the field. A team that racks up wins against many common, easy-to-beat opponents
scores the same as today under the raw archetype weights, but those easy opponents contribute
almost nothing once informativeness is applied — so a team that only wins against non-separating
opponents can score noticeably lower, and a team that wins the close, split-decision matchups
scores relatively higher.

**Does this fit "I want overall strength vs the crowd, every win counts the same"?** No, not
fully — and that is worth saying plainly before any number below. This is close in spirit to Nash
averaging (research idea #2, tried and DROPPED for the same reason — see [Nash
Averaging](Nash-Averaging)): both stop counting a win against an opponent that separates nobody as
being worth as much as a win against one that separates everybody. The user's stated reason for
dropping Nash averaging applies here too: real GBL opponents are not selected for how much they
separate strong teams from weak ones, and a player who beats the easy, common opponents every time
is still winning those real matches. Weighting those wins down changes what "overall" means.

## Verdict: NO MEANINGFUL DIFFERENCE (drop)

Any difference is smaller than 1 point of win rate either way, not worth the extra cost, so this
counts as drop. Informativeness weights scored -0.03 points of team quality against the control
over 40 short seeds (control 58.3%, idea 58.3%); it was ahead in 20 of 40. 95% range: -0.9 to +0.9
points. It costs 103% of the control's run time.

Quality = mean unweighted win rate (both seats) of each run's top-5 finalists against 60 fresh
held-out meta teams neither arm's search fought. Same seeds both arms.

**Stop rule** (fixed before the extra seeds ran, not tuned afterwards, same shape as the Nash
round): after every batch of 10 seeds (10, 20, ... up to 100), take the 95% range of the paired
quality difference (idea minus control, Student t). KEEP if the whole range is above 0. DROP if it
is entirely below 0, or if there is no gain and the idea takes more than 20% longer. NO MEANINGFUL
DIFFERENCE (counts as drop) if the whole range lies inside -1 to +1 point. Otherwise add another
batch. Cap: 100 seeds or 8 hours; at cap, state a plain keep/drop reading rather than leaving it
unclear.

Stopped at 40 seeds (first batch check with a clear answer), across two rounds: 37 seeds first
(UNCLEAR at the time), then 3 more seeds under the 8h overnight budget until the rule resolved.
Total wall time for the round: 4.25h of the 8.00h budget.

Checks after each batch:

| seeds | mean difference (pts) | 95% range (pts) | reading |
|---|---|---|---|
| 10 | +0.1 | -2.3 to +2.4 | unclear |
| 20 | -0.6 | -1.9 to +0.8 | unclear |
| 30 | -0.2 | -1.2 to +0.9 | unclear |
| 40 | -0.0 | -0.9 to +0.9 | no meaningful difference |

Averages over all 40 seeds: control 58.3%, idea 58.3%, difference -0.03 points; battles per run
5617 vs 5663 (ratio 1.01); wall time per run 162s vs 167s (ratio 103%).

## The user's reason for dropping

> I do truly want to know how strong a team is vs the crowd; actual players play random teams
> sometimes and every win counts the same, so it doesn't matter how well I do vs the strong teams.
> Only how I do overall.

Same reason that dropped Nash averaging (#2) — see [Nash Averaging](Nash-Averaging). Informativeness
weights would need a clear quality gain to justify that conceptual mismatch, and the A/B found none.

## Per-seed detail

### Short runs (8 generations, population 40)

| seed | control battles | idea battles | control secs | idea secs | control held-out | idea held-out | control top1 | idea top1 |
|---|---|---|---|---|---|---|---|---|
| s1 | 5272 | 5560 | 128 | 152 | 57.7% | 59.5% | 55.0% | 60.4% |
| s2 | 5754 | 5618 | 152 | 156 | 57.4% | 56.9% | 56.3% | 49.6% |
| s3 | 5572 | 5788 | 155 | 159 | 55.7% | 58.8% | 60.8% | 61.7% |
| s4 | 5586 | 5778 | 177 | 199 | 61.2% | 58.0% | 66.7% | 60.0% |
| s5 | 5814 | 5656 | 180 | 176 | 57.2% | 60.2% | 49.2% | 48.8% |
| s6 | 5798 | 5730 | 162 | 203 | 61.2% | 58.0% | 62.9% | 63.3% |
| s7 | 5800 | 5582 | 167 | 182 | 59.4% | 55.3% | 60.4% | 60.4% |
| s8 | 5542 | 5606 | 154 | 148 | 57.0% | 61.7% | 67.5% | 65.8% |
| s9 | 5662 | 5570 | 143 | 170 | 57.8% | 54.5% | 55.0% | 45.8% |
| s10 | 5678 | 5774 | 186 | 155 | 59.5% | 61.9% | 70.8% | 72.9% |
| s11 | 5814 | 5554 | 156 | 156 | 60.0% | 58.3% | 65.8% | 65.8% |
| s12 | 5808 | 5710 | 174 | 180 | 58.2% | 57.3% | 63.7% | 65.8% |
| s13 | 5792 | 5654 | 189 | 176 | 58.2% | 59.4% | 63.3% | 69.2% |
| s14 | 5476 | 5532 | 183 | 186 | 61.8% | 56.2% | 55.8% | 58.3% |
| s15 | 5602 | 5716 | 168 | 177 | 58.0% | 59.0% | 63.3% | 63.3% |
| s16 | 5846 | 5888 | 179 | 175 | 60.8% | 58.8% | 62.9% | 56.3% |
| s17 | 5272 | 5500 | 162 | 198 | 56.1% | 58.9% | 64.6% | 64.6% |
| s18 | 5494 | 5740 | 167 | 167 | 56.8% | 55.2% | 56.7% | 55.8% |
| s19 | 5440 | 5526 | 157 | 160 | 60.1% | 57.4% | 60.8% | 60.8% |
| s20 | 5586 | 5714 | 172 | 171 | 61.0% | 58.3% | 66.3% | 62.5% |
| s21 | 5640 | 5558 | 152 | 156 | 56.7% | 58.8% | 70.0% | 58.8% |
| s22 | 5572 | 5960 | 155 | 166 | 63.7% | 62.2% | 63.3% | 60.0% |
| s23 | 5416 | 5584 | 159 | 166 | 58.3% | 56.6% | 55.0% | 51.7% |
| s24 | 5724 | 5640 | 153 | 152 | 62.8% | 58.2% | 70.8% | 54.6% |
| s25 | 5496 | 5794 | 152 | 163 | 55.4% | 60.8% | 55.8% | 65.0% |
| s26 | 5658 | 5572 | 167 | 166 | 60.2% | 61.7% | 70.8% | 67.1% |
| s27 | 5608 | 5584 | 164 | 152 | 58.9% | 59.5% | 62.5% | 55.4% |
| s28 | 5730 | 5752 | 140 | 151 | 56.6% | 58.3% | 61.7% | 63.3% |
| s29 | 5476 | 5702 | 159 | 164 | 53.5% | 53.3% | 55.0% | 55.0% |
| s30 | 5690 | 5660 | 152 | 154 | 54.4% | 57.7% | 55.8% | 67.5% |
| s31 | 5802 | 5898 | 172 | 158 | 59.6% | 59.8% | 56.3% | 48.3% |
| s32 | 5600 | 5468 | 175 | 170 | 61.5% | 57.3% | 65.0% | 56.7% |
| s33 | 5554 | 5570 | 155 | 166 | 58.0% | 58.2% | 56.7% | 52.9% |
| s34 | 5256 | 5422 | 159 | 171 | 58.5% | 60.0% | 50.8% | 55.0% |
| s35 | 5864 | 5840 | 171 | 178 | 55.0% | 60.0% | 55.8% | 59.2% |
| s36 | 5838 | 5902 | 190 | 186 | 50.5% | 54.8% | 46.7% | 59.6% |
| s37 | 5634 | 5584 | 151 | 144 | 57.4% | 54.9% | 58.8% | 61.7% |
| s38 | 5462 | 5408 | 136 | 163 | 58.6% | 58.3% | 68.3% | 58.8% |
| s39 | 5510 | 5658 | 171 | 142 | 58.8% | 59.7% | 53.8% | 60.4% |
| s40 | 5556 | 5770 | 154 | 176 | 59.7% | 58.0% | 62.5% | 62.5% |

### Longer runs (16 generations, population 80)

No longer runs finished; the stop rule resolved at the 40-seed short-run check before the long-run
arm started, and the round stopped there.

## Rerun (on `experiments/informativeness-weights`, deleted after this page was written)

```
bash scripts/setup.sh
node scripts/informativeness-overnight.mjs   # unattended driver: long runs, then short seeds under the stop rule; rerun to resume
node scripts/compare-search.mjs run --dir out/informativeness-ab --arms base,info --seeds s1..s40 --top 5 --heldout 60
node scripts/compare-search.mjs report --dir out/informativeness-ab   # from saved results: same numbers
```

Short cell (control): `node scripts/evolve.mjs out/informativeness-ab/meta-collection-1500.csv --seed <seed> --meta-mode --no-evolutions --curated-ratio 0 --pool 100 --opponent-meta-pool 100 --generations 8 --population 40 --opponents-per-gen 30 --elites 8 --final-archive 10 --final-fresh 10 --threads 8 --halving-rounds 3 --out-dir out/informativeness-ab/base-<seed> --force-fresh`; add `--informativeness-weights` for the idea arm. Long cells: same with `--generations 16 --population 80` (arms baseL/infoL).
