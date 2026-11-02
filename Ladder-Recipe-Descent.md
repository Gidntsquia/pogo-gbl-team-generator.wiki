# Ladder Recipe Descent

Whether any setting of the evolve search beats `recipes/standard.json` on the Season 28 ladder set.

## Question

Can the sim values (opponents per generation, curated ratio, mutation, weights and so on) be tuned to raise the win rate against the weighted ladder set? The ask (Oct 29): optimise all sim values by a gradient-descent-like method, only on factors that screen as significant, with top-1 as the objective and top-5 as the tie-break.

## What was run

- Rescreen: 169 earlier evolve cells re-scored on the ladder set (0 new evolve runs). Effects of 27 factors come from 112 Plackett-Burman cells (56 patterns, seeds sw1 and sw2). Two dummy factors were included as a noise gauge.
- Paired-seed descent (`src/sweep/descent.js`): move one significant factor half its design range toward its better end on two seeds, accept if top-1 improves and either top-5 improves or the gain beats the half-width. Five steps ran (`descent.jsonl`).
- Race: the best-ladder recipe against `recipes/standard.json` on paired seeds r1, r2 and so on, stopping when the paired 90 % range excludes 0 or sits inside +-1 pt.
- Split-half: the race difference recomputed on three seeded 50/50 splits of the ladder set.

## Result

- Rescreen effects are all within 1.05 pt with ranges of about +-0.9 pt. Only curated-ratio had a 90 % range excluding 0 (-1.05 pt, [-1.89, -0.22]). Two more factors entered by the fallback rule: mutation-floor-start (+0.78) and consistency-weight (-0.81). Dummy factors scored 0.01 and -0.60 pt.
- Descent: curated-ratio 0.66 to 0.33 rejected (-0.22 pt); consistency-weight 0.2 to 0.1 accepted (+3.81 pt on two seeds, half-width 3.32); mutation-floor-start 0.15 to 0.26 rejected (-3.86 pt).
- Race, 16 pairs: mean +0.16 pt, 90 % range [-1.63, +2.17], verdict inconclusive. Best race cell race-best-r4 reached 63.91 %.
- Split-half: full difference +0.19; the sign did not hold on all six halves.
- Power: the paired top-1 sd is 4.34 pt, so a 1-pt difference needs about 117 pairs, roughly 41 GPU hours at 21 min per pair.

Factor effects, high minus low, top-1 weighted win % (pt):

| factor | effect | 90 % range | significant |
|---|---|---|---|
| opponents-per-gen | 0.37 | [-0.49, 1.25] | no |
| population-final-ratio | 0.49 | [-0.39, 1.36] | no |
| halving-rounds | -0.76 | [-1.64, 0.10] | no |
| elites | 0.04 | [-0.79, 0.92] | no |
| curated-ratio | -1.05 | [-1.89, -0.22] | YES |
| opponent-meta-pool | -0.20 | [-1.05, 0.70] | no |
| archetype-beta | 0.55 | [-0.32, 1.44] | no |
| opponent-strength-gamma | -0.61 | [-1.52, 0.23] | no |
| similar-rivalry | -0.70 | [-1.58, 0.14] | no |
| similar-floor | -0.49 | [-1.40, 0.35] | no |
| mutation-floor-start | 0.78 | [-0.11, 1.60] | fallback |
| mutation-ceil-start | 0.63 | [-0.21, 1.52] | no |
| snowball-weight | 0.11 | [-0.76, 0.96] | no |
| closer-weight | 0.40 | [-0.46, 1.25] | no |
| consistency-weight | -0.81 | [-1.66, 0.08] | fallback |
| shared-weakness-weight | -0.26 | [-1.08, 0.62] | no |
| core-rivalry | -0.30 | [-1.16, 0.60] | no |
| population | 0.34 | [-0.54, 1.20] | no |
| generations | -0.10 | [-0.99, 0.75] | no |
| pool | -0.61 | [-1.48, 0.23] | no |
| death-rate | 0.60 | [-0.26, 1.51] | no |
| immigrant-fraction | -0.57 | [-1.46, 0.27] | no |
| final-archive | 0.22 | [-0.66, 1.14] | no |
| final-fresh | -0.24 | [-1.12, 0.66] | no |
| halving-keep | 0.52 | [-0.34, 1.40] | no |
| dummy-1 | 0.01 | [-0.86, 0.85] | dummy |
| dummy-2 | -0.60 | [-1.47, 0.25] | dummy |

## Verdict

No setting was shown to beat the standard recipe. `recipes/standard.json` stays; the proposed `best-ladder.json` (consistency-weight 0.1) was not adopted. The follow-up question became noise, see [Noise and Compute](Noise-and-Compute).

## Where the data lives

`out/ladder-opt-s28/`: `rescreen.md`, `descent.jsonl`, `race.json`, `splithalf.json`, `power.json`, `best-ladder.json`, `top-teams.md`. Archive PLAN/EVAL: 2026-10-29 s28-r1 and s28-r2-optimize-evolve-recipe.
