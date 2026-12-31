# foheb

I wrote foheb after the third time dupetable verdict in TOML files broke a release; it is one Python file.

foheb - dupetable verdict for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m foheb sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
foheb [pass] table #1: integers are 64-bit, so larger values must be strings
foheb [note] table #2: dotted keys and table headers can define the same table in c
foheb [repair] table #3: a table cannot be defined twice, even with the same keys
foheb [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
foheb [note] table #5: local date-times carry no offset and are easy to misread as 
foheb [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
foheb [pass] table #7: integers are 64-bit, so larger values must be strings
foheb [pass] table #8: dotted keys and table headers can define the same table in c
foheb [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

foheb only handles dupetable verdict for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
