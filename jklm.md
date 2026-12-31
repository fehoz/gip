# nokes

nokes exists because directive ranking on YAML documents kept going wrong in our scripts.

nokes - directive ranking for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx nokes sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
nokes [repair] document #1: tabs are not allowed for indentation, only spaces
nokes [repair] document #2: anchors and aliases can expand exponentially (the billion la
nokes [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
nokes [pass] document #4: a document can hold several streams separated by ---
nokes [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
nokes [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
nokes [note] document #7: tabs are not allowed for indentation, only spaces
nokes [pass] document #8: anchors and aliases can expand exponentially (the billion la
nokes [repair] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nokes only handles directive ranking for YAML documents. Anything else is left to other tools.
