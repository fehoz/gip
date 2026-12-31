# wutal

wutal is a TypeScript utility that inspects measured quantities for kibi quota issues and returns a precise exit code.

wutal - kibi quota for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx wutal sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
wutal [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
wutal [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
wutal [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
wutal [pass] quantity #4: dimensionless ratios still need a stated base to compare
wutal [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
wutal [note] quantity #6: US customary and imperial gallons differ by about 20 percent
wutal [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
wutal [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wutal only handles kibi quota for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
