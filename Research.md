# Research: co-evolutionary search ideas

Fourteen ideas surveyed from the coevolution/multi-armed-bandit literature for speeding up or
improving `scripts/evolve.mjs`'s search (full survey: `out/research-report.md`, local/gitignored).
Each got a verdict: built and kept, tried and dropped, or not built with a one-line reason. Two
ideas were actually implemented and A/B tested on a dedicated experiment branch, same shape both
times — switch off by default, byte-identical when off, A/B against the current default, user
judged the result from a picture.

| # | idea | verdict |
|---|---|---|
| 1 | Sequential Halving (bandit-style early cutoff of weak candidates) | **Shipped, on by default** (`--halving-rounds`, R=3) |
| 2 | Nash averaging (opponent weights from a maximin mixture) | **Tried, DROPPED** — see [Nash Averaging](Nash-Averaging): -2.1 pt short (20 seeds, range -3.8..-0.3), -2.9 pt long (10 seeds, range -6.1..+0.3) |
| 3 | Hoeffding Races (per-team confidence-interval early stop) | **About equal to Halving — kept on main as an off-by-default alternative; Halving stays the default** — `--hoeffding-races` (confidence default 0.1). At 0.1 it fights 5464 vs Halving's 5646 battles per run (0.97x) and scores -0.57 pt held-out quality (95% range -3.6..+2.4, 10 seeds). The earlier 0.95 default cut almost no teams. Details: [Hoeffding Races](Hoeffding-Races) |
| 4 | MAP-Elites archive | Not built — diversity, not speed or team quality; needs chosen descriptors |
| 5 | Coevolution evaluation methods / informativeness weights (weight each opponent by how much it separates candidates) | **Tried, DROPPED (no meaningful difference)** — see [Informativeness Weights](Informativeness-Weights): -0.03 pt over 40 seeds (range -0.9..+0.9), not shipped |
| 6 | PSRO / alpha-Rank | Not built — needs a full payoff table per generation and a solver; the larger change |
| 7 | Spinning-top games | Not built — descriptive analysis only, no in-app change |
| 8 | Prioritised fictitious self-play | Not built — changes fitness away from meta win rate, against the symmetry rule that both GA sides optimize the same fitness |
| 9 | Hyperband | **Tried, DROPPED** — see [Hyperband](Hyperband): 133% of Halving's battles, held-out +0.7 pt (95% range -0.6 to +2.0), 28 seeds. Simplified variant (groups share rounds) |
| 10 | Novelty search | Not built — diversity bonus that competes with the existing core-rivalry penalty |
| 11 | Surrogate models | Not built — general overview, no evidence for discrete co-evolving targets |
| 12 | VGC-Bench | Not built — doubles with hidden information; does not transfer to GBL 3v3 |
| 13 | Pokemon AI at rank 33 | Not built — nothing measurable to build |
| 14 | POET | Not built — would starve the pool of real meta threats |
| 15 | Sampled combats (each candidate fights a random 1/K of the opponents) | **Tried on `experiments/sampled-combats`, one arm KEEP, three DROP** (18 seeds, cost within 10% of Halving R=3, held-out quality vs control 58.6%): 1/2 + Halving **KEEP** +1.6 pt (95% range +0.1..+3.1, 0.93x battles); 1/2, no Halving DROP +0.4 (-1.6..+2.5, 0.95x); 1/4, no Halving DROP -0.3 (-2.6..+2.0, 0.92x); 1/4 + Halving DROP -1.4 (-3.4..+0.6, 0.94x). Off by default, not merged. **Round 2 (fixed-K, `--sampled-opponents K`, 5 seeds, 2026-09-24):** each candidate fights K opponents whatever the pool sizes. Equal cost (K=10, 56 x 300, 1.05x battles) DROP -3.4 pt (-8.0..+1.2); K=50 200x50 DROP +0.7 (-3.4..+4.7, 8.2x); K=50 200x500 KEEP +4.4 (+1.0..+7.9, 13.4x); K=50 40x500 DROP -3.5 (-6.4..-0.7, 2.7x); K=50 320x500 KEEP +2.7 (+0.9..+4.5, 21.4x). More candidates (40->320) YES +6.2; more opponents (50->500) can't tell +3.8 (-1.8..+9.4). Gains only at 13-21x the battles; nothing beats control at equal cost. **Round 3 (2026-09-25):** round 2 was not thread-independent (scenario memo replayed sims for form-changing mons, so `--threads 8` and `--threads 1` diverged from gen1); fixed, and 8- vs 1-thread runs now match in every checkpoint and finalist. Opponent sweep rerun on the fixed code, 8 seeds (8.74 h): 50 -> 500 opponents **CAN'T TELL**, -1.1 pt (-4.2..+2.0, width 6.2 vs 11.2); round 2's +3.8 did not hold up. The k10eq, 40- and 320-candidate arms are still 5-seed pre-fix results. **Round 4 (2026-09-25):** sweep continued to 21 seeds (9.54 h on new cells, band widened to +-2): 50 -> 500 opponents **NO**, -0.03 pt (-1.93..+1.87, inside +-2); 500 opponents do not beat 50 on held-out quality, so 13x the battles buys nothing there. |

Speed-only ideas (from `out/speed-report.md`, not part of the numbered 14): more threads (already
default), larger scenario memo (measured, no wall-clock gain for 5x memory — dropped), persisted
battle cache (only helps reruns of identical builds/seeds, not new searches — not built), cheaper
final pass (already tunable via `--elites`/`--final-archive`/`--final-fresh` — no new code needed),
forking pvpoke hot paths (forbidden — vendor is read-only), lower population/opponents (existing
flags; halving is the adaptive version of this).

## Idea #5: informativeness weights

Tried and dropped — full writeup, verdict, stop rule, and per-seed detail on the
[Informativeness Weights](Informativeness-Weights) page.

## Season-28 ladder optimisation

Studies run against the 1000-team Season 28 ladder set (Oct 23 to Nov 2). Each page has the question, what was run, the result with 90 % ranges, and a verdict.

| study | question | verdict | headline number | page |
|---|---|---|---|---|
| Held-out set | Can runs be scored on real ladder teams? | Accepted | 1000 teams, weight 1166, r_full 0.70 (interim) | [Ladder Held-Out Set](Ladder-Held-Out-Set) |
| Recipe descent | Does a tuned recipe beat standard? | Inconclusive, standard kept | +0.16 pt, [-1.63, +2.17], 16 pairs | [Ladder Recipe Descent](Ladder-Recipe-Descent) |
| Noise and compute | How noisy are runs; do longer runs help? | Knob tuning closed | bank top-1 sd 2.71 (n 29); gen2x +1.57, [-0.71, +3.62] | [Noise and Compute](Noise-and-Compute) |
| Noise methods | Can the pick be made steadier? | Best of 8 not adopted | +1.36, [-0.34, +2.28], n 36 | [Noise Methods](Noise-Methods) |
| Fitness crux | Does in-run fitness track the ladder? | Weakly; knobs open | r 0.24; oracle 64.59 vs 58.41 | [Fitness Ladder Crux](Fitness-Ladder-Crux) |
