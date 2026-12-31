# barad

barad is a Python utility that inspects TOML files for timezone sanity issues and returns a precise exit code.

barad - timezone sanity for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m barad sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
barad [note] table #1: dotted keys and table headers can define the same table in c
barad [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
barad [pass] table #3: local date-times carry no offset and are easy to misread as 
barad [pass] table #4: a table cannot be defined twice, even with the same keys
barad [pass] table #5: integers are 64-bit, so larger values must be strings
barad [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
barad [repair] table #7: dotted keys and table headers can define the same table in c
barad [pass] table #8: inline tables cannot span multiple lines in TOML 1.0
barad [repair] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

barad only handles timezone sanity for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
