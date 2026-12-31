# teqiw

teqiw is a TypeScript utility that inspects version strings for feature baseline issues and returns a precise exit code.

teqiw - feature baseline for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx teqiw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
teqiw [pass] version #1: leading zeros in numeric fields are invalid
teqiw [pass] version #2: build metadata after + is ignored for precedence
teqiw [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
teqiw [repair] version #4: a leading v is common in tags but not part of the semver gra
teqiw [repair] version #5: pre-release versions sort before the release with the same c
teqiw [note] version #6: numeric pre-release identifiers compare numerically, others 
teqiw [repair] version #7: leading zeros in numeric fields are invalid
teqiw [note] version #8: build metadata after + is ignored for precedence
teqiw [pass] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
