# hudok

I wrote hudok after the third time agenda baseline in dates and durations broke a release; it is one TypeScript file.

hudok - agenda baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx hudok sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
hudok [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
hudok [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
hudok [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
hudok [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
hudok [repair] timestamp #5: adding a month to January 31 has no single right answer
hudok [repair] timestamp #6: the IANA time zone database changes several times a year
hudok [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hudok only handles agenda baseline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
