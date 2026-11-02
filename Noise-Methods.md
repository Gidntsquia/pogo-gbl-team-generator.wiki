# Noise Methods

Methods tried to reduce the seed-to-seed spread of the team a search hands over, and what each gained.

## Question

Can the team handed over be made steadier or better without changing the search, by picking among elites, restarting, or running longer? The asks were Oct 30 (noise), Nov 1 (noise2, held-out safe) and Nov 2 (noise3, rerun with more cells and a proxy study).

## What was run

Lettered methods, all scored on the fixed 1000-team ladder set (weight 1166, never resampled), compared with the in-run top-1 baseline:

| letter | method |
|---|---|
| (a) | elite #1 of one cell (baseline) |
| (b) | best of k cells by in-run fitness |
| (c) | Borda count over the k elite lists |
| (d) | the cell with the best top-10 mean, then its top-1 |
| (e) | consensus species triple across k lists |
| (g) | double (gen2x) or quadruple (gen4x) the generations |
| (h) | oracle: the best elite on the ladder, a ceiling that uses the ladder |
| fp / fp2 | stronger final pass: `--final-archive 1200`; fp2 adds `--final-pass-only` |
| CRN | both recipes on the same seed (common random numbers) |
| second look | pick on one half of the ladder, test on the other; reference only |

Noise3 ran 36 bank cells (population 300, 100 generations), 10 gen2x cells, 6 fp and 6 fp2 cells, plus 2 partial gen4x. Rule: among methods costing at most 8 bank cells, rank by mean minus sd; the top non-baseline method is adopted. A method "did not help" when its gain is under 1 pt or its 90 % range includes 0.

## Result

Baseline in-run top-1: 58.47, sd 2.46, n 36.

| method | cost (bank cells) | mean | gain | 90 % range |
|---|---|---|---|---|
| (b) best of 8 by in-run fitness | 8 | 59.83 | 1.36 | [-0.34, 2.28] |
| (c) Borda, k = 8 | 8 | 59.70 | 1.23 | [-0.54, 2.10] |
| (e) consensus triple, k = 8 | 8 | 59.41 | 0.94 | [-0.82, 2.13] |
| (d) best top-10 cell, k = 8 | 8 | 59.17 | 0.70 | [-0.82, 2.19] |
| (g) gen2x (n 10) | 2.46 | 59.34 | 0.87 | [-1.16, 2.91] |
| fp flag only (n 6, paired) | 0.88 | 57.61 | -0.04 | [-0.11, 0.04] |
| fp2 final-pass-only (n 6, paired) | 1.31 | 57.28 | -0.36 | [-1.10, 0.37] |
| (g) gen4x (n 2, partial) | 6.36 | 56.17 | -2.30 | [-6.99, 2.40] |

- Best of 8 gained 1.66 in noise2 ([-0.26, 2.89]) and 1.36 in noise3 ([-0.34, 2.28]). One more cell (0.22 GPU h) would settle whether the range clears 0.
- Second look, not held-out safe: picking on one half and testing on the other gained 3.35 pt (k = 1) to 4.69 pt (k = 8), which shows how much a ladder-aware pick could add.
- Top-k mean objectives are far steadier than top-1 (sd across cells 2.49 for top-1, 1.26 for top-5, 0.83 for top-10), which is why the paired design uses top-10.

## Verdict

Best of 8 is not adopted: 8x the compute for a gain whose range does not exclude 0. No stronger final pass or longer run helped. Definitive answers for the open methods need 1 to 191 more cells (0.2 to 42 GPU hours), listed in `methods.md`.

## Where the data lives

`out/ladder-opt-s28/{noise2,noise3}/` (`methods.md`, `methods.json`, `ledger.md`, `ruler.json`) and `cells/`. Archive PLAN/EVAL: 2026-11-01 noise2-held-out-safe-noise-methods, 2026-11-02 noise3-fp2-rerun-and-proxy-study and noise3-overnight-until-noon.
