Feed in your Pokemon GO collection (a Poke Genie CSV export, or a simple
generic CSV) and get back a ranked list of the best **GO Battle League** teams
of 3 you can build from *your own* Pokemon — ranked by running real, full
**3v3 team battles** against a pool of current meta teams, using
[pvpoke](https://pvpoke.com)'s own battle simulator (vendored and executed
headlessly, never reimplemented). Great League (CP ≤ 1500) is the default;
Ultra League runs with `--cp 2500`.

## The pipeline

1. **Import** your collection CSV into normalized Pokemon (species, IVs,
   shadow/purified/lucky/Best Buddy flags). To make the CSV, record a video
   of all your Pokemon with the appraisal panel open and run it through the
   importer in
   [Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv)
   (a Poke Genie export works too — see below).
2. **Score** every one of your Pokemon 1v1 against a slice of the meta
   (weighted across the 0/1/2-shield scenarios) using pvpoke's real battle
   simulator. This 1v1 score is used only to prune your collection down to
   a manageable candidate pool — it is not the final ranking.
3. **Build candidate teams.** By default these are *sampled*: 3-mon
   combinations drawn from a wide pool of your Pokemon, weighted so a mon
   that scores well in your own 1v1 matrix *and/or* is a current
   meta staple lands on more candidate teams (no duplicate species
   within a team; a shadow and its base form count as the same species).
   `--exhaustive` switches to the older behavior: every combination of 3
   from your top-`topK`-scoring Pokemon.
4. **Battle each candidate team** against a pool of opponent teams — by
   default a mix of curated/community presets plus weighted-random
   compositions from the current meta; `--exhaustive` uses only the fixed
   curated list. Each matchup is a full 3v3 team battle (shared 2-shield
   pool, switching, AI leads) across all 9 lead-matchup pairings, via
   pvpoke's Training/emulate engine.
5. **Rank** candidate teams by mean win rate across all those battles
   (tiebreak: mean surviving-HP margin), and write a report.

Nothing here reimplements Pokemon GO's damage or battle logic — every
simulated battle runs pvpoke's own vendored engine code.

## The pages

- **[Running the CLI](Running-the-CLI)** — setup, usage, every flag, leagues
  (`--cp`), Best Buddy mons, current-moves mode, tuning the search, and
  parallel battles (`--threads`).
- **[How Scoring Works](How-Scoring-Works)** — the 1v1 pruning matrix, the
  3v3 ranking, sampling weights, role priors, and the community team file.
- **[Build Costs and Evolutions](Build-Costs-and-Evolutions)** — the
  Stardust/Candy/Candy XL bill on every ranked team, and how mons compete
  as the evolutions they could become.
- **[Evolutionary Team Search](Evolutionary-Team-Search)** —
  `scripts/evolve.mjs`: the genetic algorithm, the co-evolving opponent
  pool, fitness modes, convergence, checkpoints/resume, and `--ban`.
- **[Shared Collections](Shared-Collections)** — build a CSV of the mons two
  players can *both* field, and rank teams either of you could run.
- **[Development and Tests](Development-and-Tests)** — the test tiers and
  what to run when.

## Building the CSV from a screen recording

The video importer lives in its own repository:
**[Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv)**.
Take a screen recording of all your Pokemon with the appraisal panel open,
and it turns that video into the collection CSV this pipeline reads
(scanning is macOS only). See "Building the CSV from a screen recording" on
[Running the CLI](Running-the-CLI) for the commands.

## Known limitations / not yet implemented

- No *automatic* Best Buddy (level 51) detection — a stock Poke Genie
  export carries no Best Buddy column, so it must be added by hand (see
  "Best Buddy (level 51) mons" on [Running the CLI](Running-the-CLI)) for
  those mons to be scored/built at level 51.
- Teams are built and scored using each Pokemon's pvpoke-*recommended*
  moveset by default — pass `--current-moves` to use each mon's actual
  currently-learned moves instead (see "Current-moves mode" on
  [Running the CLI](Running-the-CLI)); moves that don't resolve fall back
  to recommended with a warning.
- The video scanner (its own repo,
  [Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv))
  is macOS-only and cannot see a Pokemon's moves, Lucky or Best Buddy status.
- Great League (default) and Ultra League (`--cp 2500`) are both supported
  end-to-end; the community-curated opponent teams and the optional live
  usage snapshot are Great League only (see "Leagues (`--cp`)" on
  [Running the CLI](Running-the-CLI)).
