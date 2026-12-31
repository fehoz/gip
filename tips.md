# xupok

xupok exists because infinity recap on YAML documents kept going wrong in our scripts.

xupok - infinity recap for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx xupok sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/gip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
xupok [pass] document #1: a document can hold several streams separated by ---
xupok [repair] document #2: anchors and aliases can expand exponentially (the billion la
xupok [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xupok [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xupok [pass] document #5: tabs are not allowed for indentation, only spaces
xupok [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
xupok [repair] document #7: a document can hold several streams separated by ---
xupok [note] document #8: anchors and aliases can expand exponentially (the billion la
xupok [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xupok only handles infinity recap for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
