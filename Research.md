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
| 3 | Hoeffding Races (per-team confidence-interval early stop) | **Tried, KEPT (experimental, off by default)** — `--hoeffding-races`, same insertion point as Sequential Halving, replaces it when on. 60 seeds: +1.1 pt held-out quality over Halving (58.4% -> 59.5%, range +0.1..+2.0), at 170% of its battles / 165% of its wall time. A no-pruning arm (10 seeds) shows Hoeffding Races costs about what running no pruning at all costs, but scores higher (59.9% vs 58.5%) — Halving stays the default for speed; Hoeffding Races is a slower, higher-quality option. Full numbers: `out/hoeffding-ab.md` in the repo (experiment branch `experiments/hoeffding-races`) |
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
