# Hoeffding Races (research idea #3) — about equal to Halving, kept as an off-by-default alternative

## What is this, and how is it different from Sequential Halving?

Both ideas do the same job: every generation, each candidate team battles a pool of opponent teams, and most of those battles are spent on teams that are going to lose anyway. Both stop spending battles on weak teams early.

**Sequential Halving** (the default, see [Evolutionary Team Search](Evolutionary-Team-Search)) uses a fixed schedule. Opponents are revealed in 3 growing slices, and after each slice the weaker half of the teams is dropped, no matter how close they are.

**Hoeffding Races** uses an adaptive schedule. Opponents are revealed in fixed chunks of 10 (`--hoeffding-chunk`). After each chunk, every team gets a win-rate confidence interval (Wilson score) from the battles it has fought so far. The team sitting at the median rank is the "cull line". A team is dropped only when even the top of its interval is below the bottom of the cull line's interval. Clear losers go early; close teams keep fighting. When it is on, it replaces Halving for the run.

## Verdict: about equal — kept on main as an alternative, Halving stays the default

Hoeffding Races is on `main` and supported, but **off by default**. Halving stays the default because it does the same job and is simpler: a fixed schedule with one number, no interval math.

Round-4 numbers (10 seeds, same seeds for both arms, at `--hoeffding-confidence 0.1`):

| | Halving R=3 | Hoeffding 0.1 |
|---|---|---|
| battles per run | 5646 | 5464 (0.97x) |
| time per run | 135 s | 134 s |
| held-out quality | 58.4% | 57.8% |

Quality difference: **-0.57 points**, 95% range **-3.6 to +2.4** (Hoeffding was ahead on 5 of 10 seeds). The range straddles zero, so quality is about equal, and the cost is the same. There is nothing to gain by switching.

![Hoeffding vs Halving: battles per run, and quality difference with its 95% range](hoeffding-bottom-line.svg)

*Left: Hoeffding's battles per run relative to Halving (Halving = 1.00). Right: its quality difference from Halving (dot) with the 95% range (line).*

Quality = mean win rate (both seats) of each run's top 5 finalists against 60 fresh meta teams neither search fought.

## The round-3 finding: the old default (0.95) cut almost nothing

The first A/B ran the flag's original default, `--hoeffding-confidence 0.95`, over 60 seeds and made Hoeffding look pointless. It was not a fair test. At 0.95 the interval around a team's win rate is about ±0.40 after 10 battles and ±0.30 after 20, far wider than the real gaps between mid-pack teams, so **zero teams were cut** (generation 0: 40 teams, 0 cut, 0 battles skipped) and the arm fought 9581 battles per run against Halving's 5632 (1.70x). That was a setting issue, not a bug. (A separate bug in the confidence-to-z-score mapping, `zFor()`, was fixed the same round; it only affected values below 0.9.)

## The setting probe

Lower confidence means narrower intervals and earlier cuts. One short probe (1 seed, 8 generations) per value, against Halving on the same seed (5272 battles):

| confidence | battles | ratio to Halving |
|---|---|---|
| (Halving) | 5272 | 1.00 |
| 0.1 | 5398 | 1.02 |
| 0.2 | 6246 | 1.18 |
| 0.3 | 6126 | 1.16 |
| 0.5 | 8058 | 1.53 |
| 0.6 | 8572 | 1.63 |
| 0.7 | 8696 | 1.65 |
| 0.8 | 9404 | 1.78 |

Only 0.1 lands near Halving's cost, so **0.1 is now the default** when `--hoeffding-races` is on. At 0.1 it does cut hard (15–32 alive teams per generation) but still ends at Halving's battle count.

## How to turn it on

```
node scripts/evolve.mjs my.csv --hoeffding-races                  # confidence 0.1
node scripts/evolve.mjs my.csv --hoeffding-races --hoeffding-confidence 0.2
```

- `--hoeffding-races` replaces Halving for the run; `--halving-rounds` is ignored. `--no-hoeffding-races` says "off" explicitly.
- `--hoeffding-chunk N` (default 10), `--hoeffding-keep F` (cull-line rank as a fraction, default 0.5), `--hoeffding-confidence F` (any value between 0 and 1, default 0.1).
- These are part of the run config: a run must be resumed with the same values. A checkpoint made under the old 0.95 default refuses to resume at 0.1 and the error names `hoeffdingConfidence`; pass `--hoeffding-confidence 0.95` to resume it.

## Stop rule

Fixed before the extra seeds ran, not tuned afterwards. After every batch of 10 seeds (up to 100), take the 95% range of the paired quality difference (idea minus control) and the battle ratio. KEEP if quality is better beyond seed spread, or if it is at least 20% cheaper with the quality-loss bound no worse than -3 points. DROP if quality is worse beyond the seed spread, or there is no clear saving and no quality gain. NO MEANINGFUL DIFFERENCE (counts as drop) if quality is within ±1 point and battles are under 5% fewer. The round-4 result fired at 10 seeds: 95% range -3.6 to +2.4, battle ratio 0.97, so no saving and no gain.

## Rerun

```
bash scripts/setup.sh
node scripts/hoeffding-overnight.mjs --dir out/hoeffding-ab-cut
node scripts/compare-search.mjs report --dir out/hoeffding-ab-cut
```
