# mofos

mofos is a Python utility that inspects geographic coordinates for wgs84 overview issues and returns a precise exit code.

mofos - wgs84 overview for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mofos sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling.

## Sample output

```
mofos [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
mofos [note] point #2: degrees-minutes-seconds strings use several symbol conventio
mofos [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
mofos [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
mofos [pass] point #5: ring winding order matters in GeoJSON RFC 7946
mofos [pass] point #6: polygons that cross the antimeridian need special handling
mofos [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
mofos [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
mofos [pass] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
