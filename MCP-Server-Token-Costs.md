# MCP Server Token Costs 🔌

This page measures what the project-scoped `pogo-sim` MCP server (`mcp/server.mjs`) costs and saves against plain Bash for sim operations, as of 2026-10-07 after the slimming round. "Old" is the same-day measurement of the 23-tool server; "new" is the 9-tool server. Sign rule: a positive "MCP saves" means MCP was cheaper; a negative one means MCP cost more.

**Bottom line.** The slimmed server saves tokens on status, launch and a per-cycle basis. The report task is rare (3 of 20 sessions), so it was left out of the optimisation: `get_report` lives in `pogo-sim-extra`, and on the one live run MCP cost 39,592 FE tokens against 36,994 for Bash. No fix is claimed for it. Per plan→worker→eval cycle the server saves about 79,700 FE tokens ($0.15) with tools loaded inline (how it now runs); the old server saved 1,900 FE ($0.05) in the same inline mode and 222,000 FE ($0.26) when its schema was deferred. Keeping `alwaysLoad` on beats deferral overall: it costs about 1.3k FE per session that never calls a sim tool and saves about 21.7k on each that does, roughly 37k FE per cycle (measured per session, applied to cycle counts). Per-cycle values are extrapolations, not measurements.

## Tool usage in the last 20 sessions 🔍

Each Bash call, and each `mcp__pogo-sim__` call, is mapped to the tool that replaces it by command pattern (`node scripts/mcp-token-cost.mjs usage --last 20`). Kept = used in 4+ sessions, or a lifecycle tool kept because you said "probably just the sim lifecycle".

| tool | sessions | calls | kept | why |
|---|---:|---:|---|---|
| status_sim | 12 | 29 | yes | count ≥ 4 |
| tail_log | 8 | 11 | yes | count ≥ 4 |
| list_runs | 7 | 12 | yes | count ≥ 4 |
| stop_sim | 6 | 15 | yes | count ≥ 4 |
| check_oom | 4 | 4 | yes | count ≥ 4 |
| render_report | 3 | 4 | no | moved to extra |
| cancel_stop | 3 | 3 | yes | lifecycle, kept by decision |
| get_report | 3 | 3 | no | moved to extra (rarely used) |
| run_raw | 2 | 4 | no | moved to extra |
| run_standard | 2 | 2 | yes | lifecycle, kept by decision |
| preflight | 1 | 2 | no | moved to extra |
| chart_top_teams | 1 | 1 | no | moved to extra |
| check_sim | 1 | 1 | no | moved to extra |
| run_meta | 0 | 0 | yes | lifecycle, kept by decision |
| list_collections | 0 | 0 | no | moved to extra |
| resume_sim | 0 | 0 | yes | lifecycle, kept by decision |
| fitness_sides | 0 | 0 | no | moved to extra |
| symmetry_gap | 0 | 0 | no | moved to extra |
| build_curated_from_meta | 0 | 0 | no | moved to extra |
| build_shared_collection | 0 | 0 | no | moved to extra |
| build_meta_collection | 0 | 0 | no | moved to extra |
| refresh_usage | 0 | 0 | no | moved to extra |
| smoke_test | 0 | 0 | no | moved to extra |

`run_standard`, `run_meta`, `resume_sim` and `cancel_stop` have under 4 sessions and are kept by the lifecycle decision, not by count. `check_oom` reached 4 sessions by count. Everything else moved to `pogo-sim-extra`, which is off by default (see RUNBOOK).

## Why the report task cost more than no server 🧪

Cause, from the first measurement session and its Bash twin: Claude Code **deferred** every pogo-sim tool behind `ToolSearch`. Turn 1 was `ToolSearch select:mcp__pogo-sim__get_report` (cache write 17,735, cache read 12,272), turn 2 the real call (cache read 30,007), turn 3 the answer. The Bash twin needed 2 turns. Live: MCP 72,605 read / 18,382 written / 3 turns; Bash 41,861 / 17,748 / 2 turns. `get_report`'s own result was about 200 tokens, so the whole cost was the extra turn.

**The schema-size threshold the spec expected does not exist in this Claude Code (2.1.293).** Shrinking the schema never made tools load inline:

| tools/list size | result |
|---|---|
| 23 tools, 9,901 chars | deferred (ToolSearch first) |
| 9 tools, 3,679 chars | deferred |
| 9 tools, 3,524 chars, all parameter prose removed | deferred |
| 1 tool, about 100 chars (test server) | deferred |
| any size with `ENABLE_TOOL_SEARCH=false` | inline |
| any size with `"alwaysLoad": true` on the server in `.mcp.json` | inline |

So deferral is unconditional by default; the only size rule is `ENABLE_TOOL_SEARCH=auto:N` (a percentage of the context window), which is not the lever here. The fix is `"alwaysLoad": true` on `pogo-sim` (documented at code.claude.com/docs/en/mcp.md, "Exempt a server from deferral"; I also confirmed it with a one-tool test server). Result in a fresh `claude -p` session: the first tool call is `mcp__pogo-sim__status_sim`, no `ToolSearch`.

The ToolSearch turn is gone, but the report task still loses by about 2.6k FE: the inline schemas (about 1,900 tokens) are read on every turn, and `status_sim` (the report path in the table below) returns 361 tokens against 248 for the Bash `ls` and `echo`. The check "MCP report live ≤ Bash report live" was dropped by the user because the task is rarely run.

## Per-task results 📊

Offline = tokens in tool results the model reads (offline tokenizer, characters / 1.873 this round, calibrated on 49 tool results; the old run used 2.111, so old and new offline columns differ slightly in scale). Live = whole-session FE tokens, one run per cell.

| task | offline MCP old → new | offline Bash old → new | live MCP FE old → new | live Bash FE old → new | live MCP saves (new) |
|---|---:|---:|---:|---:|---:|
| launch | 280 → 314 | 15,004 → 16,852 | 87,842 → 65,283 | 88,396 → 137,284 | 72,001 |
| status (smoke run, depth 15) | 4,342 → 722 | 8,505 → 9,689 | 54,979 → 39,777 | 111,958 → 111,437 | 71,660 |
| status (full 100-gen run, depth 15) | 5,337 → 924 | 10,551 → 12,019 | n/a | n/a | n/a |
| stop+resume | 840 → 944 | 1,127 → 1,265 | 140,113 → 206,310 | 183,034 → 211,011 | 4,701 |
| report | 192 → 361 | 221 → 248 | 61,803 → 39,592 | 37,117 → 36,994 | **-2,598 (MCP cost more)** |

Live Bash cells moved a lot between rounds (launch 88k → 137k, with 6 turns against 4) because one run per cell is noisy; the live savings above are the comparison, not either column alone. `status_sim` now returns text only (the JSON blob repeated every line), and then compact plain text (abbreviated names, 3-decimal fitness without the leading zero, 80-character log line), which is why its offline cost fell from 4.3k to 0.7k at the default depth of 15.

## Schema overhead

Old server: 23 tools, 9,901 chars, 4,707 tokens. New server: 9 tools, 3,524 chars, 1,881 tokens. With `alwaysLoad` the schema is sent in full on every turn.

## Status: raw sessions against Bash and MCP, one unit 📈

Raw-status sessions are those whose first message starts "Report on … status" or "Check … status" (n = 15, Bash only, read-only aggregates). `node scripts/mcp-token-cost.mjs raw-status` then `status-units`. Both tables below use one unit per table; tool-result tokens are characters / 1.847 (the calibrated ratio of this round).

Tool-result tokens the model read (what the offline estimate counts):

| status way | tool-result tokens |
|---|---:|
| raw-status sessions, median of 15 | 4,266 |
| offline Bash estimate | 9,689 |
| live Bash session | 1,303 |
| live MCP session | 275 |
| offline MCP estimate | 722 |

Whole-session FE tokens (system prompt, project instructions, every turn):

| status way | FE tokens |
|---|---:|
| raw-status sessions, median of 15 ($0.36) | 454,852 |
| live Bash session (Sonnet 5.5, 5 turns) | 111,437 |
| live MCP session (Sonnet 5.5, 2 turns) | 39,777 |

Ordering: raw status (4,266) is cheaper than the offline Bash estimate (9,689) in tool-result tokens, as expected, because the offline estimate inlines a full checkpoint and log tail. The offline estimate has no whole-session counterpart, so it is absent from the second table. The real raw sessions ran a median of 11 turns and 7 Bash calls on Sonnet, Opus 5.5 and one Fable; the live sessions were one run each on Sonnet 5.5. MCP status is 71,660 FE cheaper than live Bash and about 415k cheaper than the raw-status median.

## alwaysLoad against deferred: what each costs 🧮

`alwaysLoad: true` sends the 9-tool schema (1,881 tokens) on every turn. Without it Claude Code defers the tools and the first sim call costs an extra ToolSearch turn. Measured on Sonnet 5.5 with `--strict-mcp-config`, steady-state cache (the first run of each set was a cold-cache outlier and is left out; reruns 2 and 3 were identical):

| session | no MCP | always-loaded | deferred | always-loaded − deferred |
|---|---:|---:|---:|---:|
| never calls a sim tool (prompt "reply ok"), FE | 23,607 | 24,894 (+1,287) | 23,724 (+117) | +1,170 |
| status check, FE (1 deferred run, 2 always-loaded runs: 39,777 / 39,632) | n/a | 39,705 (2 turns) | 61,425 (3 turns) | −21,720 |

So always-loaded costs about 1.3k FE per session that never uses a sim tool, and saves about 21.7k on every session that does. It wins when more than 5 percent of sessions call a sim tool. In the 19 non-empty sessions of the last-20 sample, 9 had sim operations: planner 2 of 3, worker and interactive 5 of 11, evaluator 2 of 5.

Per plan→worker→eval cycle (1 planner, 1.83 worker, 1 evaluator = 3.83 sessions, 1.9 of them using a sim tool), measured per-session costs applied to those counts (Sonnet-priced; other models scale roughly with price):

| mode | schema and ToolSearch cost per cycle (FE) | planner | worker | evaluator |
|---|---:|---:|---:|---:|
| always-loaded | 4,934 | 1,287 | 2,360 | 1,287 |
| deferred | 41,718 | 14,598 | 18,315 | 8,805 |
| **always-loaded saves** | **36,785** | | | |

Of the always-loaded cost, 4,934 FE is all idle-session schema; sessions that never call a tool pay 1,287 each. **Always-loaded saves more overall**, by about 37k FE per cycle, from one run per deferred cell, so the size is noisy and the sign is not: the extra turn is a structural cost of deferral. The earlier "deferred" column in the cycle table below is a model (tool names only), not this measurement, so it is higher than the measured deferred cost for a tool-using session.

## Last 20 sessions and per-cycle projection 📅

Reproduce: `node scripts/mcp-token-cost.mjs sessions --last 20`. MCP saves, per cycle (positive = MCP cheaper):

| role | sessions per cycle | saves FE, deferred (old → new) | saves FE, inline (old → new) |
|---|---:|---:|---:|
| planner | 1.0 | 24,799 → 26,459 | -21,727 → 8,138 |
| worker | 2.0 → 1.8 | 174,653 → 94,987 | 43,495 → 54,149 |
| evaluator | 1.0 | 23,043 → 37,995 | -19,849 → 17,428 |
| **cycle total** | | 222,494 → 159,440 ($0.26 → $0.23) | 1,919 → 79,714 ($0.05 → $0.15) |

Inline is how the server runs now. The session slice shifted between rounds, so the deferred column is not a clean comparison. The projection is an extrapolation from per-role means.

## Reproduce

`node scripts/mcp-token-cost.mjs usage --last 20` · `raw-status` · `status-units` · `schema-mode --reps 3` · `offline` · `live` (8 sessions; add `--task report --suffix -r2` to repeat one task) · `sessions --last 20`. Outputs in `out/mcp-token-cost/`; the pre-round numbers are in `out/mcp-token-cost/round1/`.

## Changes in this round (2026-10-07)

- **Tools:** `pogo-sim` keeps 9 tools (run_standard, run_meta, status_sim, list_runs, tail_log, stop_sim, cancel_stop, resume_sim, check_oom). The other 14 (including `get_report`) moved to `pogo-sim-extra` (`mcp/server-extra.mjs`), disabled by default through `disabledMcpjsonServers` in `.claude/settings.json`. Shared helpers are in `mcp/common.mjs`.
- **ToolSearch cause:** Claude Code deferred all pogo-sim tools, costing a third turn (cache write 17,735 + read 12,272 on turn 1, 30,007 read on turn 2) on the report task.
- **What fixed it:** `"alwaysLoad": true` on `pogo-sim` in `.mcp.json`. Shrinking the schema did not (see the threshold table). First call is now the real tool on turn 1.
- **Report path:** `status_sim` on a DONE run ends with `report: <absolute html path>` and renders the report if stale. `get_report` and the report resource are in `pogo-sim-extra`.
- **Status output:** compact text, default depth 15; the duplicated JSON is gone (offline 4.3k → 0.7k tokens; full 100-gen run 5.3k → 0.9k).
- **Before and after on the report task (live FE, MCP vs Bash):** before 61,803 vs 37,117 (3 vs 2 turns); after 39,592 vs 36,994 (2 vs 2 turns). Gap fell from 24.7k to 2.6k but did not reach zero.
- **Before and after on status (live FE):** MCP 54,979 → 39,777 (3 → 2 turns); Bash 111,958 → 111,437 (5 turns).
- **Raw-status baseline:** n=15, median 454,852 FE tokens / $0.36 whole session, 4,266 tool-result tokens (offline Bash estimate 9,689).
- **alwaysLoad measured:** +1,287 FE per session that never calls a sim tool, −21.7k per session that does; about 37k FE per cycle saved against deferred.
- **Did not work:** shrinking the schema to make tools load inline (no threshold exists); disabled servers do not appear in `claude mcp list`, so "shows extra disabled" is only visible by absence; the report task still costs about 2.6k FE more over MCP and was left out as rarely used; the first version of the status comparison mixed units (whole session against tool results), so it is redone above in one unit per table, and the ordering holds in tool-result tokens.
