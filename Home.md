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
   (a Poke Genie export works too).
2. **Build** each mon at the league's CP cap, and expand the collection so each
   mon also competes as the evolutions it could become.
3. **Sample candidate teams**: 3-mon combinations drawn from your collection,
   weighted by pvpoke's ranking of each species (no duplicate species within a
   team; a shadow and its base form count as the same species).
4. **Battle** the candidates against an opponent pool, a mix of curated teams
   and weighted-random compositions from the current meta. Each matchup is a
   full 3v3 battle (shared 2-shield pool, switching, AI leads) through
   pvpoke's Training/emulate engine.
5. **Evolve** both sides. The worst candidates are culled and mutated, and the
   opponent pool evolves against them, for up to 100 generations.
6. **Rank** the final teams in an elites pass against the whole opponent field
   and write the report (`my-teams-evolve.md` and `.html`).

Nothing here reimplements Pokemon GO's damage or battle logic; every
simulated battle runs pvpoke's own vendored engine code.

## The pages

- **[Running the CLI](Running-the-CLI)** — setup, `scripts/sim.sh`, common
  flags, leagues (`--cp`), cups (`--cup`), Best Buddy mons, and parallel
  battles (`--threads`).
- **[How Scoring Works](How-Scoring-Works)** — the 3v3 battles, sampling
  weights, role priors, and the curated opponent file.
- **[Build Costs and Evolutions](Build-Costs-and-Evolutions)** — the
  Stardust/Candy/Candy XL bill on every ranked team, and how mons compete
  as the evolutions they could become.
- **[Evolutionary Team Search](Evolutionary-Team-Search)** —
  `scripts/evolve.mjs`: the genetic algorithm, the co-evolving opponent
  pool, fitness, convergence, checkpoints/resume, and `--ban`.
- **[Shared Collections](Shared-Collections)** — build a CSV of the mons two
  players can *both* field, and rank teams either of you could run.
- **[Development and Tests](Development-and-Tests)** — the test tiers and
  what to run when.
- **[MCP Server](MCP-Server)** — the `pogo-sim` tools Claude Code uses to
  launch, watch, stop, and resume runs.
- **[MCP Server Token Costs](MCP-Server-Token-Costs)** — what the MCP server
  saves against doing the same work through Bash.
- **[GPU](GPU)** — the CUDA battle engine that is on by default, `--cpu-only`, the
  CPU fallback, and the measured speed.
- **[GPU Experiments](GPU-Experiments)** — every GPU speed idea tried, with
  measurements and verdicts.
- **[Research](Research)** — the record of approaches tried and not adopted
  (Nash averaging, informativeness weights, Hoeffding races, Hyperband).

## Building the CSV from a screen recording

The video importer lives in its own repository:
**[Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv)**.
Take a screen recording of all your Pokemon with the appraisal panel open,
and it turns that video into the collection CSV this pipeline reads
(scanning is macOS only). See "Building the CSV from a screen recording" on
[Running the CLI](Running-the-CLI) for the commands.

## Known limitations / not yet implemented

- No *automatic* Best Buddy (level 51) detection. A stock Poke Genie export
  carries no Best Buddy column, so it must be added by hand (see "Best Buddy
  (level 51) mons" on [Running the CLI](Running-the-CLI)).
- Candidate teams are built with each Pokemon's pvpoke-*recommended* moveset.
  The importer can read a mon's own moves, but `evolve.mjs` has no flag to use
  them.
- The video scanner (its own repo,
  [Pokemon GO Video-to-CSV](https://github.com/Gidntsquia/pokemon-go-video-to-csv))
  is macOS-only and cannot see a Pokemon's moves, Lucky or Best Buddy status.
- Great League (default), Ultra League (`--cp 2500`), and pvpoke's cups
  (`--cup`) are supported end-to-end; the optional live usage snapshot is
  Great League only.

## Season 28 ladder research

- **[Ladder Held Out Set](Ladder-Held-Out-Set)** — the 1000 Season 28 test teams from VODs
- **[Ladder Recipe Descent](Ladder-Recipe-Descent)** — factor screen, descent and race
- **[Noise and Compute](Noise-and-Compute)** — run-to-run spread and longer runs
- **[Noise Methods](Noise-Methods)** — ways to pick a steadier team
- **[Fitness Ladder Crux](Fitness-Ladder-Crux)** — why in-run fitness tracks the ladder weakly

The VOD scraper moved to [pogo-vod-team-scraper](https://github.com/Gidntsquia/pogo-vod-team-scraper).
