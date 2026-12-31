# deger

I wrote deger after the third time footer assay in email addresses and headers broke a release; it is one Python file.

deger - footer assay for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m deger sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
deger [note] address #1: header lines must be folded under 998 characters
deger [pass] address #2: display names with commas must be quoted
deger [note] address #3: plus addressing (user+tag) is supported by many providers bu
deger [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
deger [pass] address #5: the local part is case-sensitive by spec but almost never in
deger [pass] address #6: a valid syntax says nothing about whether the mailbox exists
deger [note] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

deger only handles footer assay for email addresses and headers. Anything else is left to other tools.
