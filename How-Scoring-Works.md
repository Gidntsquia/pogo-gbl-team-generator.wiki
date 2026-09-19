## How teams are scored

Every ranking comes from real 3v3 battles. There is no 1v1 pruning stage;
candidate teams are sampled straight from your collection, weighted by pvpoke's
own rankings.

- **3v3 team battles** (`src/engine/teamBattle.js`, `src/teams`): pvpoke's own
  Training/emulate mode runs full team battles with switching, a shared
  2-shield pool, and AI-driven decisions between each candidate team and each
  opponent team. Each team battles at its own declared lead, and every pairing
  is fought in both directions (candidate as team A, then opponent as team A).
- **Fixed-side convention**: candidate teams are always evaluated as "team A"
  in the report's ranking pass. pvpoke's emulate engine has a small, constant
  player-1 side edge; keeping candidates on a fixed side makes that edge cancel
  out in the *relative* ranking, but it means the *absolute* win% numbers carry
  a small constant offset. Trust the ranking; treat the absolute percentages as
  directional. `docs/fitness-symmetry.md` in the repo covers the remaining
  asymmetries.
- **Fitness**: the default `battle-reality` metric blends win rate with a
  snowball term (lead exchanges won), a closer term, a consistency term, and a
  type-coverage term. See [Evolutionary Team Search](Evolutionary-Team-Search).
- **Cup eligibility** (`--cup`, `src/util/eligibility.js`): under the default
  "all" cup nothing is filtered. Under a cup, every owned mon (after evolution
  expansion) is checked against the cup's include/exclude rules before it can
  reach a candidate team. The usage weights, role priors, and the curated and
  composed opponent pool all switch to that cup's own vendored rankings.

## Sampling: how the weighting works

Both sides of every matchup are *sampled* (see `src/meta/usage.js`,
`src/teams/rankedPool.js`, `src/teams/sample.js`, `src/meta/sampleTeams.js`):

- **Candidate teams**: each owned mon is collapsed by lineage (a CSV row and
  its evolutions contribute at most one entry, `dedupeByRank`) and by species,
  keeping the build with the better pvpoke rank. A species is drawn with
  weight `1/(rank+20)` per species+shadow build, using last place for unranked
  builds, and a team never holds two builds of the same base species.
- **Per-species usage weight** (`src/meta/usage.js`): every species gets a
  weight derived from pvpoke's own ranking score for the cap (higher score,
  higher weight, tunable via a documented exponent) so meta staples are more
  likely to be picked without the fringe being zeroed out. A committed
  snapshot (`data/meta-usage.json`) can override the vendored scores; see below.
- **Opponent teams** (`--opponents-per-gen`, `--curated-ratio`): a mixture of
  curated teams (a `--curated-ratio` fraction) plus weighted-random 3-mon
  compositions that evolve over the run. The composed half draws from a
  **meta-capped** species pool: the top N species by pvpoke's overall ranking
  score (default 100, `--opponent-meta-pool`), then weighted by usage within
  that pool. Every opponent team carries a designated lead in `members[0]`:
  curated teams declare it in the data file, composed ones get the member with
  the highest `lead` role prior (see "Role priors" below).
- **Reproducibility** (`--seed`): everything is driven by a seeded PRNG
  (`src/util/rng.js`, no npm dependency), so the same collection and seed
  always produce the same teams.

Refresh the live usage snapshot (optional; never required, never run
automatically):

```bash
node scripts/refresh-usage.mjs
```

This fetches pvpoke's live Great League rankings JSON and writes
`data/meta-usage.json`. A network failure never breaks anything: the loader
falls back to the vendored rankings file whenever the snapshot is missing,
unparseable, or malformed.

## Role priors: Lead / Closer / Switch (`src/meta/roles.js`)

The opponent side and the fitness closer term use **Lead**, **Closer**, and
**Switch** priors: pvpoke's own published role-specific rankings
(`vendor/pvpoke/src/data/rankings/all/{leads,closers,switches}`), each
computed under its own scenario weighting (a lead starts a battle at full
shields/energy; a closer is scored with no shields left to bait or bank; a
switch scenario starts mid-energy, simulating a counter-pick). These are
**species-level priors** under pvpoke's own recommended moveset — context
that pick composed opponents' leads and score a team's back line, not a
replacement for the real 3v3 battle results. They
are cp-aware (follow `--cp`, same as everything else) and, like the usage
weights above, prefer a committed freshness snapshot (`data/meta-roles.json`,
same shape convention) over the vendored rankings when one is present and
valid for the league being run — no live-refresh script ships for this yet;
a snapshot would need to be hand-authored or added later.

## The curated opponent file

`data/meta-teams-community.json` is our own data (not vendor), read by
`src/meta/teams.js`. Each entry names a 3-mon team; members are pvpoke
speciesIds, with a `_shadow` suffix for shadow forms, and `members[0]` is
always that team's lead.

The file's top-level `"cup"` field (default `all`, meaning Great League) must
match the run's `--cup`, otherwise the file is ignored and the curated pool is
empty. The file is absent between seasons; past pools live in `data/archive/`.
pvpoke's own GO Battle League presets are left out by default
(`loadMetaTeams` takes `includeVendor: true` to merge them in).

To refresh the file for a new cup or season, run a meta-vs-meta simulation
(`scripts/sim.sh --meta --cup <cup>`), then generate the file from its last
checkpoint:

```bash
node scripts/build-curated-from-meta.mjs out/evolve-<meta-run> --cup <cup> --candidates 50 --opponents 50
```

That takes the top N candidate teams and top M opponent teams by selection
fitness, writes species only (the loader builds pvpoke's recommended moveset
for each), and refuses to overwrite an existing file, so archive the old one
first. The step-by-step procedure is in `RUNBOOK.md`.

`data/meta-teams-community.json` is our own data (not vendor), read by
`src/meta/teams.js`. Each entry names a 3-mon team; members are pvpoke
speciesIds, with a `_shadow` suffix for shadow forms, and `members[0]` is
always that team's lead.

**Tiers set how often a team is drawn** from the curated pool. The gradient is
"how much does drawing this team tell me about what I will actually face":

| `tier` | weight | what it is |
|---|---|---|
| absent (meta) | 1 | a team fought on the GBL ladder, or one from PvPoke's own top-performer listings |
| `recommended` | 0.5 | a top player's *recommended* team, transcribed from an infographic or stream screenshot — second-hand and dated |
| `off-meta` | 0.25 | carried for surface diversity, not because it is likely |

`loadMetaTeams` orders the merged pool by descending weight, so a small
`--meta` limit reaches the teams most like real opponents first. The numbers
live in one place, `CURATED_TIER_WEIGHTS` in `src/meta/teams.js`.

**Members normally build with pvpoke's recommended moveset.** When a real
opponent was seen carrying something else, write that member as an object
instead of a bare string:

```jsonc
"members": [
  { "speciesId": "empoleon", "fastMove": "WATERFALL" },       // charged moves stay recommended
  { "speciesId": "florges", "chargedMoves": ["CHILLING_WATER", "TRAILBLAZE"] },
  "azumarill"                                                  // fully recommended
]
```

Both move fields are optional and merge independently over the recommendation,
so an entry states only the half it observed. A move the species cannot learn
warns on stderr and that slot falls back to the recommendation — the team still
loads. (Only an unresolvable *speciesId* drops a team, and it drops the whole
team: two mons isn't a team.)
