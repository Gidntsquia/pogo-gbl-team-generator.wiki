# GPU Experiments

The GPU path runs whole 3v3 battles of the evolve search as a CUDA kernel (a port of pvpoke's battle code in `gpu/`), instead of on the CPU workers. See the [GPU](GPU) page for how to use it.
This page lists every speed idea tried in rounds 1-12: what it changed, what was measured, and the verdict. Terms are explained in the glossary at the end.
Source of every number: [docs/gpu-viability.md](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md) (and `out/gpu/r10/runs.json`, `out/gpu/r10/ncu/summary.json`). Machine: RTX 3080 10 GB, i7-10700KF, WSL2. Clock times are US Eastern. "not recorded" means the sources give no number.

How to read the tables: "spread" is max minus min over repeated runs. A variant "wins" only when its mean beats the default's by more than the spreads. "s/gen" is warm seconds per generation (lower is better).

---

## Path (a): inner-sim batching

Instead of moving the whole battle to the GPU, the CPU battles kept running and sent only their small one-on-one lookahead simulations to the GPU in batches. Each CPU battle had to wait for its answer, so a batch could never be larger than the number of battles in flight (16 to 64).

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| 2,445 / 3,129 / 3,005 sims/s at 16 / 32 / 64 fibers, against 4,895 sims/s for 8 CPU threads (S = 0.50 / 0.64 / 0.61, 10.6 needed) | not recorded | no-go: not viable | winner agreement with exact CPU 84.4% / 86.3% / 85.5%; RSS 1.9 / 1.2 / 2.2 GB | rounds 2-3, date not recorded |

Details: [Inner-sim batching, path (a)](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#inner-sim-batching-path-a-gpugpuschedulerpy-gpuscheduler-driverjs).

## Whole-battle kernel, first version (v1)

The whole 3v3 battle runs in one GPU thread per battle, with form changers ported (Cramorant, Mimikyu, Morpeko, Aegislash). Results are float32, not bit-identical to the CPU engine, but winners agree.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| slice of 5,000 battles: GPU + 8 CPU workers 10.5 s vs 333.7 s CPU only (x31.7); first full `--gpu` run x9.8 (0h 55m 24s) | not recorded | go for path (b) | winner agreement 100.00% on the 435 form-changer battles, whole slice 99.78% (4,989/5,000); verify_3v3 36 fixtures + 2,400 battles, 0 winner mismatches | rounds 2-3, date not recorded |

Details: [Verdict](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#verdict) and [Verification](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#verification-mismatch-counts).

## Streams

Split a launch into several chunks on parallel GPU streams so they overlap. The kernel already fills the GPU, and each chunk exposes its own slowest battle, so overlap hurts. Re-tried in rounds 6 and 8 with the same result.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| 1 stream 504 b/s, 2 streams 277 (x0.55), 4 streams 160 (x0.32); round 8: two-stream overlap +2.0 s/gen | not recorded | no gain, stays at 1 | not recorded | round 3 (date not recorded); round 8 date not recorded |

Details: [Measured: batch size, memory, streams](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#measured-batch-size-memory-streams-outgpubenchjson).

## v2 kernel (packed lookahead pool, auto CPU share)

The lookahead pool shrank to 12-byte entries and 2,048 slots, so no battle overflows it, and flagged rows are re-run on the CPU as launches return. A CPU share chosen by a fitted rate model became the default. This is the production kernel the later rounds compare against.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| 0h 30m 49s, x17.6 vs the CPU run's 9h 01m 36s (v1 was 0h 55m 24s, x9.8); 724 battles/s; 5-gen run 150.5 s (v1) to 121.6 s (v2) | not recorded | adopted (new defaults) | winner agreement 99.95% on 2,000 battles, same-seed repro matches gen 0-4, 0 flagged; verify_3v3 100%, top-5 quality 56.4% vs 57.6% CPU (-1.2 pts, inside 3-pt noise) | round 4, date not recorded |

Details: [Round 4](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-4-speedup).

## Warp, queue and slice kernels

Three layouts to shorten the tail. Warp: 32 lanes share one battle. Queue: a work queue of battles. Slice: battles run a time slice (T=64 turns) at a time and are requeued, with small launches spread over all warps. Slice is the one that worked.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Warp (round 4 prototype): x1.22 at 5,000 battles, x0.86 at 36,000. Warp (round 5): x1.28 on the 5k slice. Queue: smoke only, no gain (round 5); plain work-queue +7.3 s/gen (round 8). Slice requeue + spread: 1,309 b/s vs v2 885 (5-gen, medians of 10); kernel bench 36k launch: slice 1,973 b/s | v2 and slice: medians of 10 runs, spread not recorded | warp: no-go (below x1.3 bar); queue: no gain; slice: kept (1,315 b/s with binning, x1.49 over v2 at share 0, still below 1,500 b/s) | warp: identical rows to v2, verify_3v3 100%, verify_1v1 PASS; slice: same search results as v2 (checkpoints equal apart from timing, gen 4 and gen 19 of a 20-gen run) | round 6 medians 2026-10-16 (first runs 2026-10-15 evening); rounds 4, 5, 8 dates not recorded |

Details: [Round 5](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-5-why-v2-gave-724-bs-not-1500) and [Round 6](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-6-scheduler-time-sliced-queue-load-balancing).

## Binning (sort battles by predicted length)

Group battles of similar predicted length into the same launch or warp so short ones do not wait on long ones. An oracle sort (true length) in round 4 gave only a small gain; in round 6 length binning was part of the slice kernel.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 4: oracle sort x1.04 per launch, grouping by team x0.75-0.85. Round 6: slice requeue + spread 1,309 b/s, + binning 1,315 b/s (5-gen, median of 10); 36k kernel bench slice 1,973 vs slice + bin 1,929 | not recorded | not applied in round 4; tiny gain in round 6 (+6 b/s, under the +5% stop rule), kept as `POGO_GPU_BIN=on`, off by default | same search results as v2 (round 6) | round 6: 2026-10-16 |

Details: [Round 4 "Not applied"](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-4-speedup) and [Round 6](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-6-scheduler-time-sliced-queue-load-balancing).

## Width picker (threads per battle)

Give each battle G threads instead of one (G from 1 to 32), either fixed or chosen per launch size by an auto picker. Round 8 replayed 68 real launches at every width and found none beats G=1 by more than 3% in any size bucket, so auto uses G=1 everywhere. The live prober (`POGO_GPU_PROBE`) was removed.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 7 bench at 5k: G=1 929 b/s, G=16 924, G=32 915; at 36k G=2 2,045, G=1 1,981, G=32 1,857. Auto 5-gen run median 1,332 b/s vs round 6's 1,315 (+1.3%). Best fixed setting G=16, halving 3: 11.9 s/gen (auto 12.1 s) | auto 5 runs: 1,324-1,365 b/s | no gain; auto = G=1 | verify_3v3 and verify_1v1 PASS for every width, mix and auto; 18 settings, 20 checkpoints each identical across same-seed runs | rounds 7-8, dates not recorded |

Details: [Round 7](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-7-width-picker-and-island-halving) and [Round 8](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-8-profile-first-study).

## Island halving

Run every halving round of a generation step in one GPU launch (`POGO_GPU_ISLAND=on`) instead of one launch per round. It is slower: one launch has FIFO tasks with no slicing or length order, so each round waits for its longest battle.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Halving 3: 17.6 vs 12.1 s per warm generation; halving 2: 15.7 vs 13.4 s (+17.6%) | not recorded (some pop-2x runs slowed by other load: 1,048 and 1,121 b/s) | slower, off by default | island cuts recomputed on the host: 0 mismatches in all 14 island runs; finalists' mean win% 57.8% / 57.7% vs 57.3% / 57.1% (halving 3 / 2) and 57.0% (full grid); same-seed checkpoints identical | round 7, date not recorded |

Details: [Round 7](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-7-width-picker-and-island-halving).

## Stack (compact on-chip battle state)

Store each battle's state in smaller structs (compact Move / Mon) so less of it sits in slow local memory. Stack bytes per thread fall from 39,088 to 36,128 (92%).

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 8 morning A/B: defaults 11.76 / 11.66 / 11.69 vs stack 11.04 / 11.06 / 11.39 (-0.5 s). Round 10, 100 gens: 10.30 vs default mean 10.73 (-0.43 s/gen), total wall 1056 s vs 1101 / 1100 s | round 8: defaults 0.11, stack 0.34. Round 10: default spread 0.03 (two runs), stack one run | wins (round 8 and 100-gen run); folded into lean as its base | 100 of 100 checkpoints identical to default (round 10); 100% winner agreement, 0 flagged, checkpoints identical (round 8); Nsight 5k kernel 3.64 s vs default 3.88 s, long_scoreboard 38% vs 52% | round 8 morning A/B 08:37-08:57 ET (date not recorded); round 10 100-gen run start 19:47 EDT / 20:05 EDT, 2026-10-18 |

Details: [Round 8](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-8-profile-first-study) and [Round 10](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-10-as-fast-as-possible-100-gen-re-measure-lean-state-battle-cap).

## Occ (occupancy edits)

Make rarely used helper code real function calls (`__noinline__`, 11 edits) so the kernel needs fewer live registers and more warps could fit. Registers stayed at 255, so in practice the gain is small and within noise.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 8 morning A/B: occ 11.38 / 12.19 / 11.32 (-0.1 s vs defaults 11.76 / 11.66 / 11.69); same-hour pair 11.52 vs 12.16. Round 10, 100 gens: 10.55 vs default mean 10.73 (-0.18 s/gen) | round 8: occ 0.88, defaults 0.11. Round 10: one run | round 8: within noise, needs a longer A/B; round 10: wins by the 0.03 rule only (one run, no spread of its own) | 100% winner agreement, 0 flagged, checkpoints identical (round 8); 100 of 100 checkpoints identical (round 10) | round 8 morning A/B 08:37-08:57 ET (date not recorded); round 10 start 20:23 EDT, 2026-10-18 |

Details: [Round 8](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-8-profile-first-study) and [Round 10](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-10-as-fast-as-possible-100-gen-re-measure-lean-state-battle-cap).

## Tail (and tail,certain)

Once half the threads of a launch are idle, idle threads run the next halving round's likely battles and store results only in the battle memo, so checkpoints never change. `tail,certain` also adds battles of teams already sure to pass the cut. Idle threshold 0.5 was a design choice, not tuned.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 9, 10 gens: default 12.23, tail 11.83 (-0.41), tail,certain 11.59 (-0.64). Round 9, 100 gens: 10.08 / 10.26 / 10.05 (default / tail / certain). Round 10, 100 gens: tail 10.84 vs default mean 10.73 (+0.11) | round 9: 0.13 / 0.26 / 0.73. 100-gen runs: one run each, no spread | tail beat its spread at 10 gens but not at 100 gens (round 9) or in round 10 ("no gain"); certain inside its own spread. Flags stay off | verify_3v3 all agree, 0 flagged, both flags; 100 of 100 checkpoints equal default (rounds 9 and 10) | round 9 reference A/B started 2026-10-17 18:34 ET; round 10 start 20:41 EDT, 2026-10-18 |

Also in round 9: SMs busy 48.1% (default), 55.4% (tail), 60.2% (tail,certain) of the 10k launch, but the launch ends 0.54 s later with tail, because a launch still ends with its longest battle. Four bugs found by the long runs (stale state read, late filler battles, a new CUDA stream per launch that grew memory, an early timing-buffer read) were fixed before the reference runs.

Details: [Round 9](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-9-filling-the-tail).

## Lean 1 to 6 and 2q

"Lean" shrinks and speeds up the per-battle work in steps (cumulative). Step 1: 8/16-bit fields. Step 2: binary search for the lookahead queue insertion point (same order as the scan). Step 3: noinline cold helpers. Step 4: half-size lookahead pool (1,024; a battle that passes it is flagged and re-run on the CPU). 2q: step 2 plus the half pool without noinline. Step 5: step 2 plus a turn-keyed integer queue (0 spill). Step 6: step 5 plus noinline helpers. Registers stay at 255 in every step.

Warm s/gen over 30-gen runs, 3 interleaved runs per variant, default in every pass. All lean rows: 3/3 runs 30/30 checkpoints identical, verify_3v3 100.00% / 0 flagged.

| step | measured (mean s/gen, vs default) | spread | verdict | proof | session date |
|---|---|---|---|---|---|
| lean (step 2), round 10 | 7.80 vs 10.19 (-2.39) | 0.86 (default 1.49) | wins | verify 100.00% / 0 flagged; 5-gen identical to default | s1, 2026-10-18, start 23:13 EDT |
| lean 1 | 9.08 vs 9.50 (-0.42) (s4: 9.09 vs 9.46, -0.37) | 0.93 (s4 0.43) | insufficient: 3 runs, needs 3 more (both sessions) | 3/3 runs 30/30 identical; verify 100.00% / 0 flagged | s2 and s4, 2026-10-21, 11:11 and 16:00 EDT |
| lean 2 | 7.42 vs 9.50 (-2.08) | 0.92 | wins | same | s2, 2026-10-21, 11:11 EDT |
| lean 3 | 6.86 vs 9.50 (-2.64) | 0.73 | wins | same | s2, 2026-10-21, 11:11 EDT |
| lean 4 | 7.63 vs 9.50 (-1.87) | 0.85 | wins | same | s2, 2026-10-21, 11:11 EDT |
| lean 2q | 8.28 vs 9.50 (-1.21) (s4: 8.35 vs 9.46, -1.11) (s8: 9.15 vs 9.90, -0.75) | 1.28 (s4 0.82, s8 0.29) | s2 and s4 insufficient; s8 wins (0.75 > 0.10 + 0.29) | 3/3 runs 30/30 identical in s8 | s2 and s4, 2026-10-21; s8 2026-10-22 |
| lean 5 | 7.24 vs 9.61 (-2.37) | 0.08 (default 0.20) | wins | same | s3, 2026-10-21, 13:31 EDT |
| lean 6 | 6.50 vs 9.61 (-3.11) | 0.14 (default 0.20) | wins; top of the round 11 ranking (5.2 min saved per 100-gen run) | same | s3, 2026-10-21, 13:31 EDT |

Replay span change vs default (round 10, median of 3): lean1 5k -3.9% / 10k -3.4% / 36k -7.8%; lean2 -26.3% / -46.3% / -21.8%; lean3 -34.4% / -54.4% / -34.4%; lean4 -33.9% / -50.1% / -31.4%; lean2q -24.8% / -47.4% / -20.0%. Stack bytes per thread: 39,088 default, 35,440 (lean1, lean2), 35,472 (lean3), 21,136 (lean4), 21,104 (lean2q). Spill st/ld bytes: 28/36 default, 0/0 (lean 1, 2, 2q, 5), 48/76 (lean 3, 4, 6).

Nsight Compute (base clocks, kernel replay), 5k launch kernel seconds / long_scoreboard share: default 3.88 / 52%, lean1 3.63 / 36%, lean2 2.73 / 31%, lean3 2.54 / 38%, lean4 2.52 / 38%, lean2q 2.90 / 31%, lean5 2.65 / 29%, stack 3.64 / 38%. 10k launch: default 11.85 / 55%, lean2 6.14 / 32%, lean3 5.22 / 40%, lean5 6.19 / 30%.

Details: [Round 10 lean](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#lean-r4-steps-are-cumulative-results-byte-identical-to-the-default-path-r5) and [Round 11](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-11-30-gen-abs-of-every-lean-step-nsight-on-every-variant-kernel-iteration-top-3-to-implement).

## Cap 128 / 192 / 256 / 512

Give up a lookahead decision when its pool reaches N entries. This cuts the long tail but can change some winners, so it must pass the agreement gate (at least 99.5% winner agreement with the CPU engine and win rate within +-1 pp on the 2,436-battle verify set).

| cap | measured (36k replay span / tail after 50% done) | spread | verdict | proof (verify agreement / flagged / win-rate delta) | session date |
|---|---|---|---|---|---|
| 128 | 16.87 s (-18.1%) / 1.23 s (-53.8%) | not recorded | fails the agreement gate | 99.33% / 0 flagged / +0.00 pp; 141 capped in verify | round 10, 2026-10-18 |
| 192 | 19.35 s (-6.0%) / 1.92 s (-28.1%); 30-gen run 9.32 vs default 10.19 (-0.87) | 0.22 (default 1.49) | no gain on its own (30-gen); chosen for the A/B as the passing cap with the largest tail cut | 99.58% / 0 flagged / +0.10 pp; 47 capped in verify; finalists 57.49% vs 57.60% (-0.11 pt) | s1, 2026-10-18, start 23:13 EDT |
| 256 | 19.22 s (-6.7%) / 2.57 s (-3.9%) | not recorded | passes gate; not run in a 30-gen A/B | 99.79% / 0 flagged / +0.12 pp; 25 capped in verify | round 10, 2026-10-18 |
| 512 | 18.40 s (-10.6%) / 2.13 s (-20.3%) | not recorded | passes gate; not run in a 30-gen A/B | 100.00% / 0 flagged / +0.00 pp; 0 capped in verify | round 10, 2026-10-18 |

No cap that passes the gate cut the 36k tail by the 30% that round 10 asked for; 128 cuts it most and fails. The cap 192 30-gen runs logged 9,364 capped battles over 91 launches.

Details: [cap table](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#cap-r6r7-cap-on-pool-entries-per-lookahead-decision-gate--agreement-with-the-cpu-engine-on-the-2436-battle-verify-set).

## Cap combos (lean + cap 192)

Lean steps with cap 192 on top. Cap changes some winners, so it needs its own opt-in even if it passes the gate. Gains were measured against the default, not on top of lean 6, so expect less than the sum.

| combo | measured (mean s/gen, vs default) | spread | verdict | proof | session date |
|---|---|---|---|---|---|
| lean (step 2) + cap 192 | 7.81 vs 10.19 (-2.38) | 0.14 (default 1.49) | wins; no better than lean alone (7.80) | verify 99.58% / 0 flagged / +0.10 pp; finalists -0.11 pt | s1, 2026-10-18, start 23:13 EDT |
| lean 3 + cap 192 | 7.02 vs 9.61 (-2.59) | 0.44 (default 0.20) | wins; ranked 2nd in round 11 (4.3 min per 100-gen run) | same | s3, 2026-10-21, start 13:31 EDT |
| lean 4 + cap 192 | 7.35 vs 9.61 (-2.26) | 1.32 | wins | same | s3, 2026-10-21 |
| lean 2q + cap 192 | 7.64 vs 9.61 (-1.98) | 0.19 | wins | same | s3, 2026-10-21 |

Nsight 5k / 10k kernel seconds for lean2 + cap ("leancap"): 2.77 s / 6.65 s, against lean2 2.73 s / 6.14 s. Lean 6 + cap was untested.

Details: [Round 11 session s3](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#30-gen-session-s3-start-1331-edt-passes-interleaved-each-pass-default-then-the-variants-same-seed).

## CPU share

Send a small fraction of each step's battles to the CPU workers while the GPU runs. Round 4 made `--gpu-cpu-share auto` the default, sized to finish inside the shortest GPU step. Round 6 ran at share 0. Round 8 found a tiny share gives nothing.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| Round 4: auto share = 95 battles a step (CPU at 24.9 battles/s); a fixed share of 0.05 made 5 generations 84% slower; 5-gen wall 121.6 s (share 0.004, v2) vs 121.5 s (+ auto). Round 6: all runs at share 0, 1,315 b/s. Round 8: share 0.003-0.01 gives no gain beyond noise | not recorded | auto is the default; fixed shares no gain. Round 6 said to re-add the share once GPU speed stabilises | round 8: a share changes the checkpoints (same-share runs match each other) | rounds 4, 6, 8; dates not recorded |

Details: [Round 4](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-4-speedup), [Round 6](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-6-scheduler-time-sliced-queue-load-balancing) and [Round 8](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-8-profile-first-study).

## Lean 6 as the only kernel (round 12)

Lean 6 (the compact fields, a binary-search queue, a turn-keyed queue and noinline cold helpers) became the only kernel; every other variant, `POGO_GPU_STUDY` and `POGO_GPU_LEAN` were removed.

| measured | spread | verdict | proof | session date |
|---|---|---|---|---|
| ptxas: 255 registers, spill 48 B stores / 76 B loads; Nsight 5k launch 2.48 s, 10k launch 5.11 s; 30-gen run about 6.4 s/gen (default of the s6 session) vs round 11's 9.61 s/gen; 100-gen run 6.05 s/gen, 623 s wall vs round 10's 10.73 s/gen, 1101 s | s6 default runs 6.21 / 6.55 / 6.45 | wins (became the only kernel) | 30-gen checkpoints and the 100-gen checkpoints byte-identical to round 10 default; verify_3v3 100.00% | 2026-10-21 and 2026-10-22 |

Details: [Round 12](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-12-lean-6-as-the-only-kernel-gpu-by-default-100-gen-run-cpu-split).

## CPU share, again (round 12)

Share was refit for lean 6 (`node gpu/fit-share.mjs`: GPU step 0.34 s + 0.00035 s per battle, CPU 0.46 s + 0.047 s per battle), and A/B'd against share 0, 3 interleaved runs each, 30 generations, session s6 starting 03:20 EDT on 2026-10-22.

| variant | warm s/gen | spread | vs share 0 | verdict |
|---|---|---|---|---|
| share 0 (default) | 6.21 / 6.55 / 6.45 | 0.34 | - | - |
| auto (refit) | 6.30 / 7.53 / 6.52 | 1.23 | +0.38 | no gain |
| 0.05 | 38.78 / 45.61 / 52.85 | 14.06 | +39.34 | no gain |
| 0.10 | 67.16 / 81.81 / 95.93 | 28.77 | +75.23 | no gain |

With lean 6 a GPU step takes a few seconds, so the CPU workers (slow per battle) only add wall time. Share 0 stays the default; auto is kept but off.

## Overlap and small-step candidates (round 12)

| candidate | measured | spread | verdict | proof | session date |
|---|---|---|---|---|---|
| (a) flagged rows re-run beside the next launch (default) vs held until all launches return (`POGO_GPU_RERUN=after`) | 6.36 / 6.68 / 7.01 s/gen vs default 6.20 / 6.48 / 6.92 (+0.15); the standard run flags 0 rows | 0.65 (default 0.71) | no gain, stays default | 3/3 runs 30/30 identical | 2026-10-22 (s7, 15:38 ET) |
| (b) host packing overlapped with the launch | not built | n/a | cut: no time | n/a | n/a |
| (c) `POGO_GPU_CPU_BELOW=500` (steps under 500 battles run on CPU) | 6.20 / 6.33 / 6.43 s/gen vs 6.41, +0.09 | 0.23 | insufficient | checkpoints differ from the GPU-only run | 2026-10-22 |
| (c) `POGO_GPU_CPU_BELOW=2000` | 29.81 / 35.74 / 25.50 s/gen, +23.94 | 10.24 | no gain | checkpoints differ | 2026-10-22 |

Both settings stay off.

Details: [Round 12](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/gpu/docs/gpu-viability.md#round-12-lean-6-as-the-only-kernel-gpu-by-default-100-gen-run-cpu-split).


---

## Glossary

- **stack**: the compact per-battle state (smaller Move / Mon structs) the kernel keeps in local memory.
- **occ**: occupancy edits (noinline cold helpers, fewer live registers) meant to fit more warps per SM.
- **lean**: stack + 8/16-bit fields + a binary-search lookahead queue; steps 1-6 add noinline helpers, a half pool and a turn-keyed queue.
- **cap**: give up the lookahead when its pool reaches N entries. It changes some winners, so it must pass the agreement gate.
- **spill**: values the compiler cannot keep in the 255 registers and parks in slow local memory; each use costs a load.
- **share**: the fraction of a step's battles sent to the CPU workers while the GPU runs (`--gpu-cpu-share`, default 0 since round 12).
- **tail**: the end of a launch, when only the longest battles are still running and most threads are idle. A launch lasts as long as its longest battle.
- **island**: running every halving round of a generation step in a single GPU launch.
- **width**: threads per battle (G, 1 to 32).
- **halving**: the search drops the weaker half of the candidate teams after each round of battles; `--halving-rounds` sets the number of rounds.
- **warm s/gen**: mean seconds per generation, excluding generation 0 and 1 (the first generation or two start cold).
