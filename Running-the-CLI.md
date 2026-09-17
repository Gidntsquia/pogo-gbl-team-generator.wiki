## Setup

Requires Node ≥ 18.

```bash
npm run setup   # or: bash scripts/setup.sh
```

This clones a pinned, read-only, sparse copy of pvpoke's engine and data
into `vendor/pvpoke` (gitignored — this step is required after every fresh
clone; there are no other npm dependencies to install).

## Usage

```bash
node src/cli.js path/to/your-export.csv
```

To build the collection CSV, take a screen recording of all your Pokemon with
the **appraisal panel open** and run it through the video importer — see
"Building the CSV from a screen recording" just below. Alternatively, export
your collection from **Poke Genie** (Settings → Export → CSV) and point the
CLI at that file. A simple generic CSV also works — see
`fixtures/sample-generic.csv` for the minimal column set
(`name,atk,def,sta,shadow,level,cp`).

This prints a terminal summary of the top recommended teams and writes a
full Markdown report to `out/report.md` (ranked teams, win% vs each meta
team, best lead per team, hardest opposing matchups, and a per-Pokemon 1v1
score appendix), plus a self-contained `out/report.html` with the same
content in the podium presentation — a podium hero for the top 3 teams, an
animated race chart of each team's cumulative win rate through the opponent
gauntlet, and a medal detail card per ranked team (no build step, no
external CSS/JS — just open the file).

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
node src/cli.js scanned.csv
```

See that repo's README for what it reads, how it verifies every row against
pvpoke's CP math, and its limitations (it cannot see moves, Lucky or Best
Buddy status).

## Options

```
node src/cli.js <collection.csv> [options]

  --cp N             CP cap / league: 1500 (Great, default) or 2500 (Ultra)
  --cup ID           pvpoke cup id, e.g. willpower           (default all)
  --top N            teams to show in the report        (default 5)
  --score-meta S     meta size used for 1v1 pruning      (default 20)
  --difficulty D     AI difficulty 0-3 (3 = strongest)   (default: engine default)
  --exclude a,b      species ids to exclude from teams   (default: none)
  --out PATH         Markdown report output path         (default out/report.md)
  --html PATH        HTML report output path              (default out/report.html)
  --no-html          skip writing the HTML report
  --current-moves    use each mon's own CSV moveset instead of recommended
  --no-evolutions    score mons only in the form you own (never evolve them)
  --threads N        run battles across N worker threads     (default: serial)
  --help             print this help and exit

Sampling (default path):
  --candidates N     candidate teams to sample             (default 15)
  --opponents M      opponent teams to sample               (default 7)
  --pool P           user-mon pool sampled from             (default 30)
  --seed S           PRNG seed (reproducible)                (default a fixed built-in string)
  --curated-ratio R  fraction of opponents from curated pool (default 0.4)

Exhaustive path (opt-in):
  --exhaustive       use C(topK,3) candidates + a fixed curated opponent list
  --topK K           candidate pool size (best-scoring)  (default 5, exhaustive only)
  --meta M           number of opponent meta teams       (default 5, exhaustive only)
```

Try it on the bundled fixture:

```bash
node src/cli.js fixtures/sample-pokegenie.csv
```

## Leagues (`--cp`)

Great League (CP ≤ 1500) is the default. Pass `--cp 2500` for **Ultra
League**:

```bash
node src/cli.js fixtures/sample-pokegenie.csv --cp 2500
```

The cap reaches every layer of the pipeline: your mons are built at the
highest level that stays under it, the 1v1 pruning meta comes from pvpoke's
matching meta group (`groups/great.json` at 1500, `groups/ultra.json` at
2500), usage weights and sampled-opponent movesets come from that cap's
rankings file, curated opponent teams come from pvpoke's GO Battle League
presets for that cap, and the 3v3 battles themselves run at it. The report
is labelled with the league and its Settings line carries `cp=2500`.

Two league-specific notes:

- **Community teams are Great League only.** `data/meta-teams-community.json`
  is a set of teams top players recommended for Great League play, so it is
  left out of the opponent pool at any other cap — an Ultra League run faces
  pvpoke's Ultra presets plus weighted-random Ultra compositions instead.
- **A refreshed usage snapshot is Great League only.**
  `scripts/refresh-usage.mjs` fetches pvpoke's live *Great League* rankings,
  and the snapshot it writes records `cp: 1500`. A `--cp 2500` run ignores
  it (with a one-line note on stderr) and uses the vendored Ultra rankings.

pvpoke also ships data for CP 500 (Little Cup) and 10000 (Master League), so
`--cp 500` and `--cp 10000` run too — they are simply less exercised than the
two above.

## Cups (`--cup`)

`--cp` alone always runs the open format at that cap ("all" cup). Pass
`--cup ID` to restrict a run to one of pvpoke's cups instead — most take a
`--cp 1500` cap alongside them, since the great majority of cups are Great
League:

```bash
node src/cli.js fixtures/sample-pokegenie.csv --cup willpower
```

`ID` is pvpoke's own id for the cup (the file name under
`vendor/pvpoke/src/data/gamemaster/cups/`, e.g. `willpower`), not its display
title. An unrecognized id, or a cup pvpoke doesn't ship rankings for, fails
fast and lists every valid `cup:cp` pair it found instead of silently falling
back to the open format.

A cup changes two things, both automatically:

- **Eligibility.** Every owned mon (after evolution expansion — an owned
  Ralts is still checked as the Gallade or Gardevoir it could become, not
  just as Ralts) is checked against the cup's own include/exclude rules
  before it is allowed onto a candidate team. Anything the cup bans — by
  species, form, or a CP floor the cup enforces (Willpower Cup's is 500) —
  is dropped and gets one line in the report's warnings section
  (`<name> (<speciesId>): not eligible for <cup title>`). If fewer than 3 of
  your mons survive, the run fails outright rather than producing a
  0-or-1-mon "team".
- **The opponent side.** Curated presets, usage weights, and role priors all
  switch to that cup's own vendored data, so the opponents your teams face
  are drawn from the cup's actual meta rather than Great League's.

The report title, its Settings line (`cup=willpower`), and `scripts/evolve.mjs`'s
log/report headers all carry the cup through so a saved report says which
format it was run under.

## Best Buddy (level 51) mons

Poke Genie's CSV export doesn't carry a Best Buddy column, so the importer
can't tell which of your Pokemon are eligible for the extra Best Buddy level
(51, one level above the normal cap of 50) purely from a stock export. If
you want a Best Buddy mon scored and built at its true level-51 potential,
add the column yourself before running the CLI:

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

## Current-moves mode (`--current-moves`)

By default every Pokemon is scored and battled with pvpoke's own
*recommended* Great League moveset for that species — not necessarily the
moveset it actually has TM'd in-game. Pass `--current-moves` to use each
mon's real moveset instead, read straight from your collection CSV:

- **Poke Genie CSV**: already carries `Quick Move`, `Charge Move`, and
  `Charge Move 2` columns in a stock export — nothing to add.
- **Generic CSV**: add `fast move`, `charged move 1`, and (optionally)
  `charged move 2` columns with the move's display name (e.g. `Ice Beam`).

Move names are matched against that *specific* Pokemon's own legal move
pool in the vendored gamemaster (not a global name lookup — a couple of
move names collide across species with a different underlying move, e.g.
Aegislash's signature Charged "Air Slash" isn't the same move as the common
Fast "Air Slash"), so a typo'd or illegal move name simply fails to match
rather than silently picking the wrong move.

Reliability note: if a mon's move names don't resolve (missing columns,
a typo, a move that species can't actually learn), it is **never dropped**
— it falls back to pvpoke's recommended moveset for that mon, and a note is
added to the report's collection warnings so you can see which mons fell
back. `--current-moves` only changes *which* moveset is used; nothing else
about scoring or battling changes.

## Tuning the search (speed vs. thoroughness)

**Sampled (default) path:** total 3v3 battles run = `--candidates ×
--opponents × 9 lead pairings`. The defaults (`candidates=15`,
`opponents=7` → 15 × 7 × 9 = 945 battles) finish in about 2 minutes on a
typical machine. Runtime grows roughly linearly with `--candidates` /
`--opponents`, so both can be raised more freely than `--topK` below.
`--pool` only controls how wide a Pokemon pool candidates are sampled
from — raising it doesn't change the battle count.

**Exhaustive (`--exhaustive`) path:** total 3v3 battles run = `C(topK, 3)
candidate teams × meta teams × 9 lead pairings`. The defaults (`topK=5`,
`meta=5` → 10 candidate teams × 5 meta teams × 9 = 450 battles) finish in
about a minute. Raising `--topK` grows the candidate pool
*combinatorially* — `--topK 10` is `C(10,3) = 120` candidate teams — so
raise it gradually.

`--score-meta` (both paths) only affects the cheaper 1v1 pruning pass used
to pick which Pokemon are even eligible for the candidate pool.

## Performance: parallel battles (`--threads`)

3v3 battles are CPU-bound and independent of each other, so they can run
across multiple OS threads with no change to the battle math itself — every
battle still runs unmodified pvpoke engine code, just on more cores at once.

```bash
node src/cli.js fixtures/sample-pokegenie.csv --threads 4
node scripts/tournament.mjs fixtures/sample-pokegenie.csv --threads 4
```

- `src/cli.js --threads N` runs the whole battle set for a single CLI
  invocation through one worker pool. Omit it for serial (the default).
- `scripts/tournament.mjs --threads N` (for large offline/overnight runs —
  see its own `--help`) defaults to `max(1, cpus - 1)` already; pass
  `--threads 1` to force serial.
- Either way, the *same* `(seed, threads)` reproduces the exact same battle
  results every run — and so does a *different* thread count, and so does
  serial. What a result depends on is its own spec and seed, nothing else.
  (Which worker runs which battle is not fixed: workers take a contiguous
  chunk each and then steal from whoever is furthest behind, so nobody sits
  idle waiting on a straggler. Nothing observable depends on the assignment —
  see `src/engine/parallel.js`'s "Tail work-stealing".)
- A threaded run's results are **bit-identical** to a serial run's, not just
  rank-equivalent — several distinct reused-instance state-leak mechanisms
  that used to cause rare cross-run drift (see `src/engine/README.md`'s
  "Resolved: battle order and reused-instance state" section for the full
  history) are all fixed. `--threads` trades nothing for its wall-clock
  speed; it is not an approximation of the serial path.

`scripts/bench.mjs` measures raw battle throughput if you want to compare
serial vs. threaded speed on your own machine before committing to a large
run — see `src/engine/README.md`'s "Parallel battles" section for how to
read its output, including the `--batches` mode that shows the persistent
worker pool's boot-cost amortization across repeated batches (the pattern
`scripts/tournament.mjs` and large multi-call runs actually use).
