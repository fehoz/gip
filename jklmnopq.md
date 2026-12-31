# nojov

nojov checks measured quantities for carat findings problems and prints a short, stable report you can diff in CI.

nojov - carat findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx nojov sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
nojov [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
nojov [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
nojov [repair] quantity #3: dimensionless ratios still need a stated base to compare
nojov [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
nojov [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
nojov [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
nojov [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
nojov [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
nojov [pass] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nojov only handles carat findings for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
