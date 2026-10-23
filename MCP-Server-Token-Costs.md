# MCP Server Token Costs 🔌

## Verdict

> **Update 2026-10-22:** `alwaysLoad` is now off and the tools are deferred. On real sessions it pays only if about 65% of them use the tools, and only about 8 of 42 did. See "Changes on 2026-10-22" at the end.

**Use the `pogo-sim` MCP server, with `"alwaysLoad": true` (as `.mcp.json` had it until 2026-10-22).** Against doing the same sim work through Bash it saves about 80,000 tokens (about $0.15) per work cycle. About 37,000 of that comes from `alwaysLoad` alone. Turning it off makes you pay an extra lookup turn on every session that touches a sim, and that costs more than the schema it saves.

Units: "FE tokens" are the whole-session input and output the model is billed for, weighted by token class. Dollar figures are for Sonnet 5.5. Most cells are one run, so sizes are noisy; the signs are not. The cycle totals are extrapolations from per-session measurements.

The one place MCP does not win is the report task (`get_report`): it is rare, so it was left out and lives in the optional `pogo-sim-extra` server.

The rest of the page is the evidence, in the order you need it:

1. What the server offers (which tools, and why only those)
2. The problem: by default Claude Code hides the tools behind a lookup turn
3. The fix: `alwaysLoad`, what it costs and what it saves
4. Per-task result: MCP against Bash
5. Status checks, compared in one unit
6. Per-cycle total
7. Reproduce, and what changed this round

## 1. What the server offers 🔍

I mapped every Bash call (and every `mcp__pogo-sim__` call) in your last 20 sessions to the tool that would replace it. A tool is kept if it was used in 4+ sessions, or if it is a sim lifecycle tool you asked to keep. Everything else moved to `pogo-sim-extra`, which is off by default (RUNBOOK says how to turn it on).

Each Bash call, and each `mcp__pogo-sim__` call, is mapped to the tool that replaces it by command pattern (`node scripts/mcp-token-cost.mjs sessions --last 20`). Kept = used in 4+ sessions, or a lifecycle tool kept because you said "probably just the sim lifecycle".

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

`run_standard`, `run_meta`, `resume_sim` and `cancel_stop` have under 4 sessions and are kept by the lifecycle decision, not by count. Everything else moved to `pogo-sim-extra`, which is off by default (see RUNBOOK).


## 2. The problem: tools are hidden by default 🧪

Claude Code defers MCP tools behind a `ToolSearch` call. In the first measurement the report task took three turns: turn 1 looked the tool up (17,735 tokens written to cache, 12,272 read), turn 2 called it, turn 3 answered. The Bash version took two turns. The tool's own result was about 200 tokens, so the whole cost was the extra turn. Status checks showed the same pattern.

I expected a schema-size threshold under which tools load inline. There is none in this Claude Code (2.1.293):

| tools/list size | result |
|---|---|
| 23 tools, 9,901 chars | deferred |
| 9 tools, 3,679 chars | deferred |
| 9 tools, 3,524 chars, no parameter prose | deferred |
| 1 tool, about 100 chars | deferred |
| `"alwaysLoad": true` on the server, any size | inline |
| `ENABLE_TOOL_SEARCH=false`, any size | inline |

So shrinking the schema cannot remove the lookup turn. `alwaysLoad` can.

## 3. The fix: alwaysLoad, and what it costs ⚖️

`alwaysLoad` sends the 9-tool schema (1,881 tokens) on every turn, but the first call is the real tool on turn 1. Measured on Sonnet 5.5 with `--strict-mcp-config`, steady-state cache (the first run of each set was a cold-cache outlier and is left out):

| session | no MCP | always-loaded | deferred | always-loaded minus deferred |
|---|---:|---:|---:|---:|
| never calls a sim tool, FE | 23,607 | 24,894 | 23,724 | +1,170 |
| status check, FE | n/a | 39,705 (2 turns) | 61,425 (3 turns) | −21,720 |

Always-loaded costs about 1.3k per session that never uses a sim tool and saves about 21.7k on each that does. It wins as soon as more than about 5 percent of sessions use a sim tool. In your last 20 sessions, 9 of 19 non-empty ones did (planner 2 of 3, worker and interactive 5 of 11, evaluator 2 of 5). The deferred cell is a single run.

## 4. Per-task result: MCP against Bash 📊

Whole-session FE tokens with the server always-loaded, one run per cell, same task done both ways:

| task | MCP | Bash | MCP saves |
|---|---:|---:|---:|
| launch a smoke run | 65,283 | 137,284 | 72,001 |
| status of a smoke run | 39,777 | 111,437 | 71,660 |
| stop and resume | 206,310 | 211,011 | 4,701 |
| report | 39,592 | 36,994 | **−2,598 (MCP costs more)** |

Why report loses: the 1,881-token schema is read on every turn, and the path-only reply is larger than the Bash `ls`. It is the rarest task (3 of 20 sessions), so it was not optimised and no fix is claimed. Live Bash cells swing a lot between rounds (launch was 88k, now 137k) because each is a single run; the saving on each row is the comparison, not either column alone.

## 5. Status checks in one unit 📈

Status is the most common sim task, and you often ask for it raw ("Report on sim status"). The table has 15 such sessions (Bash only, read-only aggregates, first message matching "Report on … status" or "Check … status"). Both tables use one unit each.

Tool-result tokens the model read:

| status way | tokens |
|---|---:|
| offline Bash estimate (full checkpoint + log tail) | 9,689 |
| raw-status sessions, median of 15 | 4,266 |
| live Bash session | 1,303 |
| offline MCP estimate | 722 |
| live MCP session | 275 |

Whole-session FE tokens:

| status way | FE tokens |
|---|---:|
| raw-status sessions, median of 15 ($0.36) | 454,852 |
| live Bash session (5 turns) | 111,437 |
| live MCP session (2 turns) | 39,777 |

Reading: raw sessions read less than the offline Bash estimate (4,266 against 9,689) because real sessions grep rather than dump. MCP is smaller still, and a status check over MCP costs about 72k FE less than the same check over Bash. The raw sessions are far costlier (median 11 turns, 7 Bash calls, mixed models) than either controlled run, so the real-world saving is likely larger than the controlled one.

## 6. Per-cycle total 📅

One cycle is 1 planner, about 1.8 workers and 1 evaluator session, taken from your last 20 sessions. Per-session means applied to those counts, positive means MCP is cheaper:

| role | MCP saves against Bash, FE | alwaysLoad saves against deferred, FE |
|---|---:|---:|
| planner | 8,138 | 13,311 |
| worker | 54,149 | 15,955 |
| evaluator | 17,428 | 7,518 |
| **cycle total** | **79,714 ($0.15)** | **36,785** |

The second column is the measured idle and tool-using costs from section 3 times the cycle's session mix. This is the sentence the Verdict rests on.

## 7. Reproduce

`node scripts/mcp-token-cost.mjs offline` (four tasks both ways on smoke-size sims, tokenized) · `sessions --last 20` (reads session logs, read only) · `live` (fresh `claude -p` sessions; `--run NAME`) · `live-clean` (removes the `mcp-cost-*` test runs). Outputs go to `out/mcp-token-cost/`.

## Changes in this round (2026-10-07)

- **Tools:** `pogo-sim` keeps 9 tools (run_standard, run_meta, status_sim, list_runs, tail_log, stop_sim, cancel_stop, resume_sim, check_oom). The other 14 (including `get_report`) moved to `pogo-sim-extra` (`mcp/server-extra.mjs`), disabled by default through `disabledMcpjsonServers` in `.claude/settings.json`. Shared helpers are in `mcp/common.mjs`.
- **ToolSearch cause:** Claude Code deferred all pogo-sim tools, costing a third turn (cache write 17,735 + read 12,272 on turn 1, 30,007 read on turn 2) on the report task.
- **What fixed it:** `"alwaysLoad": true` on `pogo-sim` in `.mcp.json`. Shrinking the schema did not (see the threshold table). First call is now the real tool on turn 1.
- **status_sim defaults (2026-10-07):** needs no name. One live run is used; with several live, the most recently launched wins (`launch.json.at`, then checkpoint `runStartedAt`, then run-dir mtime) and the rest are listed as `other live:`. No live run and no name is an error listing every run. Depth is 15 candidate teams / 5 candidate mons / 15 opponent teams / 5 opponent mons (params `teams`, `mons`), mons ranked by representation %. A checkpoint with fewer rows prints what it has plus `(N of M available in this checkpoint)`. Checkpoints now keep 15 `topTeams` (older ones hold 10).
- **Report path:** `status_sim` on a DONE run ends with `report: <absolute html path>` and renders the report if stale. `get_report` and the report resource are in `pogo-sim-extra`.
- **Status output:** compact text, default depth 15; the duplicated JSON is gone (offline 4.3k → 0.7k tokens; full 100-gen run 5.3k → 0.9k).
- **Before and after on the report task (live FE, MCP vs Bash):** before 61,803 vs 37,117 (3 vs 2 turns); after 39,592 vs 36,994 (2 vs 2 turns). Gap fell from 24.7k to 2.6k but did not reach zero.
- **Before and after on status (live FE):** MCP 54,979 → 39,777 (3 → 2 turns); Bash 111,958 → 111,437 (5 turns).
- **Raw-status baseline:** n=15, median 454,852 FE tokens / $0.36 whole session, 4,266 tool-result tokens (offline Bash estimate 9,689).
- **alwaysLoad measured:** +1,287 FE per session that never calls a sim tool, −21.7k per session that does; about 37k FE per cycle saved against deferred.
- **Did not work:** shrinking the schema to make tools load inline (no threshold exists); disabled servers do not appear in `claude mcp list`, so "shows extra disabled" is only visible by absence; the report task still costs about 2.6k FE more over MCP and was left out as rarely used; the first version of the status comparison mixed units (whole session against tool results), so it is redone above in one unit per table, and the ordering holds in tool-result tokens.

## Changes on 2026-10-22

An audit of the 5 days from 2026-10-17 to 2026-10-22 (Eastern) found the tool list had grown and the server was called far less often than expected.

- **Tool list:** `run_chain` (added 2026-10-21, 881 chars) was folded into `run_standard` as `chain: true` (about 128 chars). With a new 151-char server instruction, `tools/list` went from 10 tools / 4,977 chars to 9 tools / 4,272 chars.
- **`list_runs`:** returned 15,133 chars for 334 runs, almost all DONE, and was the largest MCP result in the window. DONE runs are now only counted unless `all: true`; the same call returns 488 chars.
- **Why the server was called rarely:** it had no server instructions, and no tool description said to use it instead of Bash. Worker sessions tailed `out/evolve-*.log` (25 and 13 times in two sessions) and used `kill` where `status_sim` and `stop_sim` fit. The rest of the Bash sim work was GPU study batch scripts (several `sim.sh` runs in a row under a GPU lock), which no tool covers. Fix: the server instruction above.
- **alwaysLoad break-even, revised:** section 3 measured 2–3 call test sessions, where a session that never uses the tools pays about 1.3k FE for the schema, so the break-even was about 5% of sessions using the tools. Real sessions in the window averaged about 45 model calls, and the schema is re-read on every call, so a non-using session paid about 98k FE (89k of it removable by deferring). The lookup turn that alwaysLoad saves costs about 47k FE at those sessions' context size, not the 21.7k measured on short sessions. Break-even: 89 / (89 + 47) ≈ 65% of sessions using the tools. In the window about 8 of 42 main sessions touched a sim. At that rate deferring is cheaper, so `alwaysLoad` was dropped from `.mcp.json` the same day. Turn it back on if most sessions start using the tools.
