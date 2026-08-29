## Tests

```bash
npm test                              # fast tier (~1s) -- what to run while working
npm run test:changed                  # only what the working tree touches
npm run test:full                     # the union, incl. real battles -- before a push
node --test test/<file>.test.js       # one suite (never skips, even a slow one)
```

The tier is a marker, not a list: a file is slow when its header comment
contains `@slow`, and `scripts/tests.mjs` reads that and nothing else.
`test/e2e.test.js` is the only file that runs real pvpoke battles and the only
`@slow` one; everything else works on hand-built fixtures or pure functions.

`test/e2e.test.js` runs the full pipeline (import → score → build meta
teams → evaluate → report) against the bundled fixture collection with a
small search size, and checks the resulting report file. It is the one place
real battles run: every other suite asserts against the shared runs already at
its module scope, or against hand-built fixtures.
