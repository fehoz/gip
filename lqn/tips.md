# cegoq

cegoq checks measured quantities for degree glance problems and prints a short, stable report you can diff in CI.

cegoq - degree glance for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx cegoq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
cegoq [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
cegoq [note] quantity #2: the abbreviation m can mean metre or minute depending on con
cegoq [pass] quantity #3: dimensionless ratios still need a stated base to compare
cegoq [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
cegoq [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
cegoq [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
cegoq [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
cegoq [note] quantity #8: the abbreviation m can mean metre or minute depending on con
cegoq [repair] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cegoq only handles degree glance for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
