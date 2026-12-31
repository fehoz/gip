# refuc

refuc is a TypeScript utility that inspects dates and durations for noon hygiene issues and returns a precise exit code.

refuc - noon hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx refuc sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
refuc [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
refuc [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
refuc [repair] timestamp #3: adding a month to January 31 has no single right answer
refuc [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
refuc [repair] timestamp #5: the IANA time zone database changes several times a year
refuc [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
refuc [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
refuc [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
refuc [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

refuc only handles noon hygiene for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
