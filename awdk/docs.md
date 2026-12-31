# beruw

beruw checks measured quantities for hour tally problems and prints a short, stable report you can diff in CI.

beruw - hour tally for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Running it

```sh
npx beruw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
beruw [pass] quantity #1: dimensionless ratios still need a stated base to compare
beruw [note] quantity #2: US customary and imperial gallons differ by about 20 percent
beruw [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
beruw [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
beruw [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
beruw [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
beruw [repair] quantity #7: dimensionless ratios still need a stated base to compare
beruw [note] quantity #8: US customary and imperial gallons differ by about 20 percent
beruw [note] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
