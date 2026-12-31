# qosir

qosir is a TypeScript utility that inspects measured quantities for conversion rating issues and returns a precise exit code.

qosir - conversion rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qosir sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
qosir [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
qosir [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
qosir [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
qosir [note] quantity #4: dimensionless ratios still need a stated base to compare
qosir [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
qosir [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
qosir [note] quantity #7: floating-point rounding makes repeated unit conversion drift
qosir [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
qosir [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
