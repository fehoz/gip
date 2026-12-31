# laxub

laxub exists because directive glance on YAML documents kept going wrong in our scripts.

laxub - directive glance for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: anchors and aliases can expand exponentially (the billion laughs pattern), while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx laxub sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
laxub [note] document #1: anchors and aliases can expand exponentially (the billion la
laxub [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
laxub [repair] document #3: tabs are not allowed for indentation, only spaces
laxub [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
laxub [note] document #5: a document can hold several streams separated by ---
laxub [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
laxub [pass] document #7: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

laxub only handles directive glance for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

laxub only handles directive glance for YAML documents. Anything else is left to other tools.
