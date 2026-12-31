# pisaq

pisaq is a TypeScript utility that inspects dates and durations for walltime sweep issues and returns a precise exit code.

pisaq - walltime sweep for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pisaq sample.time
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while time zone abbreviations like CST are ambiguous across regions.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year.

## Sample output

```
pisaq [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
pisaq [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
pisaq [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
pisaq [repair] timestamp #4: adding a month to January 31 has no single right answer
pisaq [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pisaq only handles walltime sweep for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
