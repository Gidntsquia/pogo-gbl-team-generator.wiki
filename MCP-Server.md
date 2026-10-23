# MCP Server

Source: `mcp/server.mjs`, `mcp/server-extra.mjs`, `mcp/soft-stop.mjs`, `.mcp.json`. Section numbers refer to [RUNBOOK.md](https://github.com/Gidntsquia/pogo-gbl-team-generator/blob/main/RUNBOOK.md) in the repo. Why the server is set up this way, with measurements, is on [MCP Server Token Costs](MCP-Server-Token-Costs).

`.mcp.json` registers two servers, `pogo-sim` and `pogo-sim-extra`, for Claude Code sessions in this folder only. `pogo-sim` has
no `alwaysLoad` (dropped 2026-10-22), so Claude Code defers its tools behind a `ToolSearch` turn:
only the tool names sit in context until a sim task loads them. Add `"alwaysLoad": true` to its
entry to load the schemas inline on turn 1 instead (see MCP-Server-Token-Costs for when that pays). `pogo-sim-extra` is off by default
via `disabledMcpjsonServers` in `.claude/settings.json`; to use it for a session, remove it
from that list (or run `/mcp` and enable it). Every launch is detached, so closing the session
never kills a sim.

`pogo-sim` also sends a one-line server instruction (into the system prompt) telling the model to use these tools, not Bash, to launch, watch, stop or resume a sim: not `scripts/sim.sh` or `chain.sh`, not `tail`/`grep` of `out/evolve-*.log`, not `kill`.

## pogo-sim

Deferred behind `ToolSearch`. It holds the tools used in 4+ of the last 20 sessions, plus the run lifecycle tools.

| tool | RUNBOOK counterpart |
|---|---|
| `run_standard`, `run_meta` | section 3 `scripts/sim.sh [--meta]` (`dry_run` prints the command; `extra` goes after `--`) |
| `run_standard` with `chain: true` | `scripts/chain.sh`: meta-vs-meta run → per-cup curated file (`data/meta-teams-community-<cup>.json`) → standard run on `csv`, same cup. Needs `name` and `cup`; `generations` caps both runs; `ban`, `cp`, `hours`, `quick` are rejected. Separate meta caps, `--candidates` and `--opponents` need `scripts/chain.sh`. State in `out/chain-<name>.json`; resume with `resume_sim` |
| `status_sim`, `tail_log` | `sim.sh status`, `tail -f`, section 2. `status_sim` needs no name: it picks the live run, or the most recently launched one if several are live. One call returns the run header (state, generation, s/gen, ETA, memory) plus top candidate teams, candidate mons, opponent teams, and opponent mons (`teams` default 15, `mons` default 5). On a DONE run it ends with `report: <abs html path>` (renders if stale). |
| `list_runs` | `sim.sh status`. Lists live and stopped runs (name, state, gen, last log line); DONE runs and finished chains are only counted unless `all: true` |
| `stop_sim` (`after_generation` / `hard`), `cancel_stop` | section 4; soft stop = detached `mcp/soft-stop.mjs` (polls every 10 s, SIGTERM after the next checkpoint) |
| `resume_sim` | section 4 resume; flags rebuilt from the checkpoint `config`, non-fingerprint flags from `out/evolve-NAME/launch.json` |
| `check_oom` | earlyoom journal grep |

## pogo-sim-extra

Off by default. Setup checks, raw runs, analysis scripts, and collection builders.

| tool | RUNBOOK counterpart |
|---|---|
| `get_report` | builds the HTML report of a finished run (if missing or stale), returns only its path (rarely used, so not in `pogo-sim`) |
| `preflight`, `smoke_test`, `check_sim` | section 1 checks, `--quick` trial, `evolve.mjs --check` |
| `run_raw` | bare `node scripts/evolve.mjs` recipe; any `--help` flag, typos rejected with a suggestion |
| `list_collections` | section 2 |
| resource `pogo-sim://runs/{name}/report.html`, `render_report`, `chart_top_teams`, `fitness_sides`, `symmetry_gap`, `build_curated_from_meta` | section 5 |
| `build_shared_collection`, `build_meta_collection`, `refresh_usage` | section 6 |
