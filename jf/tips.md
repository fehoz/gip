# xobug

xobug checks TLS certificates for crl verdict problems and prints a short, stable report you can diff in CI.

xobug - crl verdict for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Running it

```sh
python -m xobug sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
xobug [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
xobug [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
xobug [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
xobug [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
xobug [repair] certificate #5: intermediate certificates must be sent by the server; client
xobug [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
xobug [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
xobug [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
xobug [note] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
