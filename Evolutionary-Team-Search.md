## Evolutionary team search (`scripts/evolve.mjs`)

`scripts/evolve.mjs` (usually launched through `scripts/sim.sh`) runs a seeded
**genetic algorithm**: a
population of candidate teams is repeatedly battled, the worst performers
are culled, some survivors "mutate" (one team member swapped for another),
fresh immigrant teams keep new species entering the pool, and the process
repeats until the best teams converge or a cap is hit. The idea is that
battle budget concentrates on already-good teams instead of being spread
evenly across a static sample.

```bash
node scripts/evolve.mjs fixtures/sample-pokegenie.csv --population 8 --opponents-per-gen 3 --generations 3 --seed my-seed
```

**The selection scheme, in plain words** ("locked leads" and
battle-reality fitness are both described below): every generation, every team
in the population is battled against every team in the opponent pool (which is
a population of its own — see "Both sides evolve" below). The bottom third by
win rate die. Each
*surviving* team then rolls a chance to mutate — the better a team did
relative to the rest of that generation, the more likely it mutates (from a
5% floor for the weakest survivors up to a 40% ceiling for the top) — and a
successful roll either swaps one team member for a different, meta-weighted
pick from your collection, or (about 30% of successful rolls) promotes a
bench member to lead instead. The dead slots are refilled by these mutants
plus a small floor (~10% of the population) of brand-new random "immigrant"
teams, so the population never fully closes off to new ideas. This repeats
either until the run converges or a generation/time cap is hit — the report
says which one stopped it.

Convergence is judged on each team's **mean fitness over the last 5
generations** (`--selection-trailing`; convergence uses its own 10-generation window), not on one generation's result. A single generation scores a
team against one freshly drawn opponent sample, so at 20
opponents its standard error is around 11 points — about 35× the gap that
separates rank 10 from rank 11. Ranking on raw fitness, roughly 7 of the top
10 slots turn over every generation from noise alone, and the run reads as
though it never settles. The run is called converged when two things hold for
6 generations running (`--conv-window`): none of the smoothed top 10
(`--conv-top-n`) turns over, and the elite's lead over the rest of its own
population has stopped growing. That
second condition is measured within a generation on purpose — the opponent
pool co-evolves, so a team that is genuinely improving can post a falling win
rate, and only the elite-vs-field gap is comparable across generations.

**Locked leads:** a team isn't just 3 species — it's a
*(lead, back, back)*, and which mon leads is part of what makes two teams
different individuals in the population (evolution can promote a back to
lead via the lead-rotation mutation above, same spirit as a member swap).
Every generation's fitness battle battles a team ONLY at its own declared
lead, against each opponent's own declared lead — one battle per opponent
instead of the pre-Rev-6 scheme's three, freeing up ~3x the battle budget to
spend on `--opponents-per-gen`/`--generations` instead. Opponents declare a
lead the same way candidates do: curated teams from the data file, composed
ones from pvpoke's `leads` role prior at composition time. The final elites
pass uses the same one-pairing rule (it used to spread each elite over all 3
of the opponent's possible leads) — now that every opponent has a real lead,
averaging over two leads nobody plays only adds noise.

**Fitness: `--fitness classic|battle-reality`:** by
default (`battle-reality`) a team's fitness blends its plain
locked-lead win rate with three more signals, all computed for free from the
same battles (no extra simulation): a **snowball score** (this team's own
fraction of decided lead exchanges it won this generation — how often its
lead outlasts the opponent's, independent of whether the game is ultimately
won), a **closer score** (the mean of its two back-line members' `closer`
role prior from pvpoke's own rankings — see "Role priors" on [How Scoring Works](How-Scoring-Works)),
and a **consistency score** (this team's worst-quartile per-archetype win
rate — how it does against the opponent archetypes it's *worst* against,
not its average). Real-battle measurement found winning the lead exchange is
roughly a 2.3–2.7x multiplier on win probability.

As of the 2026-09-08 fitness restructure
(`docs/plans/2026-09-08-fitness-restructure.md`) these three weights default
to 0 (`DEFAULT_FITNESS_WEIGHTS` in `scripts/evolve.mjs` — plain winRate is
the only term unless a run opts in) and are exposed as CLI flags:
`--snowball-weight`, `--closer-weight`, `--consistency-weight`. `--fitness
classic` restores the plain win-rate metric outright; both scores are
always computed and shown in the report regardless of mode, so you can see
how a team is winning, not just whether it is.

**Why turn them on at all:** raw win rate against one generation's opponent
sample rewards a team for matching up well against *this* population, which
can be a moving target the team had no say in — a strong team can look
mediocre for a generation or two just because the opponent pool that
generation happened to counter it. Snowball, closer, and consistency don't
depend on which opponents got sampled: they reward how the team's own
composition wins (lead-exchange discipline, a real closer on the back line,
not folding against its worst matchups) rather than how favorable this
generation's draw was. A team can score them well even in a generation
stacked against it, which is the point — they're a hedge against opponent-
pool noise, not a replacement for win rate.

`battle-reality` became the default on the strength of a real A/B (same
seed/collection/opponents, `--fitness classic` vs
`--fitness battle-reality`): battle-reality's
top-10 showed the exact shift the battle-reality work was built to
produce — Stunfisk (Galarian)/Azumarill's share of the top 10 teams fell
(5→2 and 7→5 team-appearances respectively) while Skarmory, absent from
classic's top 10 entirely, entered twice as a back-line closer pick, and
Medicham rose 2→5. The #1 team is the same three species in both runs, led
by a different member (Medicham under classic, Sableye under battle-reality).

**Two report metrics distinct from the fitness-blend components above** —
per elite team: a
**snowball index**, P(win the game | won the lead exchange), and a
**comeback index**, P(win the game | lost the lead exchange) — both `n/a`
when a team had zero decided exchanges of that kind to measure from (not
0%, which would imply a measured failure); and a **designated closer**, the
higher-`closer`-prior of the team's two back members specifically (not the
mean the closer score above uses). Teams are named `Lead / Back / Back` in
every report table and heading. `out/evolve-generations.json` also carries
each generation's top-10-by-fitness teams (`topTeams`) with these same
fields, so they're trackable across generations, not just in the final
elites pass.

**Both sides evolve** (`src/meta/opponentPool.js`): the opponent pool is not
re-drawn from scratch each generation — it is a *persistent population* that
culls, mutates and takes immigrants just like the candidate side, so "beat the
opponent pool" cannot collapse into "beat one fixed list of ~110 curated
teams". That collapse is exactly the overfitting this design exists to break.
The two sides run at deliberately different temperatures:

| | candidate pool (`src/teams/evolve.js`) | opponent pool (`src/meta/opponentPool.js`) |
| --- | ---: | ---: |
| culled per generation | 1/3 | 15% of the evolvable half |
| mutation rate | 5% → 40% (fitness-ramped) | 2% → 20% (fitness-ramped) |
| curated-entry mutation | — | 3% flat |
| immigrants | ~10% | ~8% of the evolvable half |

The opponent pool is a *measuring instrument*, not a search: churning it hard
would make a candidate's win rate mean something different every generation.
**Curated entries are protected** — never culled, never modified in place, and
topped back up to `--curated-ratio` of the pool every generation. They can
still throw off a mutant (at that 3% flat rate), but the mutant is a *new*
entry with `origin: 'curated-mutant'` taking a freed evolvable slot while the
real team stays in the pool untouched. That is what keeps the pool anchored to
teams actually observed on the ladder. An opponent's fitness is free: it is
`1 - (mean candidate win rate against it)`, the other side of the ledger the
generation's battles already produced.

**The schedule** (`--population-final-ratio`): the candidate population
*shrinks* over the run (to 40% of `--population` by the last generation, floor
12) while the opponent count *grows* to match, holding `population ×
opponents` — the per-generation battle grid — roughly flat. Late generations
therefore measure fewer, better teams against a much wider field, instead of
spending the same budget re-confirming that the weak teams are weak.

**The ranking number:** the report sorts on a **Score** that blends the elites
pass with recent history — `0.7 × elites-pass win% + 0.3 × mean win% over the
last 5 generations` (the last *quarter* of the run when fewer than 20
generations ran). The elites pass is the only apples-to-apples measurement, so
it carries the majority; the trailing average spans several independent
opponent pools, which is what filters out a team that merely drew a friendly
final generation. A team younger than the window ranks on the elites pass
alone. Both components are printed next to the Score in every report table.

**Battle memo cache:** identical pairings are memoized within a run, keyed on
the two teams' resolved specs and leads. pvpoke battles are deterministic, so
a cache hit returns the numbers a re-simulation would have produced — this is
a speed knob, not an accuracy trade. Hit rate is reported in the run summary.
`--no-battle-cache` re-simulates everything (an escape hatch for A/B checking
the cache itself, not a correctness setting).

**Flags** (`node scripts/evolve.mjs --help` for the full list with
defaults): `--population`, `--opponents-per-gen`, and `--generations` size
the search (battles per generation ≈ `population × opponents-per-gen`, one
battle per pairing under the locked-lead scheme above); `--seed` controls
reproducibility; `--threads` battles through the same persistent worker-pool
executor `--threads` uses elsewhere in this repo (defaults to
`max(1, cpus - 1)`); `--deadline-minutes` stops the run before starting
another generation once past budget; `--fixed-opponents` freezes the opponent
pool at its generation-0 draw (no evolution, no resizing) — the pre-arms-race
behavior, kept for A/B comparisons; `--elites` controls how many of the final
generation's top teams get the final evaluation pass (the ranking win%, safe
swap, hardest opponents);
`--population-final-ratio` sets how far the candidate population shrinks by the
last generation; `--opponent-meta-pool` caps the composed opponents' species
pool; `--no-battle-cache` disables pairing memoization; `--fitness` selects the
fitness metric (above); `--cp`, `--cup`, `--pool`, `--curated-ratio`
(default 0.66), and `--exclude` mean the same thing they do elsewhere in this
repo. `--ban a,b` is the format-wide version of `--exclude` for cup rules
("Competitor's Cup: no Mimikyu, no Cramorant"): matched by base species id (so
a shadow variant is caught too), it removes the species from candidate teams
*and* every opponent path — curated teams containing a banned species are
dropped whole, the composed-opponent species pool is filtered — and it is part
of the checkpoint fingerprint, so a resume under different bans is refused
rather than silently mixed.

**Checkpoint format:** each `out/evolve-gen<N>.json` is tagged with a
`formatVersion`. A checkpoint written under an incompatible population/
battle scheme (e.g. from before the locked-lead change above) is refused
with a clear error on resume rather than silently misread — delete the
`out/evolve-gen*.json`/`out/evolve-DONE` files under your `--out-dir`, or
pass a fresh `--out-dir`, to start over.

**Reproducibility:** the same `--seed` (with everything else held equal)
reproduces the *identical* population trajectory, generation by generation —
population sampling, opponent draws, mutation rolls, and immigrant picks are
all derived from that one seed. Change the seed and you get a different
(but still deterministic) trajectory.

**The final elites pass** fights each of the top `--elites` teams against
*every* curated team, untouched and at its declared lead, plus the strongest
teams the opponent pool evolved over the run — in practice all of them, since
the live pool holds far fewer evolvable entries than curated teams.
Both sides lead with their designated lead, one battle per pairing, so the
headline win% is a team's record against the real field.

**Output:** `out/my-teams-evolve.md` / `out/my-teams-evolve.html` (same
`--out`/`--html`/`--no-html` flags as the other CLIs) report the final
elite teams (Score, elites-pass win%, trailing win%, safe swap, hardest
opponents), a generation-by-generation summary, a species-trajectory table
(representation per generation for the top species), the final opponent pool's
composition and toughest members, and the top elite 2-species "cores".
Per-generation checkpoints (`out/evolve-gen<N>.json`) and a rolling
analytics file (`out/evolve-generations.json`) are also written — a killed
run resumes from its last completed generation automatically. All of the
analytics are **free**: they're computed by counting over data the battles
already produced, with no extra battles run to collect them.

### Sequential Halving (`--halving-rounds`, on by default at R=3)

`--halving-rounds R` (with `--halving-keep F`, default 0.5) reveals each generation's
opponents in R growing slices and drops the weaker teams after each round, so cut teams
skip most of their battles. **On by default at R=3**; `--halving-rounds 0` turns it off, and the search is then byte-identical to the old full grid. A run started before the default changed has no `halvingRounds` in its config and refuses to resume; resume it with `--halving-rounds 0` or start a new run.

Measured over 10 seeds (short runs, scored on 60 held-out opponents neither search fought):

| R | battles vs full grid | wall-clock | held-out quality | verdict |
|---|---|---|---|---|
| 3 | 0.59x | 0.63x | -0.2 pt (95% bound -1.8) | keep |
| 4 | 0.43x | 0.48x | -1.4 pt (95% bound -3.5) | unclear |

R=3 is the default. The flag is part of the run config, so pass it on every
resume. Repeat the comparison with `node scripts/compare-search.mjs run` then `report`
(writes `out/research-integration.html`).

### Nash averaging (`--nash-averaging`, EXPERIMENTAL, off by default)

Replaces the archetype x strength weights with the Nash equilibrium mix of each generation's
team-x-opponent win-rate grid (Balduzzi et al. 2018). Off by default; the search is byte-identical when off
(`--no-nash-averaging` is the explicit off). It is part of the run config: a run cannot resume with the switch flipped.
Measured over 10 seeds against the default (halving R=3), scored on 60 held-out opponents: -1.1 pt
(95% range -3.3 to +1.1), 1.07x wall-clock, verdict **unclear**. Offline diagnostic:
`node scripts/nash-diagnostic.mjs capture <run-dir>` then `report <run>` compares the two rankings on existing checkpoints.
