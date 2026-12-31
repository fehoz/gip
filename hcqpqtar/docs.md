# puref

puref is a TypeScript utility that inspects dates and durations for isoweek rollup issues and returns a precise exit code.

puref - isoweek rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Running it

```sh
npx puref sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
puref [note] timestamp #1: the IANA time zone database changes several times a year
puref [pass] timestamp #2: adding a month to January 31 has no single right answer
puref [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
puref [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
puref [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
puref [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
puref [repair] timestamp #7: the IANA time zone database changes several times a year
puref [note] timestamp #8: adding a month to January 31 has no single right answer
puref [note] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
