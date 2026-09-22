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
| 3 | Hoeffding Races (per-team confidence-interval early stop) | Not built — same insertion point and goal as Sequential Halving; the research report says pick one. Halving was picked (fixed schedule, no per-team statistics to tune) |
| 4 | MAP-Elites archive | Not built — diversity, not speed or team quality; needs chosen descriptors |
| 5 | Coevolution evaluation methods / informativeness weights (weight each opponent by how much it separates candidates) | **In progress** — see below |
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

The report's own words: "an opponent that every candidate beats, or that beats every candidate,
carries no information for ranking. Weight each opponent by how much it separates candidates ...
and use that in place of, or on top of, archetypeWeights." Risk it names: "informativeness is
measured against the current candidate set, so it is circular and can make weights swing between
generations."

This is close in spirit to Nash averaging (#2, dropped) — both reweight opponents by how much they
separate strong teams from weak ones, instead of the current fixed archetype/strength weights. The
same objection that killed Nash applies here in principle: the user wants overall strength vs the
crowd, where every win counts the same, not a score that stops counting wins against opponents
everyone beats or nobody beats. See the experiment writeup for the actual measured result and
whether it changes that conclusion in practice.

**In progress / branch:** `experiments/informativeness-weights` (off `main`). Report, once run:
`out/informativeness-ab.md` / `.html` (local, gitignored). This page will be updated with the
final verdict and numbers once that A/B completes.
