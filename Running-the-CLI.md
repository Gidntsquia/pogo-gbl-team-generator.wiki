## Setup

Requires Node ≥ 18.

```bash
npm run setup   # or: bash scripts/setup.sh
```

This clones a pinned, read-only, sparse copy of pvpoke's engine and data
into `vendor/pvpoke` (gitignored — this step is required after every fresh
clone; there are no other npm dependencies to install).

## Usage

The normal way to start a run is `scripts/sim.sh`, which wraps
`scripts/evolve.mjs` with the settings real runs use and detaches it into the
background:

```bash
scripts/sim.sh path/to/your-export.csv --name mine --threads 4 --hours 1
scripts/sim.sh status        # lists runs, live pids, and checkpoint progress
```

To build the collection CSV, take a screen recording of all your Pokemon with
the **appraisal panel open** and run it through the video importer (see
"Building the CSV from a screen recording" below). Alternatively, export
your collection from **Poke Genie** (Settings → Export → CSV). A simple
generic CSV also works; see `fixtures/sample-generic.csv` for the minimal
column set (`name,atk,def,sta,shadow,level,cp`). Blank IV cells resolve to
pvpoke's default spread for the league.

A run writes to `out/evolve-<name>/`: per-generation checkpoints, a log
(`out/evolve-<name>.log`), and when it finishes `my-teams-evolve.md` and
`my-teams-evolve.html`. The report lists the ranked teams with win% against the
final opponent field, safe swaps, hardest opponents, and build costs; the
HTML version adds the podium and an animated race chart. To re-render the
reports from a finished run without simulating anything again (after a
report-template fix), run `node scripts/render-report.mjs out/evolve-<name>`.

### `sim.sh` options

```
scripts/sim.sh <collection.csv> [options] [-- extra evolve.mjs flags]
scripts/sim.sh --meta [options]          meta-vs-meta run, no collection

  --name NAME       run name -> out/evolve-NAME/       (default <csv-stem>-<HHMM>)
  --cp N            CP cap / league                    (default 1500)
  --cup NAME        pvpoke cup id, e.g. willpower, retro
  --ban a,b         species banned format-wide, both sides
  --generations G   generation cap                     (default 100)
  --population N    GA population                      (default 300)
  --hours H         wall-clock budget
  --threads N       worker threads                     (default 8)
  --fg              run in the foreground
  --dry-run         print the evolve.mjs command and exit
```

The launcher adds `--config recipes/standard.json`, which holds the baseline
settings (120 opponents per generation, 15 elites, fitness weights, core
rivalry 0.2). Anything else is passed through to `evolve.mjs`; flags that take
a value go after `--`. Resuming a run needs the exact same flag set it started
with, otherwise `evolve.mjs` refuses on a config mismatch. The repo's
`RUNBOOK.md` has the full recipes and resume notes.

To call `evolve.mjs` directly:

```bash
node scripts/evolve.mjs my.csv --cp 2500 --threads 4      # Ultra League
node scripts/evolve.mjs my.csv --deadline-minutes 30      # time-boxed search
node scripts/evolve.mjs fixtures/sample-pokegenie.csv --generations 2 --population 12 --opponents-per-gen 8 --threads 2
node scripts/evolve.mjs --help                            # every flag
```

## Building the CSV from a screen recording

The video importer lives in its own repository:
**[Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv)**.
Take a screen recording in Pokemon GO of yourself swiping through all your
Pokemon with the appraisal panel open, and it turns that video into the
collection CSV this pipeline reads (scanning is macOS only):

```bash
# in the Pokemon-GO-Video-to-CSV repo:
node scripts/scan-video.mjs my-box.mp4 --out scanned.csv
# then in this one:
scripts/sim.sh scanned.csv --name mine
```

See that repo's README for what it reads, how it verifies every row against
pvpoke's CP math, and its limitations (it cannot see moves, Lucky or Best
Buddy status).

## Options

`node scripts/evolve.mjs --help` is the authoritative flag list. The flags
most runs touch:

```
  --cp N                 CP cap / league: 1500 (Great, default) or 2500 (Ultra)
  --cup ID               pvpoke cup id, e.g. willpower               (default all)
  --population N         GA population size
  --opponents-per-gen M  opponent teams battled per generation
  --generations G        generation cap
  --seed S               PRNG seed (reproducible)
  --threads N            battle across N worker threads (default max(1, cpus-1), capped at 8)
  --deadline-minutes D   wall-clock budget
  --exclude a,b          species ids excluded from candidate teams
  --ban a,b              species banned format-wide (candidates and opponents)
  --pool P               candidate sampling pool size, in species (default: whole collection)
  --curated-ratio R      curated-vs-evolved opponent mix
  --no-evolutions        score mons only in the form you own
  --halving-rounds R     Sequential Halving rounds (default 3; 0 = off)
  --hoeffding-races      use Hoeffding Races instead of Halving (off by default;
                         --hoeffding-confidence F defaults to 0.1) -- see Hoeffding-Races
  --config PATH          JSON of {"flag-name": value} pairs applied before individual flags
  --seed-from PATH       start generation 0 from another run's checkpoint
  --out-dir DIR / --out PATH / --html PATH / --no-html
```

Battles per generation = 2 x population x opponents-per-gen (every pairing is
fought in both directions). Runtime grows linearly with each.

## Leagues (`--cp`)

Great League (CP ≤ 1500) is the default. Pass `--cp 2500` for **Ultra
League**. The cap reaches every layer of the pipeline: your mons are built at
the highest level that stays under it, usage weights and sampled-opponent
movesets come from that cap's pvpoke rankings file, and the 3v3 battles run at
it. The report's Settings line carries `cp=2500`. pvpoke also ships data for
CP 500 (Little Cup) and 10000 (Master League), so those run too; they are less
exercised.

The curated opponent file (`data/meta-teams-community.json`) carries a
top-level `"cup"` field and is used only by runs of that cup (see "The
curated opponent file" on [How Scoring Works](How-Scoring-Works)). A refreshed
usage snapshot (`scripts/refresh-usage.mjs`) is Great League only; a
`--cp 2500` run ignores it with a note on stderr and uses the vendored Ultra
rankings.

## Cups (`--cup`)

`--cp` alone runs the open format at that cap. Pass `--cup ID` to restrict a
run to one of pvpoke's cups instead:

```bash
scripts/sim.sh my.csv --name willpower-1 --cup willpower
```

`ID` is pvpoke's own id for the cup (the file name under
`vendor/pvpoke/src/data/gamemaster/cups/`), not its display title. An
unrecognized id, or a cup pvpoke doesn't ship rankings for, fails fast and
lists every valid `cup:cp` pair instead of falling back to the open format.

A cup changes two things automatically:

- **Eligibility.** Every owned mon (after evolution expansion, so an owned
  Ralts is checked as the Gallade or Gardevoir it could become) is checked
  against the cup's include/exclude rules before it can join a candidate
  team. Anything the cup bans, by species, form, or CP floor, is dropped and
  gets one line in the report's warnings. If fewer than 3 mons survive, the
  run fails.
- **The opponent side.** Curated teams, usage weights, role priors, and the
  composed-opponent movesets and species pool all switch to that cup's own
  data. Curated opponents are empty unless a curated file for the cup exists;
  then opponent quality rests on the composed half, so consider raising
  `--opponent-meta-pool` toward the cup's field size.

The report title and Settings line carry the cup name.

## Best Buddy (level 51) mons

Poke Genie's CSV export doesn't carry a Best Buddy column, so the importer
can't tell which of your Pokemon are eligible for the extra Best Buddy level
(51, one level above the normal cap of 50) purely from a stock export. If
you want a Best Buddy mon built at its true level-51 potential,
add the column yourself before running:

- **Poke Genie CSV**: add a `Best Buddy` (or `Buddy`) column and put a
  truthy value (`TRUE`, `Yes`, `Y`, or `1`) in it for each Best Buddy mon,
  blank/`FALSE`/`No` otherwise.
- **Generic CSV**: add a `bestbuddy` column with the same truthy values —
  see `mapGenericRow` in `src/importer/index.js` for the exact header
  aliases recognized (`bestbuddy`, `best buddy`, `buddy`).

The importer recognizes these headers opportunistically in both formats
(see `src/importer/index.js`); a mon without the column just defaults to
`bestBuddy: false`, matching a non-Best-Buddy Pokemon. When set, the engine
levels that mon up to 51 instead of 50 (see `buildPokemon` in
`src/engine/harness.js`), which can raise its best-possible CP-1500 IV
spread's stat product slightly.

## GPU battles

Battles run on an NVIDIA GPU by default; `--cpu-only` opts out and a missing GPU or `uv` falls back to the CPU with one log line. See [GPU](GPU).

## Performance: parallel battles (`--threads`)

3v3 battles are CPU-bound and independent of each other, so they can run
across multiple OS threads with no change to the battle math itself — every
battle still runs unmodified pvpoke engine code, just on more cores at once.

```bash
scripts/sim.sh my.csv --name mine --threads 4
```

- `--threads N` runs every generation's battles through one persistent worker
  pool. It defaults to `max(1, cpus - 1)` capped at 8, because each worker
  boots its own engine copy and more threads cost memory as well as CPU.
  Pass `--threads 1` for serial.
- The *same* `(seed, threads)` reproduces the exact same battle
  results every run — and so does a *different* thread count, and so does
  serial. What a result depends on is its own spec and seed, nothing else.
  (Which worker runs which battle is not fixed: workers take a contiguous
  chunk each and then steal from whoever is furthest behind, so nobody sits
  idle waiting on a straggler. Nothing observable depends on the assignment —
  see `src/engine/parallel.js`'s "Tail work-stealing".)
- A threaded run's results are **bit-identical** to a serial run's, not just
  rank-equivalent — several distinct reused-instance state-leak mechanisms
  that used to cause rare cross-run drift (see `src/engine/README.md`'s
  "Battle order and reused-instance state" section) are all fixed. `--threads` trades nothing for its wall-clock
  speed; it is not an approximation of the serial path.

`scripts/bench.mjs` measures raw battle throughput if you want to compare
serial vs. threaded speed on your own machine before committing to a large
run — see `src/engine/README.md`'s "Parallel battles" section for how to
read its output, including the `--batches` mode that shows the persistent
worker pool's boot-cost amortization across repeated batches (the pattern
evolve runs use).
