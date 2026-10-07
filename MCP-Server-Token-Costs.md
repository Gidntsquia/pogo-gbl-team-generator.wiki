# MCP Server Token Costs 🔌

This page measures what the project-scoped `pogo-sim` MCP server (`mcp/server.mjs`) costs and saves against plain Bash for sim operations, as of 2026-10-07 after the slimming round. "Old" is the same-day measurement of the 23-tool server; "new" is the 9-tool server. Sign rule: a positive "MCP saves" means MCP was cheaper; a negative one means MCP cost more.

**Bottom line.** The slimmed server saves tokens on status, launch and a per-cycle basis, but does **not** beat Bash on the report task: live, MCP cost 39,592 FE tokens against 36,994 for Bash (2.6k more, 7%), and four earlier repeats showed the same 2.7k to 3.3k gap. Per plan→worker→eval cycle the server saves about 79,700 FE tokens ($0.15) with tools loaded inline (how it now runs); the old server saved 1,900 FE ($0.05) in the same inline mode and 222,000 FE ($0.26) when its schema was deferred. Per-cycle values are extrapolations, not measurements.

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
| get_report | 3 | 3 | no | moved to extra |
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

## Why the report task cost more than no server, and the fix 🧪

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

After the fix the report task still loses by about 2.6k FE, for two reasons: the inline schemas (about 1,900 tokens) are read on both turns, and `status_sim` (the new report path, since `get_report` moved to extra) returns 361 tokens against 248 for the Bash `ls` and `echo`. The user's trust check "MCP report live ≤ Bash report live" is **not met**.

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

## Raw "status" sessions: what asking for a status costs today 📈

Sessions whose first message starts "Report on … status" or "Check … status" (n = 15, Bash only, whole session, read-only aggregates): median **454,852 FE tokens / $0.36**, mean 491,362 FE / $0.51. Reproduce: `node scripts/mcp-token-cost.mjs raw-status`.

| status cost | FE tokens |
|---|---:|
| offline Bash estimate (tool results only) | 9,557 |
| live Bash session (synthetic, Sonnet 5.5) | 112,780 |
| raw-status median, n=15 (real sessions) | 454,852 |
| live MCP session | 39,691 |

The expected ordering "raw status cheaper than the offline Bash estimate" is **not what the data shows**, and the comparison is not like for like: the offline figure counts only tool-result tokens, the raw-status figure is a whole session (system prompt, project instructions, every turn). Real status requests ran on a mix of Sonnet, Opus 5.5 and one Fable with a median of 11 turns and 7 Bash calls, against 5 turns and 4 calls in the synthetic task. Against the live Bash session, MCP status is 73k FE cheaper; against the raw-status median it is about 415k cheaper.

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

`node scripts/mcp-token-cost.mjs usage --last 20` · `raw-status` · `offline` · `live` (8 sessions; add `--task report --suffix -r2` to repeat one task) · `sessions --last 20`. Outputs in `out/mcp-token-cost/`; the pre-round numbers are in `out/mcp-token-cost/round1/`.

## Changes in this round (2026-10-07)

- **Tools:** `pogo-sim` keeps 10 tools (run_standard, run_meta, status_sim, list_runs, tail_log, stop_sim, cancel_stop, resume_sim, check_oom, get_report). The other 13 moved to `pogo-sim-extra` (`mcp/server-extra.mjs`), disabled by default through `disabledMcpjsonServers` in `.claude/settings.json`. Shared helpers are in `mcp/common.mjs`.
- **ToolSearch cause:** Claude Code deferred all pogo-sim tools, costing a third turn (cache write 17,735 + read 12,272 on turn 1, 30,007 read on turn 2) on the report task.
- **What fixed it:** `"alwaysLoad": true` on `pogo-sim` in `.mcp.json`. Shrinking the schema did not (see the threshold table). First call is now the real tool on turn 1.
- **Report path:** `status_sim` on a DONE run ends with `report: <absolute html path>` and renders the report if stale. `get_report` (path only) is in core; the report resource moved to extra.
- **Status output:** compact text, default depth 15; the duplicated JSON is gone (offline 4.3k → 0.7k tokens; full 100-gen run 5.3k → 0.9k).
- **Before and after on the report task (live FE, MCP vs Bash):** before 61,803 vs 37,117 (3 vs 2 turns); after 39,592 vs 36,994 (2 vs 2 turns). Gap fell from 24.7k to 2.6k but did not reach zero.
- **Before and after on status (live FE):** MCP 54,979 → 39,777 (3 → 2 turns); Bash 111,958 → 111,437 (5 turns).
- **Raw-status baseline:** n=15, median 454,852 FE tokens / $0.36.
- **Did not work:** shrinking the schema to make tools load inline (no threshold exists); disabled servers do not appear in `claude mcp list`, so "shows extra disabled" is only visible by absence; the report trust check (MCP ≤ Bash) still misses by 2.6k FE; the ordering "raw status cheaper than offline Bash" does not hold, for the unit reason above.

## Follow-up: report task, second fix (2026-10-07)

Turn-by-turn, the MCP report session against its Bash twin: turn 1 read 13,869 cached tokens against 12,260 and turn 2 read 31,143 against 29,543, so the inline schema costs about 1.6k per turn; the MCP result (361 tokens of `status_sim` text) wrote 492 new tokens against 232 for `ls`. Output was a few tokens either way, and the agent never read the HTML. Fix: `get_report` returns to `pogo-sim` as a path-only tool (builds the report if missing or stale, result is one line). Three paired live runs afterwards (MCP vs Bash FE): 31,377 vs 37,054, 50,276 vs 71,572 (Bash took 3 turns), 50,276 vs 47,519. MCP was cheaper in two of three; the loss is the fixed ~1.6k-per-turn schema, and cold-cache runs swing both sides by 10k+. The tool list is now 10 tools.
