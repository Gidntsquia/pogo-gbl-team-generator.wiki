# Hyperband (research idea #9) — tried and DROPPED

## What it was

Every generation, each candidate team battles a pool of opponent teams. **Sequential Halving** (the default, see [Evolutionary Team Search](Evolutionary-Team-Search)) shows every team the same small first slice of the pool (a quarter of the opponents), drops the weaker half, shows the survivors half the pool, drops half again, and the last survivors fight everyone. The worry: a quarter of the pool is a noisy sample, so a good team can be dropped on bad luck before it is tested properly.

**Hyperband** hedges against that. It split the teams into three groups that *enter* the same halving at different points: one group starts on the small first slice (like Halving), one starts on the half-pool slice (skipping the noisy first cut), and one fights the whole pool with no early cut. With 40 teams the split was 16 / 12 / 12. In every round all teams still alive fought that round's same slice, so cuts compared like with like. This was a simplified Hyperband: the textbook version cuts within each group separately; here the groups shared rounds. It was built as an off-by-default `--hyperband` flag on branch `experiments/hyperband`.

## Verdict: DROP

It fought more battles and found no clearly better teams.

| | Halving R=3 | Hyperband |
|---|---|---|
| battles per run | 5621 | 7456 (1.33x) |
| time per run | 197 s | 242 s (1.24x) |
| held-out quality | 58.7% | 59.4% |

Quality difference **+0.7 points**, 95% range **-0.6 to +2.0** over **28 seeds** (same seeds for both arms; Hyperband ahead on 17 of 28). The range straddles zero, so there is no evidence Halving's small first slice was hurting, and the cost is 133% of Halving's.

![Hyperband vs Halving: battles per run, and quality difference with its 95% range](hyperband-bottom-line.svg)

*Left: Hyperband's battles per run relative to Halving (Halving = 1.00). Right: its held-out quality difference from Halving (dot) with the 95% range (line).*

Quality = mean win rate (both seats) of each run's top 5 finalists against 60 fresh meta teams neither search fought. Test cell: 40 teams, 30 opponents per generation, 8 generations, meta mode.

## Why it was dropped

The user agreed with the verdict: it costs a third more battles for a gain that cannot be told apart from zero. Halving stays the default.

## Stop rule

Fixed before any seed ran, not tuned afterwards (same shape as the Nash and informativeness rounds, plus a cost guard). After every batch of 10 seeds (up to 100), take the 95% range of the paired quality difference (Hyperband minus Halving) and the battle ratio. KEEP if the whole range is above 0. DROP if it is below 0. NO MEANINGFUL DIFFERENCE (counts as drop) if it is inside ±1 point. DROP if the mean gain is at most +0.5 point and Hyperband fights more than 20% more battles. Otherwise add a batch. At 100 seeds, or when the 4-hour compute budget cannot fit another seed pair, plain reading: KEEP only if the mean gain is at least +1 point.

| seeds | mean diff (pts) | 95% range | battle ratio | reading |
|---|---|---|---|---|
| 10 | +1.7 | -0.6 to +3.9 | 1.33 | unclear |
| 20 | +0.5 | -0.9 to +1.9 | 1.32 | unclear |
| 28 | +0.7 | -0.6 to +2.0 | 1.33 | budget ended (3.91 of 4.00 h) → plain reading: DROP |

## Rerun

The branch `experiments/hyperband` was deleted after this page was written; the code is not on `main` or on origin. Short-cell control command used, for reference:

```
node scripts/evolve.mjs <collection.csv> --seed <s> --meta-mode --no-evolutions --curated-ratio 0 \
  --pool 100 --opponent-meta-pool 100 --generations 8 --population 40 --opponents-per-gen 30 \
  --elites 8 --final-archive 10 --final-fresh 10 --threads 8 --halving-rounds 3 --force-fresh
```
