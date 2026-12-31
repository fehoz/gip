# wodax

wodax is a Python utility that inspects geographic coordinates for slippy recap issues and returns a precise exit code.

wodax - slippy recap for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/gip/releases) and [wiki](https://github.com/fehoz/gip/wiki)

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m wodax sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/fehoz/gip
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
wodax [note] point #1: WGS84 and web mercator coordinates look alike but are not in
wodax [pass] point #2: ring winding order matters in GeoJSON RFC 7946
wodax [pass] point #3: polygons that cross the antimeridian need special handling
wodax [note] point #4: degrees-minutes-seconds strings use several symbol conventio
wodax [repair] point #5: GeoJSON puts longitude before latitude, the reverse of most 
wodax [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
wodax [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
wodax [pass] point #8: ring winding order matters in GeoJSON RFC 7946
wodax [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wodax only handles slippy recap for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
