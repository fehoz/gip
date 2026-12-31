# lakan

lakan checks TLS certificates for ecdhe measure problems and prints a short, stable report you can diff in CI.

lakan - ecdhe measure for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m lakan sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
lakan [pass] certificate #1: public certificate lifetimes are capped and keep getting sho
lakan [pass] certificate #2: intermediate certificates must be sent by the server; client
lakan [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
lakan [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
lakan [note] certificate #5: clock skew on a client makes a fresh certificate look not-ye
lakan [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
lakan [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
lakan [repair] certificate #8: intermediate certificates must be sent by the server; client
lakan [pass] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
