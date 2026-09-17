## The two scoring layers

- **1v1 matrix** (`src/scoring`): each of your Pokemon is simulated 1v1
  against a slice of the meta at three shield scenarios (0v0 / 1v1 / 2v2,
  weighted 0.25 / 0.50 / 0.25) using pvpoke's recommended moveset for that
  Pokemon. This produces a per-mon score used purely to prune your
  collection to a candidate pool — it does not decide the final ranking.
- **3v3 team battles** (`src/engine/teamBattle.js`, `src/teams`): the
  actual ranking comes from running pvpoke's own Training/emulate mode —
  full team battles with switching, a shared 2-shield pool, and AI-driven
  decisions — between each candidate team and each meta team, across all 9
  possible lead pairings. Teams are ranked by mean win rate across those
  battles.
- **Fixed-side convention**: every candidate team is always evaluated as
  "team A" against meta teams. pvpoke's emulate engine has a small,
  constant player-1 side edge; keeping candidates on a fixed side makes
  that edge cancel out in the *relative* ranking between candidates, but it
  means the *absolute* win% numbers in the report carry that constant
  offset (they run a little above the "true" 50/50 baseline). Trust the
  ranking; treat the absolute percentages as directional.
- **Meta opponents** come from pvpoke's own curated Great League team
  presets (`vendor/pvpoke/src/data/training/teams/gobattleleague/1500.json`)
  plus community-submitted teams (`data/meta-teams-community.json`), not
  hand-picked archetypes. By default (sampled path) most opponents are
  weighted-random compositions from the current meta rather than only this
  fixed list — see "Sampling: how the weighting works" below.
- **Cup eligibility** (`--cup`, `src/util/eligibility.js`): under the default
  "all" cup nothing is filtered. Pass `--cup willpower` (or any other pvpoke
  cup id) and every owned mon — after evolution expansion, so an owned Ralts
  is checked as the Gallade or Gardevoir it could become, not just as
  Ralts — is checked against that cup's include/exclude rules before it can
  reach the 1v1 matrix at all. Both scoring layers then run entirely within
  the cup: the 1v1 meta slice, the usage weights, the role priors, and the
  curated/composed opponent pool all switch to that cup's own vendored
  rankings, so a Willpower Cup run is never scored or battled against Great
  League's open meta.


## Sampling: how the weighting works

By default, both sides of every matchup are *sampled* rather than
exhaustively enumerated (see `src/meta/usage.js`, `src/teams/sample.js`,
`src/meta/sampleTeams.js`):

- **Per-species usage weight** (`src/meta/usage.js`): every species gets a
  weight derived from pvpoke's own Great League ranking score (higher score
  → higher weight, tunable via a documented exponent), so current meta
  staples are more likely to be picked without the fringe being zeroed out.
  A committed snapshot (`data/meta-usage.json`) can override the vendored
  scores with a freshness refresh — see below.
- **Candidate teams** (`--candidates`, `--pool`): sampled from your
  `--pool` best-scoring Pokemon (deduped to one per species), with
  `P(mon)` blended from your own 1v1 matrix score and that species' usage
  weight — so a mon that's *both* strong in your hands *and* a meta staple
  shows up on more candidate teams.
- **Opponent teams** (`--opponents`, `--curated-ratio`): a mixture of
  curated/community Great League team presets (a `--curated-ratio`
  fraction) plus weighted-random 3-mon compositions. The composed half draws
  from a **meta-capped** species pool: the top N species by pvpoke's own
  overall ranking score (default 100, `--opponent-meta-pool` in
  `scripts/evolve.mjs`), *then* weighted by usage within that pool. The cap
  decides "does anyone play this"; the weights decide "how often, among
  those". Weighting alone was not enough — at the usage exponent of 2.5 the
  top 50 species hold only ~7% of the total weight across pvpoke's
  1,144-species field, so an uncapped draw produced three fringe picks per
  team and applied no real pressure. Every opponent team, curated or
  composed, carries a **designated lead** in `members[0]`: curated teams
  declare it in the data file, composed ones get the member with the highest
  `lead` role prior (see "Role priors" below).
- **Reproducibility** (`--seed`): everything is driven by a seeded PRNG
  (`src/util/rng.js`, no npm dependency) — the same collection + the same
  `--seed` always produces the same candidate/opponent teams. The seed used
  is printed in the report's Settings line.

Refresh the live usage snapshot (optional; never required, never run
automatically):

```bash
node scripts/refresh-usage.mjs
```

This fetches pvpoke's live Great League rankings JSON and writes
`data/meta-usage.json`. Network failure here never breaks anything — the
loader falls back to the vendored rankings file whenever the snapshot is
missing, unparseable, or malformed.

## Role priors: Lead / Closer / Switch (`src/meta/roles.js`)

The per-mon appendix table also shows **Lead**, **Closer**, and **Switch**
columns — pvpoke's own published role-specific rankings
(`vendor/pvpoke/src/data/rankings/all/{leads,closers,switches}`), each
computed under its own scenario weighting (a lead starts a battle at full
shields/energy; a closer is scored with no shields left to bait or bank; a
switch scenario starts mid-energy, simulating a counter-pick). These are
**species-level priors** under pvpoke's own recommended moveset — context
for reading the appendix, not a replacement for this collection's own
instance-specific 1v1 score or the real 3v3 battle results above it. They
are cp-aware (follow `--cp`, same as everything else) and, like the usage
weights above, prefer a committed freshness snapshot (`data/meta-roles.json`,
same shape convention) over the vendored rankings when one is present and
valid for the league being run — no live-refresh script ships for this yet;
a snapshot would need to be hand-authored or added later.

## The community team file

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
