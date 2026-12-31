# qenul

qenul is a TypeScript utility that inspects DNS records for dname hygiene issues and returns a precise exit code.

qenul - dname hygiene for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qenul sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
qenul [pass] record #1: trailing dots make a name absolute; without one it may be co
qenul [repair] record #2: TXT records longer than 255 bytes are split into several str
qenul [pass] record #3: wildcard records do not match names that exist with other ty
qenul [repair] record #4: a CNAME cannot coexist with other records at the same name
qenul [note] record #5: SPF allows at most 10 DNS lookups during evaluation
qenul [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
qenul [repair] record #7: trailing dots make a name absolute; without one it may be co
qenul [pass] record #8: TXT records longer than 255 bytes are split into several str
qenul [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
