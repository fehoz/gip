# nofuw

nofuw exists because slashes recap on URLs kept going wrong in our scripts.

nofuw - slashes recap for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m nofuw sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
nofuw [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nofuw [repair] URL #2: query parameter order is not significant to most servers but
nofuw [note] URL #3: internationalized domain names are compared in punycode form
nofuw [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
nofuw [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
nofuw [note] URL #6: default ports (80, 443) are usually dropped in canonical for
nofuw [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nofuw [note] URL #8: query parameter order is not significant to most servers but
nofuw [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

nofuw only handles slashes recap for URLs. Anything else is left to other tools.
