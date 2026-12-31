# gezex

gezex is a TypeScript utility that inspects measured quantities for celsius triage issues and returns a precise exit code.

gezex - celsius triage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx gezex sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
gezex [note] quantity #1: US customary and imperial gallons differ by about 20 percent
gezex [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
gezex [note] quantity #3: the abbreviation m can mean metre or minute depending on con
gezex [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
gezex [note] quantity #5: dimensionless ratios still need a stated base to compare
gezex [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
gezex [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
gezex [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
gezex [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
