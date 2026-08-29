## Shared collections: teams two players can both build (`scripts/build-shared-collection.mjs`)

```bash
node scripts/build-shared-collection.mjs playerA.csv playerB.csv --out shared.csv
```

Intersects two collection CSVs at the league cap (`--cp`, default 1500) into a
collection every mon of which *both* players can field. Each collection runs
the pipeline's own default path up through the 1v1 matrix (import → evolution
expansion → `scoreCollection` → `dedupeBestPerSpecies`); for every base
species present in both results, the output keeps whichever player's copy is
the **weaker** of the two — the stronger player's version, by definition, also
clears that bar. Feed the output CSV to `src/cli.js` or `scripts/evolve.mjs`
to rank teams both players could run.
