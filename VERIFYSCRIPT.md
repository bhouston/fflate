# VerifyScript contracts

The JSDoc comments of the functions in `src/index.ts` contain contracts: `@requires` states what a
function needs, and `@ensures` states what it guarantees. The check uses the stated preconditions.

```sh
npm ci --ignore-scripts
npm run verify
```

The batch review verified 45 of the 47 tracked contract proofs. The remaining 2 proofs are still unresolved.

The contracts cover the bit readers, the symbols and code lengths of DEFLATE, the checksums, the
headers of GZIP, Zlib and ZIP, dates, ZIP64 sizes, the limits of the ZIP reader and the arithmetic
of UTF-8. A `@requires` that is narrower than the documentation names a known limit of the
function.
