# ciwof

ciwof exists because rfc2822 roster on dates and durations kept going wrong in our scripts.

ciwof - rfc2822 roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx ciwof sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
ciwof [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
ciwof [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
ciwof [note] timestamp #3: adding a month to January 31 has no single right answer
ciwof [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
ciwof [repair] timestamp #5: the IANA time zone database changes several times a year
ciwof [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
ciwof [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
ciwof [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
ciwof [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ciwof only handles rfc2822 roster for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
