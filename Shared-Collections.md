## Shared collections: teams two players can both build (`scripts/build-shared-collection.mjs`)

```bash
node scripts/build-shared-collection.mjs playerA.csv playerB.csv --out shared.csv
```

Intersects two collection CSVs at the league cap (`--cp`, default 1500) into a
collection every mon of which *both* players can field. Each collection is
imported, expanded with its evolutions, scored 1v1 against the meta
(`scoreCollection`), and reduced to its best build per base species; for every
base species present in both results, the output keeps whichever player's copy
is the **weaker** of the two, since the stronger player's version also clears
that bar. This script is the one place the 1v1 scorer is still used. Feed the
output CSV to `scripts/sim.sh` to rank teams both players could run.
