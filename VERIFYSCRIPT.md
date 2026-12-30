# VerifyScript contracts

The JSDoc comments of the functions in `src/index.ts` contain contracts: `@requires` states what a
function needs, and `@ensures` states what it guarantees. VerifyScript proves them for all inputs.

Run the check after `npm ci --ignore-scripts`:

```sh
npx verifyscript@0.0.22 check -p verifyscript.tsconfig.json
```

Expected result: `47 verified, 0 diagnostics`. The check takes about two minutes.

The contracts cover the bit readers, the symbols and code lengths of DEFLATE, the checksums, the
headers of GZIP, Zlib and ZIP, dates, ZIP64 sizes, the limits of the ZIP reader and the arithmetic
of UTF-8. A `@requires` that is narrower than the documentation names a known limit of the
function.
