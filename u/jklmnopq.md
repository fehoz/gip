# vezix

vezix is a Python utility that inspects geographic coordinates for voronoi review issues and returns a precise exit code.

vezix - voronoi review for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m vezix sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
vezix [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
vezix [repair] point #2: ring winding order matters in GeoJSON RFC 7946
vezix [note] point #3: polygons that cross the antimeridian need special handling
vezix [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
vezix [note] point #5: WGS84 and web mercator coordinates look alike but are not in
vezix [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
vezix [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
vezix [note] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vezix only handles voronoi review for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
