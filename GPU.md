# GPU

Evolve runs send their 3v3 battles to an NVIDIA GPU by default. A CUDA program (a port of pvpoke's battle code, in `gpu/`) fights thousands of battles at once; the CPU workers only re-run the few battles the GPU flags. Results are the same as the CPU engine for about 99.8% of battles (float32 rounding decides the rest); the same seed always gives the same checkpoints.

## Requirements

- An NVIDIA GPU with a working driver.
- `uv` (Python package runner), installed by `bash scripts/setup.sh`.

## Using it

Nothing to turn on: `node scripts/evolve.mjs`, `scripts/sim.sh` and the `pogo-sim` MCP tools all use the GPU.

- `--cpu-only` (MCP: `cpuOnly: true`) runs every battle on the CPU workers.
- `--gpu` still works and does nothing; it logs `gpu: --gpu is the default`.
- With no GPU, no `uv`, or a sidecar that cannot start, the run prints one line, `gpu: <reason>, running on CPU`, and goes on with the CPU workers. Its config records `engine: cpu-fallback`.
- The engine is saved in the run config. Resuming with the opposite choice is refused with a one-line error; an older checkpoint made with `--gpu` resumes with no flag.
- `status_sim` shows the engine: gpu, cpu-only or cpu-fallback.

## The kernel, in plain words

"Lean 6" is the only kernel. It keeps each battle's state in small fields, looks ahead through upcoming moves with a lookup that jumps by turn number, and moves rarely used code out of the hot path so the GPU can run more battles at once. That cut a 30-generation run from 9.61 s per generation to 6.50 s (three interleaved runs each, spreads 0.20 and 0.14, session 2026-10-21).

A 100-generation run with the same seed and command as before: 623 s total (6.05 s per generation) against 1101 s (10.73 s) before. Its checkpoints are identical to the earlier kernel's.

## Optional flags

- `--gpu-cpu-share auto|0..1`: fraction of each step the CPU workers take. Default 0. Measured slower at 0.05 (45.75 s per generation vs 6.41) and 0.10 (81.64), and no better with `auto`, so it stays 0.
- `POGO_GPU_STUDY=cap` with `POGO_GPU_CAP=N` (off): stops the look-ahead when its list reaches N entries. 192 passed the agreement check, but it can change winners.
- `POGO_GPU_CPU_BELOW=N` (off): steps with fewer than N battles run on the CPU. No measured gain.

## More

- [GPU Experiments](GPU-Experiments): every speed idea tried, with measurements and verdicts.
- [Running the CLI](Running-the-CLI), [MCP Server](MCP-Server).
- Full numbers: `docs/gpu-viability.md` in the repo (branch `gpu` until merged, then `main`).
