# xevem

xevem is a TypeScript utility that inspects dates and durations for sunrise health issues and returns a precise exit code.

xevem - sunrise health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx xevem sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
xevem [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
xevem [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
xevem [repair] timestamp #3: the IANA time zone database changes several times a year
xevem [pass] timestamp #4: adding a month to January 31 has no single right answer
xevem [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
xevem [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
xevem [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
xevem [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
xevem [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xevem only handles sunrise health for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
