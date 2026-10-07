# MCP Server Token Costs 🔌

This page measures what the project-scoped `pogo-sim` MCP server (`mcp/server.mjs`) costs and saves, in tokens and dollars, against doing the same sim operations with plain Bash. All numbers come from `scripts/mcp-token-cost.mjs`; the source of each is labelled. Prices are the official list prices fetched 2026-10-07 from https://platform.claude.com/docs/en/about-claude/pricing.

**Bottom line.** Yes, the MCP server saves tokens and money overall. Per plan→worker→eval cycle (2 worker runs on average) it saves about 232,000 Fable-Equivalent (FE) tokens ($0.28) when tool schemas load on demand, which is how Claude Code ran in the live sessions. If every schema were sent on every turn it would still save a little: 8,500 FE tokens ($0.07). Extrapolation from 20 sessions, not a measurement.

**How to read signs.** On this page, "saves" and a positive number mean the MCP server was cheaper than Bash; a negative number means the MCP server cost more than Bash. Each table says so above it.

## What was compared 🧪

Four operations an agent performs on a sim, each done two ways: through the MCP tools, and through Bash (`scripts/sim.sh`, `evolve.mjs`, reading `RUNBOOK.md` and logs). Tasks: status, launch, stop+resume, report. Offline numbers tokenise the actual tool results of a real run of each way. Live numbers are real `claude -p` sessions (model `claude-sonnet-5-5`), one per task per way, with pogo-sim enabled or disabled; sims were smoke-size (`fixtures/sample-pokegenie.csv`, 3 generations, population 12, 8 opponents, 2 threads) and were deleted afterwards.

Tokenizer: no API key was available, so tokens are `characters / 2.071`. The ratio was calibrated on 177 tool results in recent session logs (the growth of prompt tokens between turns, less output tokens). It is lower than the usual ~4 because tool output here is JSON, paths and tables. The pogo-sim server exposes 23 tools (the spec said 25).

Fable-Equivalent (FE) tokens normalise models: `FE = tokens x (price of model / price of claude-fable-5-1)`, per token class (input, cache write, cache read, output).

| model | input | 5m write | 1h write | cache read | output |
|---|---:|---:|---:|---:|---:|
| claude-fable-5-1 | 10 | 12.5 | 20 | 0.25 | 50 |
| claude-opus-5-5 | 4 | 5 | 8 | 0.2 | 20 |
| claude-opus-5 | 5 | 6.25 | 10 | 0.5 | 25 |
| claude-sonnet-5-5 | 2 | 2.5 | 4 | 0.2 | 10 |
| claude-sonnet-5 | 2 | 2.5 | 4 | 0.2 | 10 |

USD per million tokens, 2026-10-07. Claude Sonnet 5 is priced as Sonnet 5.5 (same list prices). An unknown model id makes the script exit with an error naming it.

## Per-task results 📊

Positive "MCP saves" means MCP was cheaper; negative means MCP cost more. Tokens in tool results the model must read (source: offline tokenizer, `out/mcp-token-cost/offline.md`), beside the whole-session FE tokens of the live sessions (source: live session logs).

| task | MCP tokens (offline) | Bash tokens (offline) | MCP saves (offline, tokens) | live MCP FE | live Bash FE | MCP saves (live FE; negative = MCP cost more) |
|---|---:|---:|---:|---:|---:|---:|
| launch | 284 | 15,244 | 14,960 | 87,842 | 88,396 | 554 |
| status (smoke run) | 4,411 | 8,645 | 4,234 | 54,979 | 111,958 | 56,979 |
| status (full 100-gen run) | 5,422 | 10,719 | 5,297 | n/a | n/a | n/a |
| stop+resume | 854 | 1,145 | 291 | 140,113 | 183,034 | 42,921 |
| report | 195 | 225 | 30 | 61,803 | 37,117 | -24,686 (MCP cost 24,686 more) |

Live columns are whole-session totals (system prompt, project instructions, every turn) so they are far larger than the offline column; the comparison that matters is the live saving. Each live cell is one run, so it carries run-to-run noise of tens of thousands of FE tokens.

Where offline and live differ by more than 2x, the reasons observed:

- launch: offline Bash includes reading the 464-line RUNBOOK section (15k tokens). The live Bash agent read only the first 60 lines of `scripts/sim.sh` (project instructions point to it) and never opened the RUNBOOK, so Bash paid little extra live. The MCP launch result is a few hundred tokens either way, so the difference is how much the Bash agent reads first.
- status: live saving is 10x the offline one. The Bash agent took 5 turns and 4 calls (log tail, checkpoint read, pid check); every extra turn re-reads the whole cached prompt, so turns, not result size, dominate.
- stop+resume: same cause, 7 turns against 6.
- report: MCP is worse live. The MCP agent made an extra ToolSearch turn to load tool schemas (3 turns against 2, and a larger cache write). The Bash agent also reported the run as unverifiable instead of confirming it; the task was not equivalent.

## Schema overhead and break-even 🧮

`tools/list` is 9,901 characters, 4,782 tokens (offline tokenizer), if sent in full on every turn. In the live sessions Claude Code listed the tools by name only and the agent loaded schemas on demand (ToolSearch), so the real overhead is between a few hundred tokens and the full 4.8k, paid once as a cache write and then as a cache read each later turn. A task saves 30 to 15,000 tokens of results (mean 4,879). So with a full schema every turn a session breaks even at roughly 1 to 3 tasks, depending on length; with deferred schemas it breaks even at the first status call.

## Worked examples 🔍

- launch. MCP: `run_standard {csv, name, generations, population, threads, extra}` returns about 280 tokens (pid, log path, first log line). Bash: read the RUNBOOK recipe section, then `sim.sh`, then check the log and pid, about 15k tokens in the offline transcript.
- status. MCP `status_sim` returns one text block with every top list, 4.4k tokens, more than a log tail (820) but fewer than the Bash route that cats a log, reads a checkpoint and lists runs (8.6k). Counting only a single log tail, MCP status is larger, which is the one place the server costs more per call.
- stop+resume. MCP `stop_sim` then `resume_sim`: 854 tokens, with the resume tool reading the saved config itself. Bash: read the checkpoint `config`, rebuild the exact flags, relaunch, grep the log for `resuming`: 1,145 tokens and a risk of silently starting fresh.
- report. MCP `get_report` returns the path only (195 tokens). The previous design inlined the 88 KB HTML, 42,600 tokens; Bash `cat` of the HTML is capped at 30,000 characters (14,530 tokens). The path-only design removed the largest cost in the whole comparison.

## Last 20 sessions 📅

Source: session logs, aggregate counts only (`out/mcp-token-cost/sessions.md`). 20 most recent sessions up to 2026-10-07, excluding the build session and the live calibration sessions. Roles come from the agent-setting record; sessions without one are interactive and are counted as workers. Models: fable-5-1 (planner), sonnet-5-5 (worker), opus-5-5 (evaluator and most interactive sessions).

- Per session: 3 to 52 turns; FE tokens from 108k (3-turn interactive) to 3.5M (a 40-turn worker). Two sessions were empty.
- Bash calls: 2 to 46 per session; of these 0 to 26 were sim-ops (matching `sim.sh`, `evolve.mjs`, `out/evolve-`, `render-report`, `kill`). No session used MCP calls: the server was not adopted in these sessions.
- Cycles: 6 found (2 complete, 4 partial). Worker/interactive runs per cycle: 7, 1, 1, 1, 1, 1, so the mean is 2.0, not 1. The first cycle alone has 1 worker and 6 interactive runs, 6.0M FE tokens and $6.07.

## Amortized projection per plan→worker→eval cycle 📈

Extrapolation, not a measurement. The headline is per cycle: one planner session, then every worker or interactive session in that cycle, then one evaluator session. Worker runs per cycle come from all 6 sampled cycles (7, 1, 1, 1, 1, 1; mean 2.0). Tasks per session = sim-op Bash calls per session / 3.3 Bash calls per task; the gross saving is 4,801 tokens per task, priced as one cache write plus a cache read on half the turns. The schema costs one write plus a read on every later turn (full) or tool names only (deferred, 12 tokens per tool, approximated).

How to read the numbers: a POSITIVE value means the MCP server saves that much (Bash would cost more); a NEGATIVE value means the MCP server costs more than Bash.

| role in cycle | sessions per cycle | MCP saves FE (deferred schema) | MCP saves $ (deferred) | MCP saves FE (full schema) | MCP saves $ (full) |
|---|---:|---:|---:|---:|---:|
| planner | 1.0 | 26,783 | $0.098 | -17,527 | $-0.000 |
| worker | 2.0 | 170,980 | $0.132 | 42,776 | $0.065 |
| evaluator | 1.0 | 34,614 | $0.053 | -16,786 | $0.005 |
| **cycle total** | | 232,376 | $0.284 | 8,463 | $0.070 |

Why signs differ: a role pays the schema once per session whether or not it runs sims. Planners run few sim operations, so with the full schema their saving is smaller than the schema cost (negative in FE). Dollars and FE tokens can disagree in sign because FE weights each token class by the model price relative to Fable while dollars use the role model's own prices, and cache reads are cheap in dollars. Live single runs can also be negative (report: the MCP agent spent an extra turn loading schemas) because one run is noisy.

### Per role, per session (secondary)

Same sign rule: positive = MCP saves, negative = MCP costs more.

Sim-ops frequency counts Bash calls mentioning sim.sh, evolve.mjs, out/evolve-, render-report or kill; one task = 3.3 Bash calls (mean of the Bash transcripts). Saving per task: 4,801 tokens offline, 18,942 FE tokens live.

| role | model | sessions | turns/session | tasks/session | Bash results MCP avoids (FE) | schema cost (full, FE) | MCP saves FE (full schema) | MCP saves $ (full) | MCP saves FE (deferred) | MCP saves $ (deferred) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| planner | claude-fable-5-1 | 3 | 10 | 1.03 | 29,543 | 47,070 | -17,527 | $-0.000 | 26,783 | $0.098 |
| worker | claude-sonnet-5-5 | 12 | 19 | 2.41 | 89,483 | 68,095 | 21,388 | $0.032 | 85,490 | $0.066 |
| evaluator | claude-opus-5-5 | 4 | 15 | 1.23 | 37,815 | 54,601 | -16,786 | $0.005 | 34,614 | $0.053 |

Whole project (17 planner, 28 worker, 23 evaluator, 196 interactive sessions; extrapolation from the sampled per-role means): MCP saves 4,106,897 FE tokens / $7.39 (full schema) or 20,401,161 FE tokens / $17.68 (deferred); a negative number would mean MCP costs more.

## Observations 📝

Report and launch are where the server pays: removing the inlined HTML and the RUNBOOK read cut the largest items by 98 to 99 percent. Status is the exception: one MCP status result is larger than a bare log tail, though smaller than the usual three-call Bash route. Planners run few sim-ops, so with a full schema they pay more than they save; with deferred schemas the MCP server saves in every role. Live savings are noisy and mostly come from turn counts, so treat the projection as order-of-magnitude. The chars-per-token ratio (2.07) is not verified against the real tokenizer; absolute offline counts could be off by about 2x, which does not change the sign of the conclusions except for the near-zero rows (report, stop+resume).

## Reproduce 🔁

```
node scripts/mcp-token-cost.mjs offline
node scripts/mcp-token-cost.mjs sessions --last 20
node scripts/mcp-token-cost.mjs live        # 8 claude -p sessions, removes its mcp-cost-* runs
node --test test/mcpTokenCost.test.js
```

Outputs land in `out/mcp-token-cost/` (`offline.md`, `sessions.md`, `live/*.json`).
