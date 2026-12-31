# qofoz

qofoz checks email addresses and headers for reputation layout problems and prints a short, stable report you can diff in CI.

qofoz - reputation layout for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m qofoz sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
qofoz [repair] address #1: a valid syntax says nothing about whether the mailbox exists
qofoz [repair] address #2: the local part is case-sensitive by spec but almost never in
qofoz [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
qofoz [note] address #4: display names with commas must be quoted
qofoz [repair] address #5: header lines must be folded under 998 characters
qofoz [repair] address #6: plus addressing (user+tag) is supported by many providers bu
qofoz [pass] address #7: a valid syntax says nothing about whether the mailbox exists
qofoz [repair] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qofoz only handles reputation layout for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
