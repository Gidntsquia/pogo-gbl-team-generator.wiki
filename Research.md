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
| 3 | Hoeffding Races (per-team confidence-interval early stop) | **Tried, KEEP result PENDING RE-A/B (experimental, off by default)** — `--hoeffding-races`, same insertion point as Sequential Halving, replaces it when on. Prior 60-seed result: +1.1 pt held-out quality over Halving (58.4% -> 59.5%, range +0.1..+2.0), at 170% of its battles / 165% of its wall time; a no-pruning arm (10 seeds) showed it costing about what no pruning at all costs, scoring higher (59.9% vs 58.5%). Round-3 diagnosis: real probe runs found the switch cuts **zero** teams at the default settings (chunk=10, keep=0.5, confidence=0.95) — the cull-line confidence interval stays too wide (±0.40 at n=10, still ±0.21-0.30 by n=20-43) to ever separate mid-pack teams, which is why its cost matched no-pruning's. Also found and fixed a real bug (`zFor()` in `src/evolve/hoeffding.js`, the confidence→z-score conversion, fell back to the widest interval for every confidence below 0.9); the fix doesn't change the 0.95-confidence result but a probe at confidence 0.5 on the fixed code does cut real battles (13/40 teams, 230 battles, one generation) — that setting has never been A/B'd. Halving stays the default for speed. Full numbers and cut diagnosis: `out/hoeffding-ab.md` in the repo (experiment branch `experiments/hoeffding-races`) |
| 4 | MAP-Elites archive | Not built — diversity, not speed or team quality; needs chosen descriptors |
| 5 | Coevolution evaluation methods / informativeness weights (weight each opponent by how much it separates candidates) | **Tried, DROPPED (no meaningful difference)** — see [Informativeness Weights](Informativeness-Weights): -0.03 pt over 40 seeds (range -0.9..+0.9), not shipped |
| 6 | PSRO / alpha-Rank | Not built — needs a full payoff table per generation and a solver; the larger change |
| 7 | Spinning-top games | Not built — descriptive analysis only, no in-app change |
| 8 | Prioritised fictitious self-play | Not built — changes fitness away from meta win rate, against `docs/fitness-symmetry.md` |
| 9 | Hyperband | Not built — a bracketed variant of Sequential Halving; only worth it if halving shows first-slice noise hurting |
| 10 | Novelty search | Not built — diversity bonus that competes with the existing core-rivalry penalty |
| 11 | Surrogate models | Not built — general overview, no evidence for discrete co-evolving targets |
| 12 | VGC-Bench | Not built — doubles with hidden information; does not transfer to GBL 3v3 |
| 13 | Pokemon AI at rank 33 | Not built — nothing measurable to build |
| 14 | POET | Not built — would starve the pool of real meta threats |

Speed-only ideas (from `out/speed-report.md`, not part of the numbered 14): more threads (already
default), larger scenario memo (measured, no wall-clock gain for 5x memory — dropped), persisted
battle cache (only helps reruns of identical builds/seeds, not new searches — not built), cheaper
final pass (already tunable via `--elites`/`--final-archive`/`--final-fresh` — no new code needed),
forking pvpoke hot paths (forbidden — vendor is read-only), lower population/opponents (existing
flags; halving is the adaptive version of this).

## Idea #5: informativeness weights

Tried and dropped — full writeup, verdict, stop rule, and per-seed detail on the
[Informativeness Weights](Informativeness-Weights) page.
