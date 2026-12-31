# keqik

keqik checks dates and durations for zoneinfo rubric problems and prints a short, stable report you can diff in CI.

keqik - zoneinfo rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx keqik sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while leap seconds exist in UTC but most systems ignore them.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
keqik [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
keqik [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
keqik [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
keqik [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
keqik [note] timestamp #5: the IANA time zone database changes several times a year
keqik [pass] timestamp #6: adding a month to January 31 has no single right answer
keqik [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
keqik [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

keqik only handles zoneinfo rubric for dates and durations. Anything else is left to other tools.
