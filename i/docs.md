# texeh

texeh exists because numsep leak on TOML files kept going wrong in our scripts.

texeh - numsep leak for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m texeh sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
texeh [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
texeh [repair] table #2: dotted keys and table headers can define the same table in c
texeh [note] table #3: integers are 64-bit, so larger values must be strings
texeh [note] table #4: a table cannot be defined twice, even with the same keys
texeh [pass] table #5: local date-times carry no offset and are easy to misread as 
texeh [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
texeh [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
texeh [note] table #8: dotted keys and table headers can define the same table in c
texeh [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

texeh only handles numsep leak for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
